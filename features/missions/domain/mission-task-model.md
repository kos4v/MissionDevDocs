# Задачи, прогресс, формы и ответы миссии

## MissionTask

Задача из общего пула. Поля: `Id`, `Code`, `Title`, `Description`, `Kind` (`EnumMissionTaskKind`), `EvaluationRuleJson`, `MaxScore`, `IsRequired`.

`Kind`: `ActionBased` | `SubmissionBased` | `Mixed`.

Задача может иметь теги через `MissionTaskTagLink`.

## MissionTaskAssignment

Включение задачи в конкретную миссию с миссионными параметрами: `MissionId`, `MissionTaskId`, `GroupName`, `MaxScore`, `SortOrder`, `IsRequired`.

Ограничения:

- задача в одной миссии уникальна: `MissionId + MissionTaskId`;
- `GroupName` — название группы задач на странице прогресса. Значение по умолчанию: `Этап 1`.

## MissionTaskTag

Тег задачи для фильтрации и смысловой группировки каталога.

Поля: `Id`, `Code`, `Title`.

Связь с задачами: `MissionTaskTagLink(MissionTaskId, MissionTaskTagId)`, уникальная пара.

## MissionTaskMetric

Фактическая метрика для отображения в прогрессе или итогах. Поля: `Code`, `Title`, `Kind`, `CalculationRuleJson`, `Unit`, `SortOrder`.

## Task-абстракции в коде

Каждая executable-задача реализует `ITask`. Базовая реализация — `MissionTaskBase`:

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

Дополнительные базовые классы:

- `MissionEventTaskBase` — задача закрывается фактом одного `MissionEvent`;
- `MissionEntityCountTaskBase` — задача закрывается количеством уникальных `EntityId` в событиях;
- `SubmittableTaskBase` — задача принимает строгий JSON-ответ пользователя.

Для задач с явным ответом игрока используется `ISubmittableTask` и `SubmittableTaskBase`:

```text
ISubmittableTask
  GetForm(missionRunId)       → TaskForm
  Submit(missionRunId, json)  → IDecision
```

`MissionTaskController` даёт единый API для таких задач:

- `GET /Api/V1/MissionTask`
- `GET /Api/V1/MissionTask/Progress`
- `GET /Api/V1/MissionTask/{code}/Form`
- `POST /Api/V1/MissionTask/{code}/Submit`
- `POST /Api/V1/MissionTask/Recalculate`
- `POST /Api/V1/MissionTask/{code}/Recalculate`

## Универсальные формы

`TaskForm` — backend-описание формы, которое frontend может отрисовать без отдельного экрана под каждую задачу.

```text
TaskForm
  TaskCode
  Title
  Fields[]

FormField
  type     // JSON discriminator
  key
  prompt
```

Текущие типы полей:

| Type | Класс | Смысл |
| --- | --- | --- |
| `singleChoice` | `SingleChoiceFormField` | выбор одного варианта |
| `decimal` | `DecimalFormField` | ввод дробного значения |

Submit отправляет строгий JSON, который ожидает конкретная task-модель. Например `WellClassification` ждёт:

```json
{
  "answers": {
    "1": "Нефтяная"
  }
}
```

## MissionAttemptTaskProgress

Прогресс задачи в рамках попытки.

Поля: `Id`, `MissionAttemptId`, `MissionTaskId`, `Status` (`EnumMissionTaskProgressStatus`), `Score`, `ValueJson`, `CalculatedAtUtc`.

`EnumMissionTaskProgressStatus`: `NotStarted | InProgress | Passed | Failed | NotApplicable`.

`ValueJson` хранит состояние расчёта (например, `{boreholesViewed: {1: true, 2: false}}`).

## Реализованные задачи в коде

### DEMO-задачи

Учебные action-based задачи:

| Code | База | Сигнал |
| --- | --- | --- |
| `MapViewed` | `MissionEventTaskBase` | `Map.View` |
| `SeismicOrdered` | `MissionEntityCountTaskBase` | `Map.Seismic.Create` |
| `BoreholeDrilled` | `MissionEntityCountTaskBase` | `Boreholes.Create` |
| `ResearchOrdered` | `MissionEntityCountTaskBase` | `Boreholes.Research.Purchase` |
| `ProductionBoreholeBuilt` | `MissionEntityCountTaskBase` | `Boreholes.Create` |
| `FacilityBuilt` | `MissionEventTaskBase` | `Map.OOA.Create` |
| `PipelineBuilt` | `MissionEventTaskBase` | `Map.Network.CreatePipe` |
| `CostsViewed` | `MissionEventTaskBase` | `Economy.Costs` |
| `TurnCompleted` | `MissionEventTaskBase` | `MissionRun.CompleteMove` |
| `MissionProgressChecked` | `MissionEventTaskBase` | `Mission.Progress.View` |

### WellsViewed (WellsViewedTask)

Задача «Просмотр стартовых скважин»:

- `InitTaskProgress`: фиксирует все `PurchasedBorehole` прохождения как стартовые (`{boreholeId: false}`).
- `Evaluate`: ищет `MissionEvent` с `ActionPolicyKey = "Boreholes.Research.View"` и `EntityType = "PurchasedBorehole"`, помечает просмотренные, `Score = MaxScore * completed / total`.
- `BuildDecision` → `WellsViewedDecision(ViewedCount, TotalCount, IsPassed)`.

### SeismicProgram (SeismicProgramTask)

Задача «Программа сейсмики»:

- критерий: минимум 2 профиля `SN` и минимум 2 профиля `WE`;
- источник событий: `MissionEvent[Map.Seismic.Create]`;
- доменная сущность: `PurchasedSeismic`;
- направление профиля берётся из `PurchasedSeismic.Direction`;
- решение: `SeismicProgramDecision(TotalOrdered, SnCount, WeCount, IsPassed)`.

### NewBoreholeResearch (NewBoreholeResearchTask)

Задача «ГИС новых скважин»:

- критерий: пробурить минимум 2 новые скважины и просмотреть по ним ГИС;
- события бурения: `MissionEvent[Boreholes.Create]`;
- события просмотра: `MissionEvent[Boreholes.Research.View]`;
- доменная сущность: `PurchasedBorehole`;
- решение: `NewBoreholeResearchDecision(BoreholesBuilt, BoreholeWithGis, IsPassed)`.

### WellClassification (WellClassificationTask)

Submission-based задача «Классификация скважин»:

- форма строится через `TaskForm` и `SingleChoiceFormField`;
- варианты и эталонные ответы лежат в `MissionTask.EvaluationRuleJson`;
- ответ игрока хранится как `WellClassificationProgressValue`;
- решение: `WellClassificationDecision(Total, Correct, IsPassed)`.

## MissionSubmission

`MissionSubmission` хранит версии пользовательских ответов миссии: `AnswerJson`, `Version`, `CreatedAtUtc`, `SubmittedAtUtc`, `IsSubmitted`.

В текущей реализации `WellClassificationTask.Submit` пишет ответ сразу в `MissionAttemptTaskProgress.ValueJson`. `MissionSubmission` остаётся сущностью для более широкого сценария финальной отправки/версирования ответов миссии.
