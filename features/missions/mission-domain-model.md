# Доменная модель миссий OilCaseX

## Назначение

Миссия - это обучающий и проверочный слой поверх текущего OilCaseX. Она не заменяет покупки, бурение, сейсмику, исследования и расчеты, но требует переосмыслить текущую сущность `Team`: сейчас `Team` фактически хранит игровое состояние одного прохождения, а не бизнес-команду пользователей. Миссия задает:

- какие начальные условия получает игрок;
- какие действия и вкладки доступны;
- какие задачи должен выполнить игрок;
- какие ответы игрок должен дать в финальной форме;
- как система и эксперт проверяют результат;
- когда игрок видит итоги.

Текущий X остается операционным ядром: игровое состояние текущей `Team`, `TeamInitialConfig`, `PurchasedBorehole`, `PurchasedSeismic`, `PurchasedLogName`, `PurchasedObjectOfArrangement`, `PurchasedPipe`, `PurchasedNode`, экономика и расчетные сессии. Целевая модель должна развести настоящую команду пользователей и отдельные прохождения миссий.

## Границы ответственности

| Область | Ответственность | Где уже есть в X |
| --- | --- | --- |
| Игровое состояние прохождения | Ресурсы, дата, купленные объекты, скважины, исследования, сейсмика | текущая `OilCaseX.Domain.Models.Player.Team`, целевое имя требует решения |
| Команда пользователей | Группа пользователей, которая совместно проходит разные миссии | новая сущность `Team` или `PlayerTeam` |
| Начальные условия | Стартовые ресурсы, карта, стартовые объекты и скважины | `TeamInitialConfig` |
| Клонирование состояния | Создание команды из подготовленного шаблона | `TeamSnapshotService` |
| Миссия | Описание сценария, ограничения, задачи, вопросы, эталон, правила показа результатов | новая модель |
| Попытка | Конкретное прохождение миссии конкретной командой | новая модель |
| Проверка | Автоматическая оценка, экспертная проверка, комментарии, решение комиссии | новая модель |
| Журнал действий | Факт просмотра и факт выполнения действий, которые нельзя восстановить из финального состояния | новая модель |

## Ключевая идея

Одна попытка миссии должна быть связана с одним игровым состоянием X.

Для текущей архитектуры это значит: попытка миссии получает отдельную текущую `Team`, созданную из `TeamInitialConfig` или из snapshot шаблонной команды. Но в целевой модели это игровое состояние не должно называться бизнес-командой. Оно должно стать сущностью прохождения миссии.

Целевое направление:

- текущую `Team` переименовать по смыслу в сущность прохождения миссии. Рабочие варианты имени: `MissionRun`, `MissionWorkspace`, `MissionGameState`. Если продуктово требуется имя `Mission`, тогда текущую сущность-шаблон миссии лучше назвать `MissionTemplate`;
- добавить новую настоящую `Team` как команду пользователей;
- новая `Team` содержит нескольких `User`;
- новая `Team` имеет несколько прохождений миссий;
- пользователь входит в одну или несколько команд и может переключаться между миссиями этой команды.

Так пользователи будут объединены в одну команду и смогут совместно проходить разные миссии без создания отдельных аккаунтов под каждую миссию.

## Целевая переупаковка текущей Team

Сейчас `Team` одновременно означает:

- группу пользователей;
- игровое состояние;
- ресурсы;
- дату;
- стартовую конфигурацию;
- купленные объекты и скважины;
- связь с расчетной сессией HDM.

Для миссий эти ответственности нужно разделить.

### Новая Team

Настоящая команда пользователей.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `Name` | string | название команды пользователей |
| `CreatedAtUtc` | datetime | когда создана |
| `IsArchived` | bool | скрыта ли команда |

Связь пользователей с командой лучше делать через membership-таблицу, а не через прямой `User.TeamId`.

### TeamMember

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `TeamId` | int | FK на новую `Team` |
| `UserId` | string | FK на `User` |
| `Role` | enum | роль внутри команды: `Owner`, `Member`, `Observer` |
| `JoinedAtUtc` | datetime | когда добавлен |

### MissionRun / MissionWorkspace

Целевое имя для текущей `Team`, потому что она хранит состояние конкретного прохождения.

| Поле | Сейчас в `Team` | Целевое поле |
| --- | --- | --- |
| `Id` | `Team.Id` | `MissionRun.Id` |
| `Name` | `Team.Name` | `MissionRun.Name` |
| `TeamInitialConfigId` | есть | остается |
| `LithologicalModelId` | есть | остается |
| `ResourcesId` | есть | остается |
| `StartDate` | есть | остается |
| `GameStepLeft` | есть | остается |
| `HDMUserId` | есть | остается |
| связь с пользователями | сейчас через `User.TeamId` | уходит в новую `Team` |
| новая связь | нет | `OwningTeamId` или `PlayerTeamId` |

Целевая связь:

```text
Team (команда пользователей)
  -> TeamMember[] -> User[]
  -> MissionRun[] / MissionWorkspace[]
       -> MissionAttempt
       -> PurchasedBorehole / PurchasedSeismic / Purchased*
```

На уровне базы это можно внедрять поэтапно: сначала добавить новую команду пользователей и связать с текущей `Team`, потом переименовать классы и таблицы, когда код будет готов.

## Сущности

### Mission

Шаблон миссии, который создает админ.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `Code` | string | стабильный код, например `GRR_2026` |
| `Title` | string | название для интерфейса |
| `Description` | text | описание, легенда, цель |
| `MissionKind` | enum | тип миссии: `Exploration`, `Development`, `Economics`, `Sandbox` |
| `TeamInitialConfigId` | int? | стартовые условия через существующий `TeamInitialConfig` |
| `TemplateTeamId` | int? | шаблонная команда, если стартуем из snapshot |
| `LithologicalModelId` | int | модель месторождения |
| `RestrictionSetId` | int | набор функциональных ограничений |
| `ReferenceModelId` | int? | эталонная модель проверки |
| `DefaultAttemptLimit` | int | количество попыток по умолчанию |
| `ResultVisibilityMode` | enum | когда показывать итоги |
| `IsPublished` | bool | можно ли добавлять игрокам |

### MissionAssignment

Связь миссии с игроком или командой. Нужна, чтобы админ мог добавить, заблокировать или переоткрыть миссию без создания новой попытки каждый раз.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `MissionId` | int | FK на `Mission` |
| `UserId` | string? | если миссия назначена пользователю |
| `TeamId` | int? | новая команда пользователей, которой назначена миссия |
| `Status` | enum | `Assigned`, `AssignmentBlocked`, `Completed` |
| `AttemptLimit` | int | лимит попыток для этого назначения |
| `ResultVisibilityModeOverride` | enum? | переопределение показа итогов |
| `CreatedAtUtc` | datetime | когда добавили |

Правило приоритета:

- если задан `TeamId`, назначение считается командным;
- `UserId` в этом случае игнорируется как субъект прохождения и может использоваться только как технический инициатор назначения;
- для MVP приоритетным считается назначение на `TeamId`.

### MissionAttempt

Конкретное прохождение.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `MissionId` | int | FK; намеренная денормализация для быстрых выборок. Должен совпадать с `MissionAssignment.MissionId` |
| `AssignmentId` | int | FK |
| `MissionRunId` | int | игровое состояние X, созданное для этой попытки. На переходном этапе это текущий `Team.Id` |
| `AttemptNumber` | int | номер попытки |
| `Status` | enum | жизненный цикл попытки |
| `StartedAtUtc` | datetime? | старт |
| `SubmittedAtUtc` | datetime? | игрок отправил финальную форму |
| `ReviewedAtUtc` | datetime? | эксперт завершил проверку |
| `ResultsPublishedAtUtc` | datetime? | итоги доступны игроку |
| `CreatedFrom` | enum | `TeamInitialConfig`, `TemplateTeamSnapshot`, `ExistingTeam` |

Статусы попытки:

- `PendingStart` - миссия доступна, попытка еще не начата;
- `InProgress` - игрок начал прохождение;
- `OnReview` - игрок завершил миссию и отправил ответы;
- `Reviewed` - эксперт завершил проверку;
- `ResultsPublished` - игроку доступны итоги;
- `AttemptBlocked` - админ заблокировал прохождение;
- `Cancelled` - попытка отменена.

### MissionResultVisibilityMode

Рекомендуемые значения enum `MissionResultVisibilityMode`:

| Значение | Смысл |
| --- | --- |
| `Immediate` | показать результат сразу после завершения |
| `AfterAutoCheck` | показать после автопроверки |
| `AfterExpertReview` | показать после завершения экспертной проверки |
| `AfterManualPublish` | показать только после отдельной публикации результатов |

Для ГРР MVP целевым значением должен быть `AfterManualPublish`, потому что сценарий предполагает отдельное действие публикации после комиссии.

### FunctionalRestrictionSet

Набор правил, которые ограничивают текущий X под сценарий миссии.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `Code` | string | например `GRR_RESTRICTIONS_V1` |
| `Title` | string | название набора |
| `RulesJson` | json | машинно-читаемые policy-ограничения и evaluation hints |
| `Description` | text | пояснение для админа |

Правила должны покрывать две плоскости:

- видимость UI: вкладки, подстраницы, кнопки, инструменты;
- серверные запреты: покупка объектов, труб, узлов, статусы скважин, лимиты сейсмики, лимиты бурения.

Чтобы не смешивать runtime-запреты и критерии оценки, `RulesJson` лучше делить на:

- `policy` - правила, которые реально разрешают или запрещают действия;
- `evaluationHints` - подсказки для progress и evaluator, которые сами по себе не должны блокировать действие.

Пример правил для ГРР:

```json
{
  "policy": {
    "tabs": {
      "main": "allow",
      "map": "allow",
      "drilling": "allow",
      "results": "allow",
      "economics.costs": "allow",
      "economics.indicators": "deny",
      "economics.production": "deny",
      "monitoring": "allow",
      "finishTurn": "allow",
      "statistics": "deny"
    },
    "actions": {
      "Purchased.Seismic.Create": {
        "mode": "allow",
        "maxTotal": 8
      },
      "Purchased.Borehole.Create": {
        "mode": "allow",
        "wellpadSize": 1
      },
      "Purchased.ObjectOfArrangement.Create": {
        "mode": "deny",
        "except": []
      },
      "Purchased.Network.Node.Create": {
        "mode": "deny"
      },
      "Purchased.Network.Pipe.Create": {
        "mode": "deny"
      },
      "Purchased.Borehole.ChangeStatus": {
        "mode": "allowOnly",
        "statuses": ["Project", "Build", "Research", "Freeze"]
      },
      "Purchased.Borehole.ChangeBhp": {
        "mode": "deny"
      },
      "Purchased.Borehole.ChangeInjectivity": {
        "mode": "deny"
      }
    }
  },
  "evaluationHints": {
    "seismicProgram": {
      "minTotal": 4,
      "minByDirection": {
        "SN": 2,
        "WE": 2
      }
    },
    "explorationDrilling": {
      "minTotal": 2
    }
  }
}
```

### MissionTask

Задача миссии. Может проверяться автоматически, экспертом или смешанно.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `MissionId` | int | FK |
| `Code` | string | `START_WELL_ANALYSIS`, `SEISMIC_PROGRAM` |
| `Title` | string | текст задачи |
| `Description` | text | подробности |
| `TaskType` | enum | тип проверки |
| `EvaluationRuleJson` | json | правило автоматической проверки |
| `MaxScore` | decimal | максимальный балл |
| `SortOrder` | int | порядок в интерфейсе |

Типы задач:

- `ActionFact` - достаточно факта действия в X;
- `ActionBenchmark` - действие сравнивается с правилом и ожидаемыми значениями;
- `AnswerAuto` - ответ сравнивается с правильным ответом;
- `AnswerExpert` - ответ проверяет эксперт;
- `Composite` - задача состоит из действий и ответов.

### MissionQuestion

Вопрос финальной формы или формы промежуточной интерпретации.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `TaskId` | int | FK |
| `Code` | string | стабильный код вопроса |
| `Prompt` | text | текст вопроса |
| `AnswerType` | enum | тип ответа |
| `IsRequired` | bool | обязателен ли ответ для отправки формы |
| `Unit` | string? | единица измерения для числового ответа |
| `OptionsJson` | json | варианты ответа, если нужны |
| `CorrectAnswerJson` | json? | правильный ответ для авто-проверки |
| `ToleranceJson` | json? | допустимая ошибка |
| `RequiresExpertReview` | bool | нужен ли эксперт |

Типы ответа:

- `SingleChoice`;
- `MultiChoice`;
- `Numeric`;
- `Interval`;
- `Table`;
- `Text`;
- `MapContourChoice`;
- `MapPolygon`;
- `Json`.

Для первой версии инструмента контура залежи лучше начать с `MapContourChoice`: игрок выбирает один из подготовленных вариантов. `MapPolygon` можно добавить позже, когда появится стабильный инструмент рисования и сравнения полигонов.

### MissionAnswer

Ответ игрока.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `AttemptId` | int | FK |
| `QuestionId` | int | FK |
| `AnswerJson` | json | ответ игрока |
| `SubmittedAtUtc` | datetime | время отправки |
| `AutoScore` | decimal? | автоматический балл |
| `AutoComment` | text? | автоматическое пояснение |
| `ExpertScore` | decimal? | балл эксперта |
| `ExpertComment` | text? | комментарий эксперта |

### MissionAnswerDraft

Черновик ответов игрока до финальной отправки формы.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `AttemptId` | int | FK |
| `PayloadJson` | json | все текущие ответы формы в черновом виде |
| `SavedAtUtc` | datetime | когда черновик сохранен |

Для MVP допустимо временно хранить draft внутри `MissionContext`, но целевая постоянная модель должна иметь отдельную сущность или отдельное хранилище для draft-ответов, чтобы они не смешивались с финальным `MissionAnswer`.

### MissionReferenceModel

Эталонная модель проверки. Для ГРР она хранит истинный контур, контакты, запасы, классификацию скважин и ожидаемые геологические параметры.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `Code` | string | код эталона |
| `LithologicalModelId` | int | модель, к которой относится эталон |
| `ReferenceJson` | json | контур, контакты, запасы, классы скважин |
| `FilesJson` | json? | ссылки на картинки, GeoJSON, CSV, если нужны |

Пример фрагмента:

```json
{
  "wellClassifications": {
    "E01": {
      "class": "productive",
      "topMd": 2355,
      "bottomMd": 2378
    },
    "E02": {
      "class": "uncertain",
      "topMd": 2330,
      "bottomMd": 2400
    }
  },
  "contacts": {
    "owcTvdss": 2410,
    "gocTvdss": 2280
  },
  "reserves": {
    "ooip": 12500000,
    "ogip": 450000000
  },
  "contours": [
    {
      "code": "A",
      "isReference": false
    },
    {
      "code": "B",
      "isReference": true
    }
  ]
}
```

### MissionEvent

Журнал действий игрока внутри попытки. Он нужен для критериев, которые нельзя восстановить из таблиц покупок. Например: игрок открыл результаты всех стартовых скважин или только купил исследования.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | long | PK |
| `AttemptId` | int | FK |
| `MissionRunId` | int | игровое состояние X; на переходном этапе это текущий `Team.Id` |
| `UserId` | string | пользователь |
| `EventType` | enum/string | тип события |
| `EntityType` | string? | `Borehole`, `Seismic`, `LogName` |
| `EntityId` | string? | id сущности X |
| `PayloadJson` | json | параметры действия |
| `CreatedAtUtc` | datetime | время |

Примеры событий:

- `BoreholeResultViewed`;
- `SeismicPurchased`;
- `BoreholePurchased`;
- `BoreholeConstructionPlanCompleted`;
- `LogNamePurchased`;
- `CoreSelectionSet`;
- `PerforationPurchased`;
- `MissionFinalFormOpened`;
- `MissionAnswerSubmitted`.

### MissionEvaluationResult

Зафиксированный результат автоматической проверки попытки.

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `AttemptId` | int | FK |
| `CalculatedAtUtc` | datetime | когда считали |
| `TotalAutoScore` | decimal | автоматический балл |
| `CommissionDecision` | enum? | предварительное решение |
| `SummaryJson` | json | агрегированные метрики |

Для детализации нужна дочерняя сущность `MissionTaskResult`.

### MissionTaskResult

| Поле | Тип | Назначение |
| --- | --- | --- |
| `Id` | int | PK |
| `EvaluationResultId` | int | FK |
| `TaskId` | int | FK |
| `Status` | enum | `NotStarted`, `InProgress`, `Completed`, `Failed`, `NeedsReview` |
| `Score` | decimal | балл |
| `MetricsJson` | json | фактические метрики |
| `Comment` | text | пояснение |

## Преобразование policy в UiPolicy

`MissionUiPolicyService` должен строить UI-ответ из `FunctionalRestrictionSet.policy` по правилам:

- `allow` -> `true`
- `deny` -> `false`
- отсутствующий ключ -> `false` по умолчанию, чтобы не открыть функциональность случайно
- агрегирующие родительские узлы, например `economics`, вычисляются из дочерних:
  если хотя бы один дочерний ключ `economics.*` равен `true`, родительский `economics = true`

## Связи

```mermaid
erDiagram
    Mission ||--o{ MissionAssignment : assigned
    Mission ||--o{ MissionTask : contains
    Mission ||--o| MissionReferenceModel : checks_against
    Mission ||--|| FunctionalRestrictionSet : uses
    Team ||--o{ MissionAssignment : receives
    Team ||--o{ MissionRun : owns
    MissionAssignment ||--o{ MissionAttempt : creates
    MissionAttempt ||--|| MissionRun : runs_in
    MissionAttempt ||--o{ MissionEvent : records
    MissionAttempt ||--o{ MissionAnswer : submits
    MissionAttempt ||--o| MissionAnswerDraft : drafts
    MissionAttempt ||--o{ MissionEvaluationResult : evaluated_by
    MissionTask ||--o{ MissionQuestion : asks
    MissionTask ||--o{ MissionTaskResult : produces
    MissionQuestion ||--o{ MissionAnswer : answered_by
    MissionEvaluationResult ||--o{ MissionTaskResult : details
```

## Связь с текущей моделью X

| Новая сущность | Связь с X | Комментарий |
| --- | --- | --- |
| `Mission.TeamInitialConfigId` | `TeamInitialConfig.Id` | стартовые ресурсы, скважины, объекты |
| `Mission.TemplateTeamId` | текущий `Team.Id`, целевой `MissionRun.Id` | старт из подготовленного шаблонного аккаунта |
| `MissionAttempt.MissionRunId` | текущий `Team.Id`, целевой `MissionRun.Id` | вся игровая попытка живет в игровом состоянии X |
| `MissionEvent.MissionRunId` | текущий `Team.Id`, целевой `MissionRun.Id` | события пишутся рядом с игровыми действиями |
| `MissionEvaluationResult` | `Purchased*`, `MissionAnswer`, `MissionEvent` | проверка читает текущее состояние X |
| `FunctionalRestrictionSet` | сервисы `Purchased*`, `Drilling`, `BoreholeResearch` | серверная валидация действий |

## Пример задач для миссии ГРР

### Стабильные коды задач ГРР MVP

| Код | Назначение |
| --- | --- |
| `START_WELL_ANALYSIS` | анализ стартовых скважин |
| `SEISMIC_PROGRAM` | программа сейсмики |
| `EXPLORATION_DRILLING` | новые разведочные скважины |
| `RESEARCH_PROGRAM` | обязательный комплекс исследований |
| `PRELIMINARY_RESERVES` | итоговая интерпретация и запасы |

Во всех runtime, API и evaluator-примерах для ГРР нужно использовать именно эти стабильные коды. Низкоуровневые шаги вроде "посмотреть 10 сейсмик" считаются метрикой или внутренним условием задачи, а не отдельным публичным кодом задачи миссии.

| Код | Тип | Что проверяется |
| --- | --- | --- |
| `START_WELL_ANALYSIS` | `Composite` | просмотр 10 стартовых скважин, классификация, интервалы |
| `SEISMIC_PROGRAM` | `ActionBenchmark` | 4-8 профилей, минимум 2 SN и 2 WE, покрытие перспективной зоны |
| `EXPLORATION_DRILLING` | `ActionBenchmark` | минимум 2 новые одиночные разведочные скважины, попадание в продуктивную или краевую зону |
| `RESEARCH_PROGRAM` | `ActionFact` | полный ГИС, керн, ГДИ/испытание для новых скважин |
| `PRELIMINARY_RESERVES` | `AnswerAuto` + `AnswerExpert` | контур, контакты, параметры, OOIP/OGIP |

### Временное решение по "испытанию интервала"

Это главный технический риск для ГРР MVP. До появления отдельного инструмента испытания интервала принимается временное решение:

- в `RESEARCH_PROGRAM` требование считается выполненным, если по скважине есть `ГДИ` или технический сценарий через `PurchasedPerforation` / `PurchasedIntervention`, явно помеченный как прокси испытания;
- evaluator должен проверять оба пути;
- отдельный полноценный инструмент испытания интервала остается целевой доработкой, но не должен блокировать MVP.

## Решение комиссии

Решение комиссии лучше хранить как результат экспертной проверки, а не только как автоматический расчет.

| Решение | Условие |
| --- | --- |
| `Accepted` | залежь обоснована, критические задачи выполнены |
| `AcceptedWithNotes` | есть ошибки по контактам или параметрам, но вывод в целом корректный |
| `RevisionRequired` | не хватает данных или интерпретация неполная |
| `Rejected` | залежь не обоснована или запасы существенно завышены |

Автоматический расчет может предложить решение, эксперт может подтвердить или изменить его с комментарием.
