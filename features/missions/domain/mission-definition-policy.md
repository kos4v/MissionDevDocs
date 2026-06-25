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
- `CreateAttempt(args)` — создаёт `MissionRun` + `MissionAttempt`. Инициализация прогресса задач ещё не подключена.

## Прогресс задач

Прогресс пересчитывается через `ITask.Decide(missionRunId)` и сохраняется в `MissionAttemptTaskProgress`.

Источники данных по задачам `GRR_2026`:

| Задача | Источник |
| --- | --- |
| `WellsViewed` | `MissionEvent[Boreholes.Research.View]` + `PurchasedBorehole` |
| `SeismicProgram` | `PurchasedSeismic` + `MissionEvent[Map.Seismic.Create]` |
| `NewBoreholeResearch` | `MissionEvent[Boreholes.Create]` + `MissionEvent[Boreholes.Research.View]` |
| `WellClassification` | `TaskForm` + `Submit(answerJson)` |

## API задач

Submission-based задачи используют общий endpoint:

```text
GET  /Api/V1/MissionTask/{code}/Form
POST /Api/V1/MissionTask/{code}/Submit
```

`Submit` размечен `ActionPolicy.Mission.Tasks.Submit`.
