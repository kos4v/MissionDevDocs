# Механизм записи MissionEvent

## Назначение

`MissionEvent` фиксирует выполненные actions активной миссии.

Архитектурное решение: не вводим отдельный доменный `EventType`. Для миссий считаем:

```text
MissionEvent == выполненный ActionPolicy
```

То есть identity события хранится как стабильный `ActionPolicyKey`.

Примеры:

- пользователь просмотрел стартовую скважину: `Results.StartBorehole.View`;
- пользователь купил сейсмику: `Map.Seismic.Create`;
- пользователь создал одиночную скважину: `Boreholes.Create`;
- пользователь отправил ответы: `MissionAttempt.Submit`;
- администратор проверил attempt: `MissionAttempt.Review`.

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

`RecordUniqueAsync` пишет action только один раз по ключу уникальности. Он нужен для progress-actions, где повторные открытия не должны увеличивать прогресс.

## Связь с ActionPolicy

Для игровых действий используем уже существующую разметку `[ActionPolicy(...)]`.

Идея:

1. API action помечен `ActionPolicyAttribute`.
2. ActionPolicy filter проверяет доступ.
3. После успешного выполнения action отдельный mission event filter читает action policy types с endpoint.
4. Filter получает `ActionPolicyKey` из `ActionPolicyCatalog`.
5. Если активного `MissionAttempt` нет, событие не пишется.
6. Если active attempt есть, filter пишет `MissionEvent` с этим `ActionPolicyKey`.

Так `[ActionPolicy]` становится единой разметкой backend-действий, а mission events не требуют отдельного атрибута и отдельного каталога `EventType`.

## Record options

Отдельный map вида `ActionPolicy -> EventType` не нужен, потому что между action и event ставим равенство.

Но для записи могут понадобиться настройки:

- режим записи: `Record` или `RecordUnique`;
- `EntityType` и `EntityId`;
- маленький JSON payload.

Эти настройки не создают новый тип события, а только описывают, как записывать конкретный action.

```csharp
public static class MissionActionRecordOptions
{
    public static readonly IReadOnlyDictionary<Type, MissionActionRecordOption> Options =
        new Dictionary<Type, MissionActionRecordOption>
        {
            [typeof(ActionPolicies.Results.StartBorehole.View)] = new(
                RecordMode: MissionEventRecordMode.RecordUnique,
                EntityType: "StartBorehole"),

            [typeof(ActionPolicies.Map.Seismic.Create)] = new(
                RecordMode: MissionEventRecordMode.Record)
        };
}
```

MVP-правило: action-based события пишутся только после успешного выполнения API action. Запрещенное действие не пишет event, потому что пользователь его фактически не совершил.

Lifecycle actions (`MissionAttempt.Submit`, `MissionAttempt.Review`, `MissionAttempt.PublishResults`) можно писать напрямую из mission-сервисов, потому что они являются частью смены статуса attempt.

## MissionEventCreateArgs

```csharp
public sealed class MissionEventCreateArgs
{
    public int MissionAttemptId { get; init; }
    public int MissionRunId { get; init; }
    public string? UserId { get; init; }
    public required string ActionPolicyKey { get; init; }
    public string? EntityType { get; init; }
    public string? EntityId { get; init; }
    public string PayloadJson { get; init; } = "{}";
}
```

## Уникальность

Для `RecordUniqueAsync` минимальный ключ:

```text
MissionAttemptId + ActionPolicyKey + EntityType + EntityId
```

Примеры:

| ActionPolicyKey | Уникальность |
| --- | --- |
| `Results.StartBorehole.View` | одна запись на стартовую скважину в рамках attempt |
| `MissionAttempt.FinalForm.Open` | одна запись на attempt |
| `MissionAttempt.Selected` | можно писать через `RecordAsync`, потому что это audit, а не progress |

## Каталог actions MVP

| ActionPolicyKey | Режим | Когда писать |
| --- | --- | --- |
| `MissionAttempt.Created` | `RecordAsync` | admin назначил миссию |
| `MissionAttempt.Selected` | `RecordAsync` | пользователь выбрал attempt как активный |
| `Results.StartBorehole.View` | `RecordUniqueAsync` | пользователь открыл стартовую скважину |
| `Map.Seismic.Create` | `RecordAsync` | пользователь заказал сейсмический профиль |
| `Boreholes.Create` | `RecordAsync` | пользователь создал одиночную разведочную скважину |
| `Boreholes.Research.Purchase` | `RecordAsync` | пользователь заказал исследование |
| `MissionAttempt.FinalForm.Open` | `RecordUniqueAsync` | пользователь открыл финальную форму |
| `MissionAttempt.Submit` | `RecordAsync` | пользователь отправил ответы |
| `MissionAttempt.Review` | `RecordAsync` | проверка завершена |
| `MissionAttempt.PublishResults` | `RecordAsync` | результаты опубликованы |
| `MissionAttempt.Cancel` | `RecordAsync` | attempt отменен |
| `MissionAttempt.Block` | `RecordAsync` | attempt заблокирован |

Если lifecycle keys еще нет в `ActionPolicies`, их нужно добавить в каталог. Они могут быть не permission boundary, но остаются стабильными identifiers для mission history.

## Payload

Payload остается JSON, потому что детали actions разные.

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

- для audit/progress actions из X можно логировать ошибку и не падать;
- для lifecycle transitions событие пишется в одной транзакции со сменой статуса attempt.
