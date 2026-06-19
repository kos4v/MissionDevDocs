# Базовая модель миссий

## Зачем отдельная Mission

`MissionRunInitialConfig` задает стартовое игровое состояние: ресурсы, карту, стартовые скважины, ОО и другие данные, из которых создается `MissionRun`.

`Mission` хранит сценарий, которого нет в стартовом конфиге:

- код и название миссии;
- описание и публикацию;
- связь со стартовым `MissionRunInitialConfig`;
- литологическую модель;
- режим публикации результатов;
- состав задач из общего пула;
- набор action policy restrictions.

`MissionRunInitialConfig` остается техническим стартовым конфигом. `Mission` становится точкой входа, из которой понятно, какой стартовый конфиг, какие задачи и какие ограничения нужно применить.

## Mission

```csharp
public class Mission
{
    public int Id { get; set; }
    public required string Code { get; set; }
    public required string Title { get; set; }
    public string? Description { get; set; }
    public int MissionRunInitialConfigId { get; set; }
    public MissionRunInitialConfig? MissionRunInitialConfig { get; set; }
    public int LithologicalModelId { get; set; }
    public EnumMissionResultVisibilityMode ResultVisibilityMode { get; set; }
    public bool IsPublished { get; set; }
    public List<MissionTaskAssignment>? TaskAssignments { get; set; }
}
```

Для `GRR_2026` `Mission.MissionRunInitialConfigId` указывает на конфиг `GRR_2026`, где стартовые `EU` и `WFU` равны `0`, а доступные мощности обеспечиваются стартовыми ОО.

## Старт миссии

Поток старта:

1. Найти опубликованную `Mission` по `Code`.
2. Создать `MissionRun` из `Mission.MissionRunInitialConfigId`.
3. Проставить `MissionRun.LithologicalModelId` из `Mission.LithologicalModelId`.
4. Создать активный `MissionAttempt` для пары `Mission + MissionRun`.
5. Вернуть пользователю новый активный `MissionRun`.

Так `Mission` становится сценарной точкой входа, а `MissionRunInitialConfig` остается только стартовым состоянием X.

## MissionTask, MissionTaskAssignment, MissionTaskCriterion и MissionSubmission

Задачи, их критерии и пользовательские ответы описаны отдельно: [mission-task-model.md](mission-task-model.md).

Короткая граница ответственности:

- `MissionTask` - задача из общего пула задач;
- `MissionTaskAssignment` - включение задачи в конкретную миссию с порядком, обязательностью и весом;
- `MissionTaskCriterion` - проверяемый подпункт задачи;
- `MissionSubmission` - ответы игрока, которые нельзя восстановить из `Purchased*` и событий.

## MissionAttempt

`MissionAttempt` - конкретное прохождение миссии на конкретном `MissionRun`.

```csharp
public class MissionAttempt
{
    public int Id { get; set; }
    public int MissionId { get; set; }
    public Mission? Mission { get; set; }
    public int MissionRunId { get; set; }
    public MissionRun? MissionRun { get; set; }
    public EnumMissionAttemptStatus Status { get; set; }
    public DateTime StartedAtUtc { get; set; }
    public DateTime? SubmittedAtUtc { get; set; }
    public DateTime? ReviewedAtUtc { get; set; }
    public DateTime? ResultsPublishedAtUtc { get; set; }
}
```

Ограничения MVP:

- один `MissionRun` может быть связан максимум с одним `MissionAttempt`;
- повторное прохождение той же миссии создается как новый `MissionAttempt` с новым `MissionRun`;
- обычная песочница может не иметь `MissionAttempt`;
- если активный `MissionRun` связан с `MissionAttempt`, сервисы X применяют mission policy;
- после submit игровые изменения закрываются через `ActionPolicy`.

## Mission enum

Mission enum лежат в `OilCaseX.Lithological.Domain/Models/Enums/Missions`.

### EnumMissionAttemptStatus

`EnumMissionAttemptStatus` описывает lifecycle конкретного прохождения миссии.

Значения: `InProgress`, `Submitted`, `Reviewed`, `ResultsPublished`, `Cancelled`, `Blocked`.

### EnumMissionResultVisibilityMode

`EnumMissionResultVisibilityMode` описывает, когда пользователь увидит результат.

Значения: `Immediate`, `AfterAutoCheck`, `AfterExpertReview`, `AfterManualPublish`.

Для `GRR_2026` целевой режим - `AfterManualPublish`, потому что итог должен выглядеть как решение комиссии после проверки материалов ГРР.

## MissionEvent

Журнал миссионных событий. Он нужен не для всех игровых действий, а только для фактов, которые нельзя надежно восстановить из текущих таблиц.

```csharp
public class MissionEvent
{
    public long Id { get; set; }
    public int MissionAttemptId { get; set; }
    public MissionAttempt? MissionAttempt { get; set; }
    public int MissionRunId { get; set; }
    public string? UserId { get; set; }
    public required string EventType { get; set; }
    public string? EntityType { get; set; }
    public string? EntityId { get; set; }
    public string PayloadJson { get; set; } = "{}";
    public DateTime CreatedAtUtc { get; set; }
}
```

Первые события для ГРР:

| EventType | Когда писать |
| --- | --- |
| `StartBoreholeViewed` | пользователь открыл результаты стартовой скважины |
| `SeismicPurchased` | пользователь заказал сейсмический профиль |
| `ExplorationBoreholePurchased` | пользователь создал новую одиночную разведочную скважину |
| `ResearchPurchased` | пользователь заказал исследование |
| `MissionFinalFormOpened` | пользователь открыл финальную форму |
| `MissionSubmitted` | пользователь отправил миссию |
| `MissionReviewed` | проверка завершена |
| `MissionResultsPublished` | результаты опубликованы пользователю |

Если факт уже надежно лежит в `Purchased*`, событие можно использовать как удобную историю, но не как единственный источник истины.
