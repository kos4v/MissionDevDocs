# Базовая модель миссий

## Mission

`Mission` хранит сценарий поверх `MissionRunInitialConfig`:

- код, название, описание, флаг публикации;
- ссылка на `MissionRunInitialConfig` и `LithologicalModelId`;
- режим публикации результатов (`EnumMissionResultVisibilityMode`);
- состав задач (`MissionTaskAssignment[]`) с группами, порядком и миссионными баллами;
- `PolicySet` с ограничениями действий.

## Назначение миссии

1. Админ выбирает опубликованную `Mission` и `Squad`.
2. `MissionAttemptService.CreateAttempt` создаёт отдельный `MissionRun` из `Mission.MissionRunInitialConfigId`.
3. `MissionRun.OwnerSquadId` получает выбранную команду.
4. Создаётся `MissionAttempt` со статусом `InProgress`.
5. Все пользователи `Squad` видят attempt через `MissionSelection`.

## MissionAttempt

Конкретное прохождение миссии на конкретном `MissionRun`.

Поля: `Id`, `MissionId`, `MissionRunId`, `Status` (`EnumMissionAttemptStatus`), `StartedAtUtc`, `SubmittedAtUtc`, `ReviewedAtUtc`, `ResultsPublishedAtUtc`.

Ограничения: один `MissionRun` — один `MissionAttempt`; обычная песочница может не иметь attempt.

Прогресс задач сейчас создаётся лениво при чтении списка задач, submit или ручном recalculate.

## MissionTask и executable task

`MissionTask` — запись каталога задач в БД. Она хранит метаданные, `Kind`, `EvaluationRuleJson`, `MaxScore`, `IsRequired` и связи с тегами.

`MissionTaskAssignment` — включение задачи в конкретную миссию: `MissionId`, `MissionTaskId`, `GroupName`, `MaxScore`, `SortOrder`, `IsRequired`. Пара `MissionId + MissionTaskId` уникальна.

Исполняемая логика задачи живёт в C#-классах `ITask`:

- `MissionTaskBase` — action-based задачи, которые пересчитываются по `MissionEvent`;
- `SubmittableTaskBase` — задачи с явной отправкой ответа через форму;
- `MissionTaskBootstrapService` — сидирует зарегистрированные `ITask` в каталог при старте приложения.

Текущие executable-задачи: `MapViewed`, `SeismicOrdered`, `BoreholeDrilled`, `ResearchOrdered`, `ProductionBoreholeBuilt`, `FacilityBuilt`, `PipelineBuilt`, `CostsViewed`, `TurnCompleted`, `MissionProgressChecked`, `WellsViewed`, `SeismicProgram`, `NewBoreholeResearch`, `WellClassification`.

## Enums

**`EnumMissionAttemptStatus`:** `NotStarted = 1`, `InProgress = 2`, `Submitted = 3`, `Reviewed = 4`, `ResultsPublished = 5`, `Cancelled = 6`, `Blocked = 7`.

**`EnumMissionResultVisibilityMode`:** `Immediate`, `AfterAutoCheck`, `AfterExpertReview`, `AfterManualPublish`.

## MissionEvent

Журнал mission-событий — только факты, которые нельзя восстановить из `Purchased*`.

Поля: `Id`, `MissionAttemptId`, `MissionRunId`, `UserId`, `ActionPolicyKey`, `EntityType`, `EntityId`, `Route`, `PayloadJson`, `CreatedAtUtc`.

Подробнее: [mission-event-model.md](mission-event-model.md).
