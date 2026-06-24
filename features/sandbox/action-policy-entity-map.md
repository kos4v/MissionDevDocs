# Карта ActionPolicyKey → сущность домена

## Назначение

Спецификация для `MissionActionRecordOptions`. `MissionEventActionFilter` берёт `ActionPolicyKey` с endpoint, а по этой карте определяет:

- `EntityType` — доменная сущность, к которой относится событие (или `undefined`, если сущности нет);
- источник `EntityId` — откуда фильтр достаёт id (route-параметр / query / тело / результат);
- нужно ли вообще писать событие (часть ключей — это навигация/экраны без сущности).

Правило: **если у действия нет доменной сущности — `EntityType = undefined`, `EntityId = undefined`** (пишем как audit без привязки либо не пишем, см. колонку "Запись").

Источники `EntityId`:

- `route:<имя>` — route-параметр (`{boreholeId:int}`);
- `query:<имя>` — query-параметр (`?boreholeId=`);
- `body:<поле>` — поле `[FromBody]`-аргумента;
- `result` — id из тела ответа (`Ok(id)`), для create-действий;
- `context:MissionRunId` — активный MissionRun из контекста;
- `undefined` — сущности нет.

---

## Карта

### Навигация (`Navigation.*`) — без сущности

| ActionPolicyKey | EntityType | EntityId | Запись |
| --- | --- | --- | --- |
| `Navigation.Home` / `Map` / `Boreholes` / `Results` / `Statistic` / `Economy` / `EndTurn` / `SystemState` | `undefined` | `undefined` | нет (UI-policy, не endpoint-действие) |

### Карта (`Map.*`)

| ActionPolicyKey | EntityType | EntityId | Запись | Endpoint |
| --- | --- | --- | --- | --- |
| `Map.View` | `undefined` | `undefined` | нет | просмотр карты |
| `Map.Seismic.Create` | `Seismic` | `result` (id) / `route:purchasedSeismicId` на delete | **да** | `POST/DELETE Api/V1/Purchased/Seismic` |
| `Map.OOA.View` | `undefined` | `undefined` | нет | список ОО/кустов |
| `Map.OOA.Create` | `ObjectOfArrangement` \| `Wellpad` | `result` (id) | да | `POST .../ObjectOfArrangement`, `POST .../Wellpad` |
| `Map.OOA.ChangeStatus` | `ObjectOfArrangement` \| `Wellpad` | `body:Id` / `route:wellpadId` / `route:pooaId` | да | смена статуса / переименование / демонтаж |
| `Map.Network.View` | `undefined` | `undefined` | нет | список узлов/труб |
| `Map.Network.CreateNode` | `Node` | `result` (id) | да | `POST .../Network/Node/Purchase` |
| `Map.Network.CreatePipe` | `Pipe` | `result` (id) | да | `POST .../Network/Pipe` |
| `Map.Network.ChangeNodeStatus` | `Node` | `route:nodeId` | да | delete / cancel dismantling |
| `Map.Network.ChangePipeStatus` | `Pipe` | `route:pipeId` | да | delete / cancel dismantling |
| `Map.Borehole.ViewOnMap` | `undefined` | `undefined` | нет | список скважин на карте (без id) |

### Скважины (`Boreholes.*`)

| ActionPolicyKey | EntityType | EntityId | Запись | Endpoint |
| --- | --- | --- | --- | --- |
| `Boreholes.View` | `Borehole` (если есть id) / `undefined` (список) | `route:boreholeId` / `query:boreholeId` / `undefined` | да (для одиночного просмотра) | `BoreholeInfo/{boreholeId}`, `Drilling/Construction?boreholeId`, `All` (список → undefined) |
| `Boreholes.Create` | `Borehole` | `result` (id) | **да** | `POST Api/V1/Purchased/Borehole` |
| `Boreholes.Copy` | `Borehole` | `result` (id новой скважины) | да | `POST .../Borehole/Copy` |
| `Boreholes.Delete` | `Borehole` | `route:boreholeId` | да | удаление скважины |
| `Boreholes.ChangeStatus` | `Borehole` | `body:BoreholeId` / `route:boreholeId` | да | `ChangeBoreholeStatus`, `Rename/{boreholeId}`, BHP/Injectivity/ChokeBean, траектория, интервалы |
| `Boreholes.Research.View` | `Borehole` | `route:boreholeId` / `query:boreholeId` | да | `Drilling/Research/{boreholeId}`, `LithologicalData/BoreholeLog/{boreholeId}`, `Intervention/Perforations?boreholeId` |
| `Boreholes.Research.Purchase` | `LogName` (PLN) / `Perforation` / `Intervention` | `result` (id) / `route:purchasedLogNameId`/`perforationId`/`interventionId` на delete | **да** | `POST .../BoreholeLog`, `PurchasePerforation`, `PurchaseInterventions` |
| `Boreholes.Research.CoreSelection` | `Borehole` | `body:BoreholeId` / `route:boreholeId` | да | `SetCoreSelection`, `RemoveCoreSelection/{boreholeId}`, `GetCoreSelection/{boreholeId}` |
| `Boreholes.Production.View` | `undefined` | `undefined` | нет | экран добычи |
| `Boreholes.Gtm.View` | `undefined` | `undefined` | нет | список ГТМ |
| `Boreholes.Gtm.Purchase` | `Intervention` | `result` (id) | да | покупка ГТМ |

### Экономика / Результаты / Статистика — экраны без сущности

| ActionPolicyKey | EntityType | EntityId | Запись |
| --- | --- | --- | --- |
| `Economy.Indicators` / `Costs` / `Revenue` / `Production.View` / `Injection.View` | `undefined` | `undefined` | нет |
| `Results.View` | `undefined` | `undefined` | нет |
| `Results.BoreholeView` | `undefined` | `undefined` | нет (список скважин на вкладке Результаты, без id) |
| `Statistic.View` / `FieldView` | `undefined` | `undefined` | нет |
| `Statistic.BoreholeView` | `Borehole` (если есть id) / `undefined` | `route:boreholeId` / `undefined` | по необходимости |

### Действия над прохождением (`MissionRun.*`)

| ActionPolicyKey | EntityType | EntityId | Запись |
| --- | --- | --- | --- |
| `MissionRun.Reset` / `Restore` / `CompleteMove` / `SendProjectToCalculation` | `MissionRun` | `context:MissionRunId` | да (audit прохождения) |

### Служебные — без сущности

| ActionPolicyKey | EntityType | EntityId | Запись |
| --- | --- | --- | --- |
| `Dev.SkipGameStep` | `undefined` | `undefined` | нет |
| `Admin.View` / `Admin.Edit` | `undefined` | `undefined` | нет |

---

## Прогресс-релевантные ключи для GRR_2026

Из карты выше для первых задач ГРР важны:

| Задача | ActionPolicyKey | EntityType | Как считать |
| --- | --- | --- | --- |
| `START_WELL_ANALYSIS` (просмотр) | `Boreholes.View` или `Boreholes.Research.View` (канон — см. `borehole-view-task-mechanics.md`) | `Borehole` | `DISTINCT EntityId` среди стартовых скважин |
| `START_WELL_ANALYSIS` (классификация) | `Boreholes.ChangeStatus`, `Boreholes.Research.CoreSelection` | `Borehole` | факт по каждой скважине |
| `SEISMIC_PROGRAM` | `Map.Seismic.Create` | `Seismic` | количество + направления из `PurchasedSeismic` |
| `EXPLORATION_DRILLING` | `Boreholes.Create` | `Borehole` | количество новых скважин |
| `RESEARCH_PROGRAM` | `Boreholes.Research.Purchase` | `LogName` / `Perforation` / `Intervention` | полнота комплекса по новым скважинам |

---

## Предлагаемая модель options в коде

```csharp
public sealed record MissionActionRecordOption(
    string? EntityType,                          // null == undefined
    Func<ActionExecutedContext, string?>? EntityIdSelector); // null == undefined

public static class MissionActionRecordOptions
{
    // Ключ — Type из ActionPolicies. Отсутствие в словаре == EntityType/EntityId undefined.
    public static readonly IReadOnlyDictionary<Type, MissionActionRecordOption> Options = new Dictionary<Type, MissionActionRecordOption>
    {
        [typeof(ActionPolicies.Boreholes.View)] = new("Borehole", FromRoute("boreholeId")),
        [typeof(ActionPolicies.Boreholes.Research.View)] = new("Borehole", FromRoute("boreholeId")),
        [typeof(ActionPolicies.Boreholes.Create)] = new("Borehole", FromResultInt()),
        [typeof(ActionPolicies.Map.Seismic.Create)] = new("Seismic", FromResultInt()),
        [typeof(ActionPolicies.Map.Network.CreateNode)] = new("Node", FromResultInt()),
        [typeof(ActionPolicies.Map.Network.CreatePipe)] = new("Pipe", FromResultInt()),
        // ... остальное по таблицам выше
    };
}
```

`EntityIdSelector` напрямую реализует "4 варианта источника" из `borehole-view-task-mechanics.md`: route / query / body / result.

---

## Открытые вопросы

1. **Список как событие.** `Boreholes.View` на `All` и `Map.Borehole.ViewOnMap`, `Results.BoreholeView` — это списки без id. Ставим `undefined` и не пишем, иначе критерий "просмотрено 10/10" тривиально закрывается одним запросом списка.
   > 🟡 **kos4v** — подтверди: списки не пишем (`undefined`, запись нет).
2. **Смешанный источник id.** Часть `Boreholes.ChangeStatus` берёт id из `body`, часть из `route`. Селектор должен поддерживать оба или нужен отдельный ключ на endpoint. Сейчас один policy-ключ покрывает разные endpoints.
   > 🟡 **kos4v** — ок ли, что `EntityIdSelector` пробует route → query → body по порядку?
3. **`Boreholes.Gtm.View` / `Production.View`** — нужны ли как прогресс-события для будущих миссий, или `undefined` навсегда.
