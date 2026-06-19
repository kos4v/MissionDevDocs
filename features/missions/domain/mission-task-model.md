# Задачи, критерии, метрики и ответы миссии

## MissionTask

`MissionTask` - задача из общего пула задач. Ее можно использовать в разных миссиях.

В `GRR_2026` задачи из пула включаются в миссию через `MissionTaskAssignment`.

```csharp
public class MissionTask
{
    public int Id { get; set; }
    public required string Code { get; set; }
    public required string Title { get; set; }
    public string? Description { get; set; }
    public EnumMissionTaskKind Kind { get; set; }
    public List<MissionTaskCriterion>? Criteria { get; set; }
    public List<MissionTaskMetric>? Metrics { get; set; }
    public List<MissionTaskAssignment>? Assignments { get; set; }
}
```

Первые задачи `GRR_2026`:

| Code | Смысл |
| --- | --- |
| `START_WELL_ANALYSIS` | изучить стартовые скважины |
| `SEISMIC_PROGRAM` | спланировать и купить сейсмические профили |
| `EXPLORATION_DRILLING` | пробурить одиночные разведочные скважины |
| `RESEARCH_PROGRAM` | заказать исследования по новым скважинам |
| `PRELIMINARY_RESERVES` | отправить предварительную интерпретацию и запасы |

## MissionTaskAssignment

`MissionTaskAssignment` - включение задачи из пула в конкретную миссию.

Эта сущность хранит параметры, которые зависят от миссии, а не от самой задачи: порядок, обязательность и максимальный вес.

```csharp
public class MissionTaskAssignment
{
    public int Id { get; set; }
    public int MissionId { get; set; }
    public Mission? Mission { get; set; }
    public int MissionTaskId { get; set; }
    public MissionTask? MissionTask { get; set; }
    public decimal MaxScore { get; set; }
    public int SortOrder { get; set; }
    public bool IsRequired { get; set; }
}
```

Так одна и та же задача может быть переиспользована в другой миссии с другим порядком, весом или обязательностью.

## MissionTaskCriterion

`MissionTaskCriterion` - проверяемый подпункт задачи. Он нужен, потому что одна задача из описания миссии обычно состоит из нескольких условий.

```csharp
public class MissionTaskCriterion
{
    public int Id { get; set; }
    public int MissionTaskId { get; set; }
    public MissionTask? MissionTask { get; set; }
    public required string Code { get; set; }
    public required string Title { get; set; }
    public string? Description { get; set; }
    public EnumMissionTaskCriterionKind Kind { get; set; }
    public string EvaluationRuleJson { get; set; } = "{}";
    public decimal MaxScore { get; set; }
    public int SortOrder { get; set; }
    public bool IsRequired { get; set; }
}
```

Пример для `START_WELL_ANALYSIS`:

| Code | Что проверяет |
| --- | --- |
| `START_WELLS_VIEWED` | открыты результаты всех 10 стартовых скважин |
| `START_WELLS_CLASSIFIED` | все 10 скважин классифицированы |
| `PRODUCTIVE_INTERVALS_SELECTED` | для продуктивных и неопределенных скважин указан интервал |

Пример для `SEISMIC_PROGRAM`:

| Code | Что проверяет |
| --- | --- |
| `SEISMIC_MIN_COUNT` | заказано минимум 4 новых профиля |
| `SEISMIC_MAX_COUNT` | заказано не больше 8 новых профилей |
| `SEISMIC_NS_COUNT` | есть минимум 2 профиля Север-Юг |
| `SEISMIC_WE_COUNT` | есть минимум 2 профиля Запад-Восток |

## MissionTaskMetric

`MissionTaskMetric` - фактическая метрика по задаче. Метрика может отображаться в прогрессе или итогах, даже если сама по себе не является обязательным критерием.

```csharp
public class MissionTaskMetric
{
    public int Id { get; set; }
    public int MissionTaskId { get; set; }
    public MissionTask? MissionTask { get; set; }
    public required string Code { get; set; }
    public required string Title { get; set; }
    public EnumMissionTaskMetricKind Kind { get; set; }
    public string CalculationRuleJson { get; set; } = "{}";
    public string? Unit { get; set; }
    public int SortOrder { get; set; }
}
```

Примеры метрик `GRR_2026`:

| Code | Что показывает |
| --- | --- |
| `SEISMIC_TOTAL_COUNT` | количество заказанных профилей |
| `SEISMIC_PROSPECTIVE_ZONE_COVERAGE` | доля профилей, пересекающих перспективную зону |
| `EXPLORATION_BOREHOLES_TOTAL_COST` | затраты ОС на новые скважины |
| `EXPLORATION_BOREHOLES_SUCCESS_RATE` | доля успешных скважин |
| `RESERVES_ERROR_PERCENT` | ошибка по запасам относительно эталона |

## MissionAttemptCriterionProgress

`MissionTaskCriterion` описывает критерий один раз в рамках задачи из пула. Для конкретного прохождения состояние критерия хранится отдельно.

```csharp
public class MissionAttemptCriterionProgress
{
    public long Id { get; set; }
    public int MissionAttemptId { get; set; }
    public MissionAttempt? MissionAttempt { get; set; }
    public int MissionTaskCriterionId { get; set; }
    public MissionTaskCriterion? MissionTaskCriterion { get; set; }
    public EnumMissionCriterionProgressStatus Status { get; set; }
    public decimal? Score { get; set; }
    public string ValueJson { get; set; } = "{}";
    public DateTime CalculatedAtUtc { get; set; }
}
```

Этот слой можно обновлять при пересчете progress. Если решим считать progress полностью on-demand, таблица может появиться позже, но доменная связь остается такой: критерий принадлежит задаче, прогресс критерия принадлежит attempt.

## MissionSubmission

`MissionSubmission` хранит пользовательские ответы, которые нельзя восстановить из `Purchased*` и `MissionEvent`.

```csharp
public class MissionSubmission
{
    public int Id { get; set; }
    public int MissionAttemptId { get; set; }
    public MissionAttempt? MissionAttempt { get; set; }
    public int Version { get; set; }
    public string AnswerJson { get; set; } = "{}";
    public DateTime CreatedAtUtc { get; set; }
    public DateTime? SubmittedAtUtc { get; set; }
    public bool IsSubmitted { get; set; }
}
```

В `GRR_2026` сюда попадают:

- классификация стартовых скважин;
- выбранные продуктивные интервалы;
- контур залежи или выбранный вариант контура;
- продуктивные объекты и контакты;
- площадь, толщины, пористость, насыщенность;
- предварительные запасы нефти/газа.

## Что не смешиваем

`MissionTask` описывает задачу из общего пула.

`MissionTaskAssignment` описывает, как задача включена в конкретную миссию.

`MissionTaskCriterion` описывает, что нужно проверить.

`MissionTaskMetric` описывает, что нужно показать как фактическую метрику.

`MissionAttemptCriterionProgress` хранит состояние критерия для конкретного прохождения.

`MissionSubmission` хранит ответы игрока.

`MissionEvent` хранит факты действий: просмотр, покупка, открытие формы, отправка.

`Purchased*` хранит игровое состояние X: сейсмику, скважины, исследования, затраты и ТУ.
