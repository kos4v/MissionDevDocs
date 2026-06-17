# Контракты runtime слоя миссий

## Назначение

Этот документ фиксирует временный runtime слой миссий, который нужен до ввода полной БД домена миссий. Он описывает:

- `MissionContext`;
- контракт `MissionEvent`;
- контракт `MissionProgress`;
- формат `EvaluationRuleJson`;
- границу между текущим X и mission runtime.

Документ нужен для platform-first этапа из roadmap: сначала исполняемый mission runtime поверх текущего X, потом перенос в постоянные доменные сущности.

## Общая схема

До ввода полной БД миссий система работает так:

1. Игрок стартует сценарий миссии.
2. Для него создается отдельное игровое состояние X.
3. Runtime слой создает `MissionContext`.
4. `MissionPolicyService` ограничивает действия.
5. `MissionEventService` пишет события.
6. `MissionProgressService` считает прогресс по событиям и состоянию X.
7. Позже этот же runtime переносится в постоянные сущности `Mission`, `MissionAttempt`, `MissionTask`, `MissionTaskResult`.

## MissionContext

### Роль

`MissionContext` - минимальный runtime-контекст активной миссии для текущего игрового состояния X.

Он нужен, чтобы backend и frontend понимали:

- какая миссия сейчас активна;
- какие ограничения применяются;
- какой стартовый сценарий использован;
- можно ли отдавать UI-policy, progress, форму и итоги.

### Минимальный контракт

```json
{
  "missionCode": "GRR_2026",
  "runtimeMode": "TeamInitialConfig",
  "teamId": 12345,
  "templateTeamId": null,
  "teamInitialConfigId": 77,
  "status": "InProgress",
  "resultVisibilityMode": "AfterManualPublish",
  "startedAtUtc": "2026-06-16T10:15:00Z",
  "isActive": true
}
```

### Поля

| Поле | Тип | Назначение |
| --- | --- | --- |
| `MissionCode` | string | стабильный код миссии |
| `RuntimeMode` | enum | `TeamInitialConfig`, `TemplateTeamSnapshot` |
| `TeamId` | int | игровое состояние X; в постоянном домене соответствует будущему `MissionRunId` |
| `TemplateTeamId` | int? | шаблонная команда, если стартовали из snapshot |
| `TeamInitialConfigId` | int? | стартовые условия, если стартовали из `TeamInitialConfig` |
| `Status` | enum | runtime-статус попытки |
| `ResultVisibilityMode` | enum | когда показывать итоги |
| `StartedAtUtc` | datetime | когда стартовали |
| `IsActive` | bool | активен ли mission runtime |

### Где может храниться до полной БД домена

Рассматривались варианты для MVP:

- отдельная runtime-таблица `MissionRuntimeContext`;
- `json`-payload рядом с текущей `Team`;
- отдельное key-value хранилище mission runtime.

### Принятое решение

Для platform-first этапов принимается отдельная runtime-таблица `MissionRuntimeContext`.

Причины выбора:

- backend и frontend получают одно стабильное место чтения mission-контекста;
- не нужно смешивать mission runtime с текущей моделью `Team`;
- проще мигрировать в постоянные сущности `Mission`, `MissionAttempt`, `MissionTask`;
- проще отлаживать активный контекст и его жизненный цикл.

Для MVP важно зафиксировать стабильный контракт чтения:

- `MissionContextService.GetCurrent(teamId)`
- `MissionContextService.RequireCurrent(teamId)`

## MissionEvent

### Роль

`MissionEvent` фиксирует то, что нельзя надежно восстановить из финального состояния X.

Примеры:

- игрок открыл сейсмическое изображение;
- игрок открыл результат стартовой скважины;
- игрок открыл форму интерпретации;
- игрок отправил ответы.

### Минимальный контракт

```json
{
  "attemptRuntimeId": "GRR_2026:12345",
  "teamId": 12345,
  "userId": "u-17",
  "eventType": "SeismicResultViewed",
  "entityType": "Seismic",
  "entityId": "981",
  "payload": {
    "line": "L-17",
    "direction": "SN"
  },
  "occurredAtUtc": "2026-06-16T10:35:22Z"
}
```

### Поля

| Поле | Тип | Назначение |
| --- | --- | --- |
| `AttemptRuntimeId` | string | временный идентификатор runtime-прохождения до ввода полной БД |
| `TeamId` | int | игровое состояние X; соответствует будущему `MissionRunId` |
| `UserId` | string | кто выполнил действие |
| `EventType` | string | тип события |
| `EntityType` | string? | тип сущности X |
| `EntityId` | string? | id сущности X |
| `PayloadJson` | json | дополнительные данные |
| `OccurredAtUtc` | datetime | время |

Замечание по миграции:

- в runtime-first слое поле называется `teamId`, потому что текущий X еще живет на `Team.Id`;
- при переносе на постоянную БД домена это поле должно стать `MissionRunId`;
- при проектировании runtime-схемы нужно считать `teamId` техническим алиасом будущего `MissionRunId`.

### Каталог событий MVP

| EventType | Когда писать | На что влияет |
| --- | --- | --- |
| `BoreholeResultViewed` | игрок открыл результат скважины | progress, evaluator |
| `SeismicResultViewed` | игрок открыл результат сейсмики | progress, evaluator |
| `SeismicPurchased` | заказана сейсмика | progress, evaluator |
| `BoreholePurchased` | создана новая скважина | progress, evaluator |
| `BoreholeConstructionPlanCompleted` | заполнен профиль/конструкция | progress |
| `LogNamePurchased` | заказано исследование | progress, evaluator |
| `CoreSelectionSet` | выбран интервал керна | progress, evaluator |
| `PerforationPurchased` | выполнена перфорация | progress, evaluator |
| `MissionProgressViewed` | открыт экран прогресса | audit only |
| `MissionFinalFormOpened` | открыта форма | audit only |
| `MissionAnswerSubmitted` | отправлены ответы | lifecycle, evaluator |

### Правила дедупликации

Для progress нельзя бездумно считать все события подряд. Нужны правила уникальности:

- просмотр скважины считать по уникальной паре `AttemptRuntimeId + EntityId + EventType`;
- просмотр сейсмики считать по уникальной паре `AttemptRuntimeId + EntityId + EventType`;
- покупку считать по факту доменного действия X, а не по числу повторных запросов фронта.

`MissionEventService` должен поддерживать режимы:

- `RecordAlways` - для audit-ленты;
- `RecordUnique` - для событий, которые влияют на progress.

## MissionProgress

### Роль

`MissionProgressService` отдает игроку текущее состояние задач без публикации финального результата.

На platform-first этапе progress считается on-demand и не обязан сохраняться как постоянная доменная сущность.

### Контракт ответа

```json
{
  "missionCode": "GRR_2026",
  "status": "InProgress",
  "tasks": [
    {
      "code": "SEISMIC_PROGRAM",
      "title": "Провести программу сейсмики",
      "status": "InProgress",
      "metrics": {
        "totalProfiles": 4,
        "snProfiles": 2,
        "weProfiles": 2,
        "maxProfiles": 8
      }
    }
  ],
  "updatedAtUtc": "2026-06-16T10:40:00Z"
}
```

### Источники расчета

`MissionProgressService` может читать:

- `MissionEvent`;
- текущее состояние X: `PurchasedSeismic`, `PurchasedBorehole`, `PurchasedLogName`, бюджеты, статусы;
- runtime-конфиг задач миссии.

Для `SEISMIC_PROGRAM` публичные progress-метрики должны совпадать с доменным определением задачи:

- `totalProfiles`
- `snProfiles`
- `weProfiles`
- `maxProfiles`

Метрики вида `viewedSeismics` и `requiredSeismics` допустимы только для отдельной action-based задачи просмотра, если такая задача существует как самостоятельный `MissionTask`.

### Когда вызывается

Нормальные режимы:

- по `GET /Api/V1/Missions/Current/Progress`;
- после записи значимого события, если нужен near-real-time progress.

Для MVP рекомендуется:

- считать progress on-demand;
- не сохранять постоянный snapshot;
- сохранять только события и mission runtime.

## EvaluationRuleJson

### Роль

`EvaluationRuleJson` - машинно-читаемое правило проверки задачи.

Оно нужно, чтобы:

- не зашивать всю логику в конкретные классы задач;
- связать `MissionTask` с evaluator'ом;
- управлять частью поведения через данные.

### Общий формат

```json
{
  "evaluatorKey": "seismic-watch",
  "params": {
    "requiredCount": 10,
    "eventType": "SeismicResultViewed"
  }
}
```

### Правило для `ActionFact`

Пример: “посмотреть 10 сейсмик”.

```json
{
  "evaluatorKey": "watch-entities",
  "params": {
    "eventType": "SeismicResultViewed",
    "entityType": "Seismic",
    "requiredUniqueCount": 10
  }
}
```

### Правило для `ActionBenchmark`

Пример: “заказать 4-8 профилей, минимум 2 SN и 2 WE”.

```json
{
  "evaluatorKey": "seismic-program",
  "params": {
    "minProfiles": 4,
    "maxProfiles": 8,
    "minByDirection": {
      "SN": 2,
      "WE": 2
    }
  }
}
```

### Правило для `AnswerAuto`

Пример: “ввести OOIP с допустимой ошибкой 30%”.

```json
{
  "evaluatorKey": "numeric-answer",
  "params": {
    "questionCode": "RESERVES_OOIP",
    "expectedValue": 12500000,
    "toleranceMode": "Percent",
    "toleranceValue": 30
  }
}
```

## ResultVisibilityMode

### Значения

| Значение | Смысл |
| --- | --- |
| `Immediate` | результаты доступны сразу после завершения миссии |
| `AfterAutoCheck` | результаты доступны после завершения автопроверки |
| `AfterExpertReview` | результаты доступны сразу после завершения экспертной проверки |
| `AfterManualPublish` | результаты доступны только после явной публикации экспертом или админом |

Для ГРР MVP базовым режимом следует считать `AfterManualPublish`, потому что сценарий уже предполагает отдельный шаг публикации итогов после комиссии.

## Граница между runtime и постоянным доменом

До полной БД домена:

- `MissionContext` и `MissionEvent` уже нужны;
- `MissionProgress` считается поверх runtime и X;
- задачи могут жить в конфиге.

После ввода полной БД:

- `MissionContext` маппится в `MissionAttempt`;
- runtime-конфиг задач маппится в `MissionTask`;
- progress и evaluator начинают писать `MissionTaskResult` и `MissionEvaluationResult`;
- события остаются тем же техническим контрактом, только получают постоянный `AttemptId`.

## Решения, которые нельзя оставлять неявными

До начала реализации должны быть явно согласованы:

1. Как мигрировать `MissionRuntimeContext` в постоянные `Mission` / `MissionAttempt` без потери активного runtime.
2. Какая стратегия дедупликации используется для просмотренных сущностей.
3. Какие `eventType` считаются audit-only, а какие входят в progress.
4. Как выбирается `evaluatorKey` для `MissionTask`.
5. Когда progress считается on-demand, а когда пишется в постоянный результат.
