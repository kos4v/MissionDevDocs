# Policy и прогресс миссии

## ActionPolicy restrictions

Миссия добавляет ограничения в общий слой `ActionPolicy` через `PolicySet`, привязанный к `Mission`.

Для `GRR_2026`:

| Блок | Ограничение |
| --- | --- |
| Сеть | создание труб и узлов запрещено |
| ОО | строительство новых объектов запрещено |
| Добычные статусы | добыча, нагнетание, промышленная эксплуатация запрещены |
| Экономика добычи | показатели скрыты/заблокированы |
| После Reviewed | все изменения X запрещены |

`ActionPolicySnapshot` читает ограничения из `Mission → PolicySet`. `UiPolicyService` строит фронт-проекцию.

## MissionAttemptService

Сервис текущего прохождения:

- `GetCurrent(missionRunId) → MissionAttempt?` — возвращает `null` для обычной песочницы.
- `RequireCurrent(missionRunId)` — бросает, если attempt отсутствует.
- `CreateAttempt(args)` — создаёт `MissionRun` + `MissionAttempt`, инициализирует прогресс задач.

## Прогресс задач

Прогресс пересчитывается через `ITask.Decide(missionRunId)` и сохраняется в `MissionAttemptTaskProgress`.

Источники данных по задачам `GRR_2026`:

| Задача | Источник |
| --- | --- |
| `WellsViewed` | `MissionEvent[Boreholes.Research.View]` + `PurchasedBorehole` |
| `SeismicProgram` | `PurchasedSeismic` + `MissionEvent[Map.Seismic.Create]` |
| `ExplorationDrilling` | `PurchasedBorehole` (новые) |
| `ResearchProgram` | `PurchasedLogName`, керн, ГДИ |
| `PreliminaryReserves` | `MissionSubmission.AnswerJson` |
