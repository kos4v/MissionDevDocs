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
| `StartBoreholeViewed` | `RecordUniqueAsync` | пользователь открыл стартовую скважину |
| `SeismicPurchased` | `RecordAsync` | пользователь заказал сейсмический профиль |
| `ExplorationBoreholePurchased` | `RecordAsync` | пользователь создал одиночную разведочную скважину |
| `ResearchPurchased` | `RecordAsync` | пользователь заказал исследование |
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
