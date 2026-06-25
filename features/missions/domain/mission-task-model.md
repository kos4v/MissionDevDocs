# Задачи, прогресс и ответы миссии

## MissionTask

Задача из пула. Поля: `Id`, `Code`, `Title`, `Description`, `Kind` (`EnumMissionTaskKind`), `EvaluationRuleJson`, `MaxScore`, `IsRequired`.

`Kind`: `ActionBased` | `SubmissionBased` | `Mixed`.

## MissionTaskAssignment

Включение задачи в конкретную миссию с миссионными параметрами: `MaxScore`, `SortOrder`, `IsRequired`.

## MissionTaskMetric

Фактическая метрика для отображения в прогрессе или итогах. Поля: `Code`, `Title`, `Kind`, `CalculationRuleJson`, `Unit`, `SortOrder`.

## Task-абстракции в коде

Каждая задача реализует `MissionTaskBase`:

```text
MissionTaskBase
  Code          — из имени класса (WellsViewedTask → "WellsViewed")
  InitTask()    → MissionTask          // фабрика для bootstrap
  InitTaskProgress(missionRunId)       // создаёт запись прогресса
  Decide(missionRunId)  → IDecision   // пересчитывает прогресс и сохраняет
```

Наследник переопределяет: `BuildDefinition()`, `BuildInitialValueJson()`, `Evaluate()`, `BuildDecision()`.

`TaskEvaluation(ValueJson, Status, Score, Completed, Total)` — результат пересчёта.

`MissionTaskBootstrapService.Bootstrap()` — сидирует в каталог задачи из `IEnumerable<ITask>` при старте.

## MissionAttemptTaskProgress

Прогресс задачи в рамках попытки.

Поля: `Id`, `MissionAttemptId`, `MissionTaskId`, `Status` (`EnumMissionTaskProgressStatus`), `Score`, `ValueJson`, `CalculatedAtUtc`.

`EnumMissionTaskProgressStatus`: `NotStarted | InProgress | Passed | Failed | NotApplicable`.

`ValueJson` хранит состояние расчёта (например, `{boreholesViewed: {1: true, 2: false}}`).

## Реализованные задачи

### WellsViewed (WellsViewedTask)

Задача «Просмотр стартовых скважин»:

- `InitTaskProgress`: фиксирует все `PurchasedBorehole` прохождения как стартовые (`{boreholeId: false}`).
- `Evaluate`: ищет `MissionEvent` с `ActionPolicyKey = "Boreholes.Research.View"` и `EntityType = "PurchasedBorehole"`, помечает просмотренные, `Score = MaxScore * completed / total`.
- `BuildDecision` → `WellsViewedDecision(ViewedCount, TotalCount, IsPassed)`.

## MissionSubmission

Пользовательские ответы, которые нельзя восстановить из `Purchased*` и `MissionEvent`.

Для `GRR_2026`: классификация скважин, продуктивные интервалы, контур залежи, контакты, подсчётные параметры, запасы.
