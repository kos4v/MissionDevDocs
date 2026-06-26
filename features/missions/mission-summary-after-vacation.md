# Сводка по миссиям после отпуска

Дата среза: 2026-06-26.

Этот документ — быстрый вход в состояние фичи, если возвращаешься к ней через пару недель.

## Что уже есть в X

- Домен миссий живёт в БД: `Mission`, `MissionAttempt`, `MissionTask`, `MissionTaskAssignment`, `MissionAttemptTaskProgress`, `MissionSubmission`, `MissionEvent`.
- `MissionRun` больше не равен команде. Команда называется `Squad`, владеет `MissionRun` через `OwnerSquadId`.
- Миссия назначается админом на `Squad`: создаётся отдельный `MissionRun` и `MissionAttempt`.
- Пользователь видит доступные ему attempts через `GET /Api/V1/MissionSelection/AvailableAttempts` и выбирает нужный `MissionRun`.
- Задачи берутся из общего пула `MissionTask`, а миссия собирается через `MissionTaskAssignment`.
- У `MissionTaskAssignment` есть `GroupName`, `SortOrder`, `MaxScore`, `IsRequired`; задача в миссии уникальна.
- У задач есть теги: `MissionTaskTag` и `MissionTaskTagLink`.
- Прогресс задач считается через `ITask.Decide(missionRunId)` и хранится в `MissionAttemptTaskProgress`.
- Прогресс создаётся лениво: при списке, submit или ручном recalculate, если записи ещё нет.
- `MissionEventActionFilter` пишет события по успешным API actions с `[ActionPolicy]`.
- `MissionTaskBootstrapService` на старте сидирует зарегистрированные `ITask` в каталог и валидирует, что в БД нет задач без C#-класса.
- В `OilCaseX.Front` есть выбор миссии и вкладка `Задачи` с прогрессом, группами, тегами, формами, submit и ручным recalculate.
- В `OilCaseX.AdminPanel` есть таб миссий: каталог миссий, назначения задач, теги задач, attempts и squads.
- Для новой витрины миссий есть временные mock endpoints в `Views/Browser/Missions/Showcase`.

## Зарегистрированные task-классы

DEMO / tutorial:

- `MapViewedTask`
- `SeismicOrderedTask`
- `BoreholeDrilledTask`
- `ResearchOrderedTask`
- `ProductionBoreholeBuiltTask`
- `FacilityBuiltTask`
- `PipelineBuiltTask`
- `CostsViewedTask`
- `TurnCompletedTask`
- `MissionProgressCheckedTask`

GRR / аналитические:

- `WellsViewedTask`
- `SeismicProgramTask`
- `NewBoreholeResearchTask`
- `WellClassificationTask`

## Важные API

Пользовательский контур:

- `GET /Api/V1/MissionSelection/AvailableAttempts`
- `POST /Api/V1/SelectMissionRun/{missionRunId}`
- `GET /Api/V1/MissionTask`
- `GET /Api/V1/MissionTask/Progress`
- `GET /Api/V1/MissionTask/{code}/Form`
- `POST /Api/V1/MissionTask/{code}/Submit`
- `POST /Api/V1/MissionTask/Recalculate`
- `POST /Api/V1/MissionTask/{code}/Recalculate`

Админка:

- `Api/V1/Admin/Mission/*`
- `Api/V1/Admin/MissionAttempt/*`
- `Api/V1/Admin/MissionTaskCatalog/*`
- `Api/V1/Admin/MissionTaskTag/*`
- `Api/V1/Admin/Squad/*`

Витрина миссий на моках:

- `GET /Views/Browser/Missions/Showcase`
- `GET /Views/Browser/Missions/Showcase/{missionId}`
- `POST /Views/Browser/Missions/Showcase/{missionId}/Attempts`
- `POST /Views/Browser/Missions/Showcase/Attempts/{attemptId}/Select`

## Что важно не забыть

- `EnumMissionAttemptStatus` начинается с `1`: `NotStarted = 1`, `InProgress = 2`, дальше по порядку.
- `MissionAttemptResult` для витрины отдаёт `StartedAtUtc`, а не порядковый номер попытки.
- `MissionListItemResult.Progress` сейчас массив `MissionAttemptStatusCountResult`; в моках каждый статус добавлен по 2 раза.
- `WellClassification` ждёт строгий JSON вида `{"answers": {"1": "Нефтяная"}}`, не произвольный плоский формат.
- `MissionEvent` не должен ломать основное игровое действие: ошибка записи логируется.
- `Map.Seismic.Create` уже требует entity context, но endpoint покупки сейсмики ещё возвращает просто `Ok(id)`.
- `Boreholes.Research.View` пока `Open`, поэтому для задач просмотра скважин надо отдельно довести entity context.

## Что осталось сделать

1. Дочинить запись entity context для событий, от которых зависят action-based задачи:
   - `Map.Seismic.Create` должен возвращать `Ok<PurchasedSeismic>(..., purchasedSeismicId)`;
   - `Boreholes.Research.View` нужно перевести в entity-action или явно прокинуть `PurchasedBorehole` + `boreholeId`.
2. Решить постоянную точку пересчёта задач после записи `MissionEvent`: сейчас есть ручной `Recalculate`.
3. Сделать lifecycle-команды attempt: `Submit`, `Review`, `PublishResults`, `Cancel`, `Block`.
4. После `Submitted`/`Reviewed`/`ResultsPublished` запретить мутации через policy, оставив просмотр.
5. Досидировать реальные `Mission` для DEMO и GRR, назначить задачи, группы и теги.
6. Создать `MissionRunInitialConfig` для DEMO. Сейчас в коде есть `October2025` и `GRR_2026`, но DEMO-конфига нет.
7. Создать `PolicySet` для DEMO и GRR.
8. Проверить весь пользовательский сценарий на реальной БД: admin создаёт mission/attempt, user выбирает attempt, проходит задачи, пересчитывает прогресс.
9. Для GRR достроить задачи 2/2а/3: эталонная ГДМ, интервалы, контакты, запасы, контур, форма интерпретации.
10. Подключить UI policy states к элементам страницы прогресса и витрины.

## Откуда начинать

Самый короткий рабочий маршрут:

1. Довести entity context для `Map.Seismic.Create` и `Boreholes.Research.View`.
2. Засидировать DEMO mission на существующих DEMO task-классах.
3. Назначить DEMO на тестовый `Squad`.
4. Проверить `MissionProgressPage` в `OilCaseX.Front`.
5. После DEMO переходить к GRR: `WellsViewed`, `SeismicProgram`, `NewBoreholeResearch`, `WellClassification`.
