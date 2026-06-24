# Механика задачи "Просмотр скважин" (START_WELL_ANALYSIS)

## Что это за задача

Первая задача миссии `GRR_2026`. Игрок должен **изучить стартовые скважины**: открыть результаты, классифицировать и указать продуктивные интервалы. Для прогресса нужно поймать факт "игрок посмотрел скважину N" и посчитать `просмотрено X / всего стартовых`.

Критерии задачи (из `mission-task-model.md`):

| Критерий | Что проверяет |
| --- | --- |
| `START_WELLS_VIEWED` | открыты результаты всех 10 стартовых скважин |
| `START_WELLS_CLASSIFIED` | все 10 скважин классифицированы |
| `PRODUCTIVE_INTERVALS_SELECTED` | для продуктивных/неопределённых скважин указан интервал |

Этот документ описывает только **просмотр** (`START_WELLS_VIEWED`) — самый частый и базовый сигнал.

---

## Сущности

| Сущность | Роль | Ключевые поля |
| --- | --- | --- |
| `PurchasedBorehole` | игровая скважина прохождения | `Id`, `MissionRunId`, `Name`, `BoreholeStatus`, `TVD`, `StepWhenBoreholeReady` |
| `PurchasedWellpad` | куст, к которому привязаны скважины | `Id`, `Name`, `IsConstructionPlanCompleted` |
| `PurchasedLogName` (PLN) | купленное исследование/каротаж (ГИС, керн, ГДИ/DST, CT) | `LogNameId`, `StartMd`, `EndMd`, `PerforationId` |
| `PurchasedInterval` | интервалы конструкции | `IntervalType`, диаметр, MD |
| `MissionRun` | игровое состояние прохождения | `GameStepLeft`, готовность данных через `StepWhenBoreholeReady` |
| `MissionAttempt` | активная попытка миссии (по `MissionRunId`) | `Id`, `Status` |
| `MissionEvent` | запись факта действия | `ActionPolicyKey`, `EntityType`, `EntityId`, `MissionAttemptId` |

**Признак "стартовости" скважины:** отдельной сущности "стартовая скважина" нет. Стартовые скважины — это `PurchasedBorehole`, заведённые при создании `MissionRun` из конфига (`MissionRunInitialConfig`). Отличить их от пробуренных игроком можно по факту наличия с нулевого хода / по `StepWhenBoreholeReady` / по флагу в конфиге. Это решается на расчёте прогресса, не policy-ключом.

> 🟡 **kos4v** — как технически отличаем стартовую скважину от пробуренной игроком: по шагу появления, по отдельному флагу в конфиге, или по диапазону Id из `MissionRunInitialConfig`?

---

## Где в интерфейсе и какие ручки задействованы

Просмотр скважины в UI размазан по нескольким экранам. Каждая ручка помечена `[ActionPolicy]`.

| UI-место | Endpoint | ActionPolicy key | boreholeId | Namespace |
| --- | --- | --- | --- | --- |
| Вкладка **Результаты** → таблица скважин | `GET Views/Browser/Result/Borehole` | `Results.View` + `Results.BoreholeView` | нет (список) | `Views.Browser` |
| **Карта** → скважина на кусте | `GET Views/Browser/Map/Borehole/Info` | `Map.Borehole.ViewOnMap` | нет (список) | `Views.Browser` |
| Страница **Бурение** → заголовок/список | `GET Views/Browser/Drilling/Header` | `Boreholes.View` | нет (список) | `Views.Browser` |
| Бурение → **Конструкция** | `GET Views/Browser/Drilling/Construction?boreholeId=` | `Boreholes.View` | query | `Views.Browser` |
| Бурение → траектория/инфо | `GET Views/Browser/Drilling/Construction/GetBoreholeInfo/{boreholeId}` | `Boreholes.View` | route | `Views.Browser` |
| Бурение → **Исследования** (карточка ГИС) | `GET Views/Browser/Drilling/Research/{boreholeId}` | `Boreholes.Research.View` | route | `Views.Browser` |
| **Каротажные кривые** (значения ГИС) | `GET Api/V1/LithologicalData/BoreholeLog/{boreholeId}` | `Boreholes.Research.View` | route | **`Api`** |
| Карточка скважины (данные) | `GET Api/V1/Purchased/Borehole/BoreholeInfo/{boreholeId}` | `Boreholes.View` | route | **`Api`** |
| Список скважин прохождения | `GET Api/V1/Purchased/Borehole/All` | `Boreholes.View` | нет (список) | **`Api`** |

Связанные **write**-действия классификации (для `START_WELLS_CLASSIFIED` / `PRODUCTIVE_INTERVALS_SELECTED`, не для просмотра):

| Действие | Endpoint (контроллер) | ActionPolicy key |
| --- | --- | --- |
| Классификация скважины (смена статуса) | `BoreholeStatusController` | `Boreholes.ChangeStatus` |
| Выбор керна / интервала интерпретации | research/core selection | `Boreholes.Research.CoreSelection` |

---

## Что триггерится при просмотре (поток записи MissionEvent)

```text
1. UI открывает скважину
   -> GET <один из view-эндпоинтов выше> с [ActionPolicy]

2. ActionPolicyAttribute filter
   -> строит/берёт ActionPolicySnapshot, проверяет доступ
   -> если deny: 403, событие НЕ пишется

3. Контроллер выполняет, возвращает 200 OK

4. MissionEventActionFilter.OnActionExecutionAsync (после next()):
   a. ShouldRecord = IsApiAction && успешный результат (<400)
   b. читает [ActionPolicy] с endpoint -> список action types
   c. activeMissionRunContext.MissionRunId -> есть?
   d. missionAttemptService.GetCurrent(missionRunId) -> есть активная попытка?
   e. для каждого actionType:
        ActionPolicyCatalog.GetKey(type) -> "Boreholes.View"
        MissionEventService.RecordAsync(...)

5. MissionEvent сохранён: ActionPolicyKey="Boreholes.View", MissionAttemptId=...
```

Ошибка записи события логируется и **не ломает** игровое действие.

---

## Две дыры текущей реализации (критично для этой задачи)

### Дыра A. Фильтр пишет только namespace `.Controllers.Api.`

`MissionEventActionFilter.IsApiAction` проверяет, что namespace контроллера содержит `.Controllers.Api.`. Значит **все `Views/Browser/*` экраны НЕ пишут события**, в том числе главный экран просмотра — вкладка **Результаты** (`Views/Browser/Result/Borehole`) и карточка исследований (`Views/Browser/Drilling/Research`).

Сейчас из «просмотровых» под запись попадают только:
- `Api/V1/Purchased/Borehole/BoreholeInfo/{boreholeId}` (`Boreholes.View`);
- `Api/V1/LithologicalData/BoreholeLog/{boreholeId}` (`Boreholes.Research.View`);
- `Api/V1/Purchased/Borehole/All` (список, без id).

→ Нужно либо выбрать **канонический эндпоинт просмотра под `Api/`**, либо расширить фильтр на view-экшены `Views/Browser/*`.

### Дыра B. Не пишется EntityId — нельзя посчитать "10/10"

Сейчас `RecordAsync` вызывается **без** `EntityType` / `EntityId`. Все просмотры скважин падают в одну кучу с ключом `Boreholes.View` без указания, какую скважину открыли. Посчитать `просмотрено X / 10` нельзя.

`boreholeId` доступен так (по эндпоинтам из таблицы):
- route-параметр: `BoreholeInfo/{boreholeId:int}`, `BoreholeLog/{boreholeId:int}`, `Research/{boreholeId:int}`, `Construction/GetBoreholeInfo/{boreholeId}`;
- query: `Construction?boreholeId=`.

→ Нужно научить фильтр доставать `EntityId` (route/query) и проставлять `EntityType="Borehole"`. Полная карта `ActionPolicyKey → сущность + источник EntityId` по всему домену — в [action-policy-entity-map.md](action-policy-entity-map.md).

---

## Рекомендация по каноническому событию

Для `START_WELLS_VIEWED` нужен **один** стабильный сигнал "игрок открыл данные скважины N", с `boreholeId` в route и под `Api/` (чтобы фильтр уже его видел):

- **Кандидат 1:** `GET Api/V1/LithologicalData/BoreholeLog/{boreholeId}` → `Boreholes.Research.View`. Семантически сильнее: игрок реально открыл каротаж/данные скважины.
- **Кандидат 2:** `GET Api/V1/Purchased/Borehole/BoreholeInfo/{boreholeId}` → `Boreholes.View`. Слабее: открыл карточку, мог не смотреть данные.

> 🟡 **kos4v** — какой эндпоинт считаем "скважина просмотрена" для прогресса: каротаж (`BoreholeLog`, кандидат 1) или карточку (`BoreholeInfo`, кандидат 2)? Влияет на то, какой `EntityType/EntityId` мапить в фильтре.

---

## Как считается прогресс (on-demand)

`MissionProgressService` для `START_WELLS_VIEWED`:

```text
viewedCount = MissionEvents
  .Where(MissionAttemptId == attempt.Id
         && ActionPolicyKey == <канонический key>
         && EntityType == "Borehole")
  .Select(EntityId)
  .Distinct()
  .Count()

totalStartWells = PurchasedBorehole
  .Where(MissionRunId == run.Id && <признак стартовой>)
  .Count()

progress = viewedCount / totalStartWells   // напр. 7 / 10
```

`DISTINCT EntityId` заменяет `RecordUnique` — пишем каждый просмотр через `RecordAsync`, дедуп на расчёте (см. план: `RecordUnique` решено не использовать).

---

## Открытые вопросы для этой задачи

1. **Канонический эндпоинт просмотра** — каротаж или карточка (см. маркер выше).
2. **Признак стартовой скважины** — как отличаем от пробуренной игроком (см. маркер выше).
3. **Покрытие `Views/Browser/*`** — расширяем фильтр на view-экшены или переносим/дублируем канонический просмотр в `Api/`? Если канон = `BoreholeLog` (уже `Api/`), отдельное расширение фильтра для этой задачи не нужно.
4. **Засчитывать ли список** (`Result/Borehole`, `Borehole/All`) как просмотр всех сразу — скорее нет, иначе критерий тривиально закрывается одним запросом.
