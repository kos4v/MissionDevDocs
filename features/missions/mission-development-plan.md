# План разработки фичи "Миссии"

## Цель документа

Этот документ фиксирует новую, более последовательную идею разработки миссий в OilCaseX.

Здесь не описывается сразу вся финальная платформа миссий. Сначала нужно устаканить, как миссия будет выглядеть с точки зрения кода, какие слои нужны, что можно опереть на текущий X, а что нельзя смешивать в первой итерации.

Обновленное решение: перед mission runtime сначала переделываем логику `Team`. В текущем виде `Team` является игровым состоянием, а не настоящей командой пользователей. Если оставить это как есть, миссии сразу унаследуют старую двусмысленность.

Исходные материалы:

- первая миссия ГРР: `docs/missions/geological_exploration/description.md`;
- старая аналитика: `docs/old/missions/*`;
- текущий код X: `Team`, `TeamInitialConfig`, `TeamMap`, `TeamBudget`, `TeamPermission`, `TeamManagerService`, `Purchased*`, `CompleteMoveService`.

## Главная идея

Миссия - это не новая игра внутри игры, а сценарный слой поверх игрового состояния OilCaseX.

В первой реализации миссия должна:

- запускать отдельное игровое состояние X;
- применять ограничения к уже существующим действиям X;
- считать прогресс по задачам;
- собирать финальную интерпретацию игрока;
- оценивать результат по эталону и правилам миссии.

Текущий X остается источником фактов: скважины, сейсмика, исследования, ресурсы, дата, бюджеты и завершение хода живут в игровых сущностях и сервисах. Но перед миссиями нужно переименовать и развести смысл: настоящая `Team` - это группа пользователей, а игровое состояние - отдельная сущность прохождения.

Миссионный слой добавляет только то, чего в X сейчас нет:

- контекст активной миссии;
- policy-ограничения;
- события просмотров и важных действий;
- структуру задач;
- форму ответа;
- автоматическую и экспертную оценку.

## Важное архитектурное решение

Сначала переделываем `Team`.

Сейчас `Team` в коде фактически является игровым состоянием прохождения: ресурсы, карта, стартовая дата, `GameStepLeft`, `Purchased*`, HDM-сессия. При этом пользователь напрямую связан с `User.TeamId`, а JWT содержит claim `"TeamId"`. Из-за этого код смешивает два разных понятия:

- команда пользователей;
- активное игровое состояние, в котором пользователь сейчас работает.

Для миссий это нужно разделить до реализации runtime-слоя.

Целевая модель:

```text
Team
  Id
  Name
  Members
  MissionRuns

TeamMember
  TeamId
  UserId
  Role

MissionRun
  Id
  OwnerTeamId
  MissionRunInitialConfigId
  LithologicalModelId
  ResourcesId
  StartDate
  GameStepLeft
  HDMUserId
  Purchased*

User
  ActiveMissionRunId
```

`MissionRun` - это новое имя для текущего игрового состояния. Все текущие `Purchased*.TeamId`, `TeamMap.TeamId`, `TeamBudget.TeamId`, `TeamPermission.TeamId` по смыслу должны стать ссылками на `MissionRunId`.

### Карта переименований

Переименование должно охватить все сущности и сервисы, которые сейчас называются через `Team`, но на самом деле относятся к игровому состоянию.

| Сейчас | Должно стать | Почему |
| --- | --- | --- |
| `Team` | `MissionRun` | Хранит ресурсы, дату, карту, купленные объекты, скважины и HDM-сессию. |
| `Teams` DbSet / таблица | `MissionRuns` | Таблица игровых состояний, а не команд пользователей. |
| `TeamInitialConfig` | `MissionRunInitialConfig` | Начальные условия создают игровой run: ресурсы, карта, стартовые объекты и скважины. |
| `TeamInitialConfigs` | `MissionRunInitialConfigs` | Коллекция шаблонов начального состояния run. |
| `TeamMap` | `MissionRunMap` | Карта принадлежит игровому состоянию, а не команде пользователей. |
| `TeamBudget` | `MissionRunBudget` | Бюджетная история относится к прохождению/run. |
| `TeamPermission` | `MissionRunPermission` | Флаги `IsDev`, `IsResettable` сейчас управляют игровым состоянием. |
| `IPurchased.TeamId` | `IPurchased.MissionRunId` | Все покупки принадлежат игровому состоянию. |
| `Resources.Teams` | `Resources.MissionRuns` | Ресурсы связаны с игровым состоянием. |
| `Team.LoadTeamToPurchased` | `MissionRun.LoadMissionRunToPurchased` | Метод назначает покупкам игровой run. |
| `TeamManagerService` | `MissionRunManagerService` | Создает, сбрасывает и инициализирует игровой run. |
| `TeamSnapshotService` | `MissionRunSnapshotService` | Snapshot снимается с игрового состояния. |
| `TeamSaveService` / `TeamRestoreService` | `MissionRunSaveService` / `MissionRunRestoreService` | Save/restore сохраняет и восстанавливает run. |
| `TeamInitialConfigService` | `MissionRunInitialConfigService` | CRUD начальных условий run. |
| `TeamX` controllers | `MissionRun` controllers | Reset, restore, permissions и complete move относятся к активному run. |
| `TeamMoveLock` | `MissionRunMoveLock` | Lock защищает завершение хода игрового состояния. |
| `CreateTeamArgs`, `CreateEmptyTeamArgs` | `CreateMissionRunArgs`, `CreateEmptyMissionRunArgs` | Эти args создают игровой run, а не команду пользователей. |
| `CreateTeamAndUsersArgs` | разделить | Сейчас одновременно создает пользователей и игровой run; после рефактора это должны быть отдельные операции. |
| `TeamResult`, `TeamMapResult`, `TeamPermissionResult`, `TeamInitialConfigResult` | `MissionRunResult`, `MissionRunMapResult`, `MissionRunPermissionResult`, `MissionRunInitialConfigResult` | DTO должны отражать, что возвращают состояние run. |
| `Teams.json` | `MissionRuns.json` | Seed-файл текущих игровых состояний. |
| `Data/Base/Economic/InitialConfig/TeamInitialConfig.json` | `MissionRunInitialConfig.json` | Seed начальных условий run. |

Новая настоящая команда пользователей забирает имя `Team` и получает свои отдельные сущности:

| Новая сущность | Назначение |
| --- | --- |
| `Team` | Группа пользователей. Не содержит ресурсы, карту, скважины и HDM-сессию. |
| `TeamMember` | Связь пользователя с командой и ролью. |
| `MissionRun.OwnerTeamId` | Связь команды пользователей с ее игровыми прохождениями. |

Старые `TeamId` в игровых таблицах нужно трактовать как будущие `MissionRunId`: `Purchased*`, `TeamMap`, `TeamBudget`, `TeamPermission`, `TeamSnapshot`, `TeamSave`, `TeamRestore`, `CompleteMove`.

Для связи настоящей команды с игровыми состояниями использовать имя `OwnerTeamId`, а не просто `TeamId`. Так в коде будет видно различие:

- `MissionRunId` - активное игровое состояние;
- `OwnerTeamId` - команда пользователей, которой принадлежит run;
- `TeamId` - только идентификатор настоящей команды пользователей в team/member API.

### Почему это нужно сделать первым

- Миссия должна ссылаться на игровое состояние через `MissionRunId`, а не через старый `TeamId`.
- Настоящая `Team` должна позволять нескольким пользователям проходить одну или несколько миссий.
- JWT должен нести активный игровой контекст, а не подменять команду пользователей игровым состоянием.
- Если оставить старую модель, все новые mission API будут закреплять неправильный словарь.

### Как делать без лишнего взрыва

Рефактор лучше делать в два прохода.

Первый проход - семантический:

- переименовать текущий класс `Team` в `MissionRun`;
- переименовать связанные сущности: `TeamInitialConfig`, `TeamMap`, `TeamBudget`, `TeamPermission`;
- переименовать admin/runtime-сервисы: `TeamManager`, `TeamSnapshot`, `TeamSave`, `TeamRestore`, `TeamInitialConfigService`;
- переименовать сервисные методы вроде `GetUserTeam` в методы активного run/workspace;
- ввести настоящие `Team` и `TeamMember`;
- заменить `User.TeamId` на `User.ActiveMissionRunId` или отдельный активный контекст пользователя;
- JWT claim `"TeamId"` заменить на `"MissionRunId"`, а при необходимости добавить `"TeamId"` уже для настоящей команды.

Второй проход - чистка БД и колонок:

- переименовать таблицы и колонки `TeamId` в `MissionRunId` там, где они относятся к игровому состоянию;
- обновить snapshot, save/restore, admin API, seed-файлы, result DTO и namespaces;
- оставить совместимые миграции или временные alias-поля, если фронту нужен плавный переход.

Если делать все одним коммитом, риск слишком высокий. Но начинать mission runtime до этого тоже рискованно: тогда мы сами добавим новый слой на старые имена.

## Как миссия выглядит в коде

### 1. Team / MissionRun

Базовая модель, на которую должны лечь миссии.

`Team` - настоящая команда пользователей.

`MissionRun` - игровое состояние, созданное из `MissionRunInitialConfig` или snapshot. На уровне бизнес-логики это бывшая текущая `Team`.

Основные правила:

- пользователь может быть участником команды;
- пользователь имеет активный `MissionRun`;
- игровые сервисы работают с активным `MissionRunId`;
- миссионная попытка всегда связана с одним `MissionRun`;
- одна команда может иметь несколько `MissionRun`, но UI-переключение можно сделать позже.

### 2. MissionRuntimeContext

Минимальная сущность runtime-слоя. Она отвечает на вопрос: "текущий `MissionRun` сейчас проходит какую-нибудь миссию?"

Ориентировочная модель:

```csharp
public class MissionRuntimeContext
{
    public int Id { get; set; }
    public required string MissionCode { get; set; }
    public int MissionRunId { get; set; }
    public MissionAttemptStatus Status { get; set; }
    public MissionResultVisibilityMode ResultVisibilityMode { get; set; }
    public DateTime StartedAtUtc { get; set; }
    public DateTime? SubmittedAtUtc { get; set; }
    public DateTime? ReviewedAtUtc { get; set; }
    public DateTime? ResultsPublishedAtUtc { get; set; }
    public bool IsActive { get; set; }
}
```

На первом этапе это отдельная таблица в `OilCaseXContext`, а не JSON внутри `MissionRun`.

Причина: так миссионный слой не смешивается с текущей моделью X и его потом проще перенести в полноценные `Mission`, `MissionAttempt`, `MissionTask`.

### 3. MissionDefinition

На старте миссии можно описывать не через полную CRUD-модель в БД, а через прикладную конфигурацию в коде.

Для первой версии достаточно статического каталога:

```text
MissionDefinition
  Code = "GRR_2026"
  Title
  MissionRunInitialConfigId
  LithologicalModelId
  ResultVisibilityMode
  RestrictionSet
  Tasks
  FinalForm
  ReferenceModel
```

Это позволит быстро собрать ГРР end-to-end, не проектируя преждевременно админку создания любых миссий.

Полноценные таблицы `Mission`, `MissionTask`, `MissionQuestion`, `MissionReferenceModel` появятся после проверки runtime-подхода.

### 4. MissionContextService

Сервис текущего mission-контекста.

Ответственность:

- найти активную миссию по текущему `MissionRunId`;
- вернуть `null`, если активный `MissionRun` работает в обычной песочнице;
- бросить понятную ошибку, если действие требует активной миссии;
- проверять статус попытки перед изменениями.

Пример интерфейса:

```csharp
public interface IMissionContextService
{
    MissionRuntimeContext? GetCurrent(int missionRunId);
    MissionRuntimeContext RequireCurrent(int missionRunId);
    bool HasActiveMission(int missionRunId);
}
```

### 5. MissionStartService

Сервис старта миссии.

Для ГРР основной путь старта - через будущий `MissionRunInitialConfig` (сейчас `TeamInitialConfig`), потому что он уже умеет:

- стартовые ресурсы;
- размер карты;
- стартовые объекты;
- стартовые скважины;
- ГИС, керн и ГДИ по стартовым скважинам.

Текущий `TeamManagerService.InitTeam` после рефактора должен стать `MissionRunManagerService.InitMissionRun`. Он уже делает большую часть работы: создает карту, покупает стартовые объекты, создает стартовые скважины и переводит их в ликвидированное состояние. Для ГРР это приемлемый стартовый вариант: скважины доступны для просмотра, но не становятся добывающим фондом.

Путь через snapshot-шаблон оставить вторым режимом, но не делать его обязательным для первой миссии.

### 6. MissionPolicyService

Сервис backend-ограничений.

Важно: UI может скрывать кнопки, но честность миссии должна обеспечиваться на backend.

Policy должен проверяться в существующих сервисах X, где реально меняется игровое состояние:

| Действие | Точка интеграции |
| --- | --- |
| Покупка сейсмики | `PurchasedSeismicService.PurchaseSeismic` |
| Создание кустовой / скважины | `PurchasedWellpadService.PurchaseWellpad`, `BoreholeDevelopmentService.PurchaseBorehole` |
| Исследования | `BoreholeResearchService.PurchaseLogName` |
| Керн | `BoreholeDevelopmentService.SetCoreSelection` |
| Перфорация / прокси испытания | `DrillingService.PurchasePerforation` |
| Статусы скважин | `BoreholeDevelopmentService.ChangeStatus`, `ChangeBoreholeStatus` |
| Эксплуатационные параметры | `ChangeBHP`, `ChangeChokeBean`, `ChangeInjectivity` |
| Обустройство | `PurchasedOOAService`, `PurchasedNodeService`, `PurchasedPipeService` |
| Завершение хода после отправки | `CompleteMoveService.CompleteMoveAsync` |

Если активной миссии нет, policy ничего не запрещает. Но игровые сервисы все равно должны получать активный `MissionRunId`, а не старый `TeamId`.

Для ГРР MVP policy должен уметь:

- запретить сеть, трубы и промысловые узлы;
- запретить новое обустройство, кроме явно разрешенных стартовых объектов;
- разрешить только одиночные разведочные скважины;
- ограничить сейсмику максимумом 8 профилей;
- запретить добычные и нагнетательные сценарии;
- заблокировать игровые изменения после отправки финальной формы.

### 7. MissionUiPolicyService

Сервис для фронта. Он не источник безопасности, а единая подсказка интерфейсу.

Для ГРР должен отдавать:

- главная - доступна;
- карта - доступна с ограничениями;
- бурение - доступно с ограничениями;
- результаты - доступны;
- экономика - только затраты;
- мониторинг и завершение хода - доступны;
- статистика - скрыта;
- добычные показатели и ППД - скрыты.

### 8. MissionEventService

События нужны только для фактов, которые нельзя надежно восстановить из финального состояния X.

Примеры:

- игрок открыл результаты стартовой скважины;
- игрок открыл результат сейсмики;
- игрок открыл финальную форму;
- игрок отправил ответы.

Покупки и созданные объекты можно считать из `Purchased*`, но события покупки все равно полезны для audit-ленты.

Минимальная модель:

```csharp
public class MissionEvent
{
    public long Id { get; set; }
    public int MissionRuntimeContextId { get; set; }
    public int MissionRunId { get; set; }
    public required string UserId { get; set; }
    public required string EventType { get; set; }
    public string? EntityType { get; set; }
    public string? EntityId { get; set; }
    public string PayloadJson { get; set; } = "{}";
    public DateTime CreatedAtUtc { get; set; }
}
```

Для progress-событий нужна дедупликация, например просмотр стартовой скважины считается один раз по паре `EventType + EntityId`.

### 9. MissionProgressService

Сервис живого прогресса.

Он не должен сохранять финальный результат. Он просто читает:

- `MissionRuntimeContext`;
- `MissionEvent`;
- состояние X: `PurchasedSeismic`, `PurchasedBorehole`, `PurchasedLogName`, керн, перфорации, бюджеты;
- конфиг задач миссии.

Для ГРР публичные задачи:

| Код | Что означает |
| --- | --- |
| `START_WELL_ANALYSIS` | просмотр и классификация стартовых скважин |
| `SEISMIC_PROGRAM` | программа сейсмики |
| `EXPLORATION_DRILLING` | новые разведочные скважины |
| `RESEARCH_PROGRAM` | обязательный комплекс исследований |
| `PRELIMINARY_RESERVES` | итоговая интерпретация и запасы |

Прогресс должен показывать игроку ход выполнения, но не раскрывать эталон и не подсказывать правильный контур.

### 10. MissionFormService

Финальная форма ГРР должна быть структурированной, не просто текстовым отчетом.

MVP-поля:

- классификация 10 стартовых скважин;
- предполагаемые продуктивные интервалы;
- выбор контура залежи из заранее подготовленных вариантов;
- контакты;
- площадь;
- средняя эффективная толщина;
- пористость;
- насыщенность;
- OOIP / OGIP;
- текстовое обоснование.

Свободное рисование полигона отложить. Для первой версии выбрать `MapContourChoice`, потому что это намного проще проверить автоматически и проще встроить в текущий интерфейс.

### 11. MissionEvaluator

Автоматическая проверка запускается после отправки финальной формы.

Она читает три источника:

- текущее состояние X;
- события миссии;
- ответы игрока.

Для ГРР evaluator должен считать:

- сколько стартовых скважин просмотрено;
- насколько верно классифицированы стартовые скважины;
- ошибку интервалов;
- количество и направления сейсмических профилей;
- количество новых скважин и попадание в целевые зоны;
- полноту исследований;
- ошибку по запасам и подсчетным параметрам.

Экспертная комиссия может подтвердить или изменить итоговое решение. Автоматический результат - это основа для review, а не единственный источник истины.

## Что не делаем в первой итерации

Чтобы фича не расползлась, в первой итерации не делаем:

- универсальную админку создания любых миссий;
- свободное рисование контура залежи;
- полноценный конструктор arbitrary evaluation rules;
- миграцию всех старых аналитических документов в новую структуру.

При этом рефактор `Team` делаем до mission runtime. Но не обязательно сразу делать красивое переключение нескольких миссий в UI: достаточно подготовить правильную модель и активный `MissionRun`.

## Последовательность разработки

### Этап 0. Развести Team и MissionRun

Цель: убрать двусмысленность до того, как на нее ляжет mission runtime.

Сделать:

- переименовать текущую игровую `Team` в `MissionRun` на уровне доменной модели и сервисов;
- переименовать связанные игровые сущности: `TeamInitialConfig -> MissionRunInitialConfig`, `TeamMap -> MissionRunMap`, `TeamBudget -> MissionRunBudget`, `TeamPermission -> MissionRunPermission`;
- переименовать сервисы и DTO вокруг игрового состояния: `TeamManager`, `TeamSnapshot`, `TeamSave`, `TeamRestore`, `TeamInitialConfigService`, `TeamResult`, `TeamSaveResult`;
- ввести настоящую `Team` как группу пользователей;
- ввести `TeamMember`;
- заменить прямую связь `User.TeamId` на членство и активный `MissionRunId`;
- обновить `UserService`: вместо `GetUserTeam` ввести явный метод получения активного `MissionRun`;
- обновить JWT claim: активный игровой контекст должен называться `MissionRunId`;
- пройтись по `MissionRunManagerService`, `MissionRunSnapshotService`, `MissionRunPermission`, `MissionRunBudget`, `MissionRunMap`, `Purchased*` и зафиксировать, где старый `TeamId` означает `MissionRunId`;
- после стабилизации переименовать колонки и DTO, чтобы код и БД говорили одним языком.

Готово, когда пользователь авторизуется, получает активный `MissionRun`, а игровые действия работают через `MissionRunId`; настоящая `Team` существует отдельно и не хранит ресурсы, карту, скважины или HDM-сессию.

### Этап 1. Runtime-контекст миссии

Цель: научить backend понимать, что текущий `MissionRun` находится внутри миссии.

Сделать:

- модели `MissionRuntimeContext`, `MissionEvent`;
- enum статусов и режимов видимости результата;
- `DbSet` в `OilCaseXContext`;
- миграцию;
- `MissionContextService`;
- минимальный endpoint `GET /Api/V1/Missions/Current`.

Готово, когда обычная песочница работает как раньше, а для миссионного `MissionRun` можно получить текущий контекст.

### Этап 2. Старт ГРР

Цель: запускать первую миссию как отдельное игровое состояние X.

Сделать:

- `MissionDefinition` для `GRR_2026`;
- старт через `MissionRunInitialConfig`;
- создание `MissionRuntimeContext`;
- подготовить или заполнить `MissionRunInitialConfig` ГРР: 1095 TU, 0 OC, 500 EU, 150 WFU, стартовые объекты, 10 стартовых скважин;
- проверить, что стартовые скважины доступны для просмотра в статусе `Liquidated`.

Готово, когда игрок получает отдельный миссионный `MissionRun` с правильными стартовыми условиями.

### Этап 3. Policy и UI-policy

Цель: миссия реально управляет доступными действиями.

Сделать:

- `MissionPolicyService`;
- `MissionUiPolicyService`;
- endpoint `GET /Api/V1/Missions/Current/UiPolicy`;
- встроить policy-check в ключевые сервисы X.

Готово, когда запрещенные действия нельзя выполнить прямым API-вызовом, а фронт получает понятную карту доступности.

### Этап 4. События и прогресс

Цель: показать игроку ход выполнения миссии без финальной оценки.

Сделать:

- `MissionEventService`;
- запись событий просмотра стартовых скважин и сейсмики;
- запись событий ключевых действий;
- `MissionProgressService`;
- endpoint `GET /Api/V1/Missions/Current/Progress`.

Готово, когда по ГРР считаются основные задачи: стартовые скважины, сейсмика, бурение, исследования.

### Этап 5. Финальная форма

Цель: собрать интерпретацию игрока в проверяемом виде.

Сделать:

- `MissionFormService`;
- endpoint получения формы;
- сохранение черновика;
- отправку финальной формы;
- перевод статуса в `OnReview`;
- запрет дальнейших игровых изменений после отправки.

Готово, когда игрок может завершить миссию и отправить структурированный ответ.

### Этап 6. Автопроверка и комиссия

Цель: получить осмысленный итог прохождения.

Сделать:

- `MissionEvaluator`;
- сохранение результата проверки;
- минимальный admin review;
- публикацию результатов;
- player endpoint итогов.

Готово, когда эксперт может опубликовать решение комиссии, а игрок видит итоговый разбор.

### Этап 7. Постоянный домен миссий

Цель: после проверки MVP перенести конфиги в нормальную доменную модель.

Добавить:

- `Mission`;
- `MissionAssignment`;
- `MissionAttempt`;
- `MissionTask`;
- `MissionQuestion`;
- `MissionAnswer`;
- `MissionReferenceModel`;
- `MissionEvaluationResult`;
- `MissionTaskResult`;
- `FunctionalRestrictionSet`.

Готово, когда ГРР работает уже не как hardcoded runtime-сценарий, а как запись в БД.

## Зависимости по данным ГРР

До реализации этапов 5-6 нужно явно подготовить эталон первой миссии:

- список стартовых скважин и правильная классификация;
- правильные интервалы;
- допустимые варианты контура;
- эталонные контакты;
- эталонные подсчетные параметры;
- эталонные OOIP / OGIP;
- зоны для проверки новых скважин;
- правило, что считать полноценным комплексом исследований.

Отдельный риск - "испытание интервала". В текущем X есть ГДИ/каротажи, перфорации и интервенции, но не очевидно, что есть отдельная сущность испытания продуктивного интервала. Для MVP принимаем временное правило: `RESEARCH_PROGRAM` считается выполненной, если есть ГДИ или согласованный технический прокси через `PurchasedPerforation` / `PurchasedIntervention`.

## Первые конкретные задачи

1. Переименовать текущий смысл `Team` в `MissionRun` в доменной модели.
2. Ввести настоящую `Team` и `TeamMember`.
3. Перевести `User.TeamId` / JWT / `UserService.GetUserTeam` на активный `MissionRunId`.
4. Обновить игровые сервисы так, чтобы они явно работали с `MissionRun`.
5. Проверить и заполнить `MissionRunInitialConfig` для ГРР.
6. Добавить `MissionRuntimeContext` и `MissionEvent` в доменную модель.
7. Добавить `MissionContextService`.
8. Добавить hardcoded `MissionDefinition` для `GRR_2026`.
9. Добавить `MissionPolicyService` с первыми правилами: сейсмика, одиночные скважины, запрет сети и добычных статусов.
10. Добавить `UiPolicy` для фронта.
11. Добавить события просмотра стартовых скважин.
12. Добавить progress по `START_WELL_ANALYSIS` и `SEISMIC_PROGRAM`.

После этих задач уже можно будет увидеть живой скелет миссии, не заходя в тяжелую часть финальной проверки.

## Решения, которые нужно принять перед кодом

| Вопрос | Предлагаемое решение для MVP |
| --- | --- |
| Старт ГРР через `MissionRunInitialConfig` или snapshot? | Через `MissionRunInitialConfig`; snapshot оставить расширением. |
| Текущую `Team` переименовываем сейчас? | Да. Сначала делаем `MissionRun`, затем mission runtime. |
| Настоящая `Team` нужна до ГРР? | Да, но без сложного UI переключения миссий на первом шаге. |
| Что кладем в JWT? | Минимум `MissionRunId`; `TeamId` можно добавить для настоящей команды, но не использовать как игровой контекст. |
| Контур залежи рисовать или выбирать? | Выбирать из вариантов. |
| Сейсмика: жесткий лимит 8 или штраф за лишнее? | Жесткий backend-лимит 8 для первой версии. |
| Стартовые скважины в статусе `Liquidated` допустимы? | Да, если просмотр результатов не ломается. Это нужно проверить первым тестом. |
| Что делать после отправки формы? | Перевести попытку в `OnReview` и заблокировать игровые изменения. |
| Результат показывать сразу? | Нет, для ГРР режим `AfterManualPublish`. |
