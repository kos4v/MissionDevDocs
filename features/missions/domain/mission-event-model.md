# Механизм записи MissionEvent

## Назначение

`MissionEvent` фиксирует факты, которые важны для миссии и не всегда восстанавливаются из текущего состояния X.

Примеры:

- пользователь просмотрел стартовую скважину;
- пользователь открыл финальную форму;
- пользователь отправил ответы;
- администратор назначил, проверил или опубликовал attempt.

## MissionEventService

Запись событий должна идти через отдельный сервис.

```csharp
public interface IMissionEventService
{
    Task RecordAsync(MissionEventCreateArgs args, CancellationToken cancellationToken = default);
    Task RecordUniqueAsync(MissionEventCreateArgs args, CancellationToken cancellationToken = default);
}
```

`RecordAsync` пишет каждое событие.

`RecordUniqueAsync` пишет событие только один раз по ключу уникальности. Он нужен для progress-событий, где повторные открытия не должны увеличивать прогресс.

## Связь с ActionPolicy

Для событий игровых действий используем уже существующую разметку `[ActionPolicy(...)]`.

Идея:

1. API action помечен `ActionPolicyAttribute`.
2. ActionPolicy filter проверяет доступ.
3. После успешного выполнения action отдельный mission event filter читает action policy types с endpoint.
4. Если action type есть в `MissionActionEventMap`, filter пишет `MissionEvent`.
5. Если активного `MissionAttempt` нет, событие не пишется.

Так `[ActionPolicy]` становится единой разметкой backend-действий, а mission events не требуют отдельного атрибута на те же ручки.

## MissionActionEventMap

`MissionActionEventMap` связывает action policy type с event type и режимом записи.

```csharp
public static class MissionActionEventMap
{
    public static readonly IReadOnlyDictionary<Type, MissionActionEventBinding> Map =
        new Dictionary<Type, MissionActionEventBinding>
        {
            [typeof(ActionPolicies.Map.Seismic.Purchase)] = new(
                EventType: MissionEventTypes.SeismicPurchased,
                RecordMode: MissionEventRecordMode.Record),

            [typeof(ActionPolicies.Results.StartBorehole.View)] = new(
                EventType: MissionEventTypes.StartBoreholeViewed,
                RecordMode: MissionEventRecordMode.RecordUnique)
        };
}
```

```csharp
public sealed record MissionActionEventBinding(
    string EventType,
    MissionEventRecordMode RecordMode);
```

MVP-правило: action-based события пишутся только после успешного выполнения API action. Запрещенное действие не пишет event, потому что пользователь его фактически не совершил.

Lifecycle events (`MissionAttemptCreated`, `MissionSubmitted`, `MissionReviewed`, `MissionResultsPublished`) можно писать напрямую из mission-сервисов, потому что они являются частью смены статуса attempt.

## MissionEventCreateArgs

```csharp
public sealed class MissionEventCreateArgs
{
    public int MissionAttemptId { get; init; }
    public int MissionRunId { get; init; }
    public string? UserId { get; init; }
    public required string EventType { get; init; }
    public string? EntityType { get; init; }
    public string? EntityId { get; init; }
    public string PayloadJson { get; init; } = "{}";
}
```

## Уникальность

Для `RecordUniqueAsync` минимальный ключ:

```text
MissionAttemptId + EventType + EntityType + EntityId
```

Примеры:

| EventType | Уникальность |
| --- | --- |
| `StartBoreholeViewed` | одна запись на стартовую скважину в рамках attempt |
| `MissionFinalFormOpened` | одна запись на attempt |
| `MissionAttemptSelected` | можно писать через `RecordAsync`, потому что это audit, а не progress |

## Каталог событий MVP

| EventType | Режим | Когда писать |
| --- | --- | --- |
| `MissionAttemptCreated` | `RecordAsync` | admin назначил миссию |
| `MissionAttemptSelected` | `RecordAsync` | пользователь выбрал attempt как активный |
| `StartBoreholeViewed` | `RecordUniqueAsync` | action-based: пользователь открыл стартовую скважину |
| `SeismicPurchased` | `RecordAsync` | action-based: пользователь заказал сейсмический профиль |
| `ExplorationBoreholePurchased` | `RecordAsync` | action-based: пользователь создал одиночную разведочную скважину |
| `ResearchPurchased` | `RecordAsync` | action-based: пользователь заказал исследование |
| `MissionFinalFormOpened` | `RecordUniqueAsync` | пользователь открыл финальную форму |
| `MissionSubmitted` | `RecordAsync` | пользователь отправил ответы |
| `MissionReviewed` | `RecordAsync` | проверка завершена |
| `MissionResultsPublished` | `RecordAsync` | результаты опубликованы |
| `MissionCancelled` | `RecordAsync` | attempt отменен |
| `MissionBlocked` | `RecordAsync` | attempt заблокирован |

## Payload

Payload остается JSON, потому что детали событий разные.

Правило MVP: payload должен быть маленьким и audit-friendly. Большие ответы игрока не кладем в event, они живут в `MissionSubmission`.

Примеры payload:

```json
{ "from": "Submitted", "to": "Reviewed" }
```

```json
{ "boreholeId": 42, "boreholeName": "R-10" }
```

## Ошибки записи

Событие не должно ломать обычное игровое действие, если оно не является частью state transition.

Правило:

- для audit/progress событий из X можно логировать ошибку и не падать;
- для lifecycle transitions событие пишется в одной транзакции со сменой статуса attempt.
