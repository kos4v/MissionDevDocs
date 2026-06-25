# Базовая модель миссий

## Mission

`Mission` хранит сценарий поверх `MissionRunInitialConfig`:

- код, название, описание, флаг публикации;
- ссылка на `MissionRunInitialConfig` и `LithologicalModelId`;
- режим публикации результатов (`EnumMissionResultVisibilityMode`);
- состав задач (`MissionTaskAssignment[]`);
- `PolicySet` с ограничениями действий.

## Старт миссии

1. Найти опубликованную `Mission`.
2. Создать `MissionRun` из `Mission.MissionRunInitialConfigId`.
3. Создать `MissionAttempt` для пары `Mission + MissionRun`.
4. Вернуть пользователю новый `MissionRun`.

## MissionAttempt

Конкретное прохождение миссии на конкретном `MissionRun`.

Поля: `Id`, `MissionId`, `MissionRunId`, `Status` (`EnumMissionAttemptStatus`), `StartedAtUtc`, `SubmittedAtUtc`, `ReviewedAtUtc`, `ResultsPublishedAtUtc`.

Ограничения: один `MissionRun` — один `MissionAttempt`; обычная песочница может не иметь attempt.

## MissionTask и executable task

`MissionTask` — запись каталога задач в БД. Она хранит метаданные, `Kind`, `EvaluationRuleJson`, `MaxScore` и `IsRequired`.

Исполняемая логика задачи живёт в C#-классах `ITask`:

- `MissionTaskBase` — action-based задачи, которые пересчитываются по `MissionEvent`;
- `SubmittableTaskBase` — задачи с явной отправкой ответа через форму;
- `MissionTaskBootstrapService` — сидирует зарегистрированные `ITask` в каталог при старте приложения.

Текущие executable-задачи: `WellsViewed`, `SeismicProgram`, `NewBoreholeResearch`, `WellClassification`.

## Enums

**`EnumMissionAttemptStatus`:** `InProgress`, `Submitted`, `Reviewed`, `ResultsPublished`, `Cancelled`, `Blocked`.

**`EnumMissionResultVisibilityMode`:** `Immediate`, `AfterAutoCheck`, `AfterExpertReview`, `AfterManualPublish`.

## MissionEvent

Журнал mission-событий — только факты, которые нельзя восстановить из `Purchased*`.

Поля: `Id`, `MissionAttemptId`, `MissionRunId`, `UserId`, `ActionPolicyKey`, `EntityType`, `EntityId`, `Route`, `PayloadJson`, `CreatedAtUtc`.

Подробнее: [mission-event-model.md](mission-event-model.md).
