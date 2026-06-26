# Механизм записи MissionEvent

## Принцип

```text
MissionEvent == выполненный ActionPolicy
```

Identity события — стабильный `ActionPolicyKey` из `ActionPolicyCatalog`. Отдельного `EventType`-каталога нет.

## MissionEventService

- `RecordAsync` — пишет каждое событие.
- `RecordUniqueAsync` — пишет только если нет записи с тем же `MissionAttemptId + ActionPolicyKey + EntityType + EntityId`.

## MissionEventActionFilter

ASP.NET фильтр, срабатывающий после успешного API action с `[ActionPolicy]`:

1. Читает `ActionPolicyAttribute` с endpoint.
2. Проверяет наличие активного `MissionAttempt` для `MissionRunId`.
3. Читает `EntityActionContext` из `HttpContext.Items`.
4. Записывает `MissionEvent` через `MissionEventService`.

Ошибка записи логируется и **не ломает** игровое действие.

## EntityActionContext

Контроллер пишет явный контекст сущности через `Ok<TEntity>(value, entityId)`:

```csharp
return Ok<PurchasedBorehole>(result, boreholeId);
// → EntityType="PurchasedBorehole", EntityId=boreholeId
```

Если action в `ActionPolicyCatalog` помечен как `RequiresEntityContext`, endpoint обязан вернуть результат через `Ok<TEntity>(value, entityId)`. Иначе фильтр выбросит ошибку после выполнения action.

## Текущие progress-события

| ActionPolicyKey | EntityType | Задача |
| --- | --- | --- |
| `Map.View` | — | MapViewed |
| `Economy.Costs` | — | CostsViewed |
| `MissionRun.CompleteMove` | — | TurnCompleted |
| `Mission.Progress.View` | — | MissionProgressChecked |
| `Boreholes.Research.View` | `PurchasedBorehole` | WellsViewed |
| `Map.Seismic.Create` | `PurchasedSeismic` | SeismicProgram |
| `Boreholes.Create` | `PurchasedBorehole` | NewBoreholeResearch |
| `Boreholes.Research.Purchase` | purchase entity id | ResearchOrdered |
| `Map.OOA.Create` | — | FacilityBuilt |
| `Map.Network.CreatePipe` | — | PipelineBuilt |

## Текущие разрывы подключения

- `Boreholes.Research.View` пока зарегистрирован как `Open`, поэтому просмотр скважины может записываться без `EntityId`. Для задач `WellsViewed` и `NewBoreholeResearch` нужен `EntityType = PurchasedBorehole` и `EntityId = boreholeId`.
- `Map.Seismic.Create` уже требует entity context, но endpoint покупки сейсмики пока возвращает простой `Ok(purchaseSeismicId)`. Нужно вернуть `Ok<PurchasedSeismic>(purchaseSeismicId, purchaseSeismicId)` или другой явный entity context.
- После записи события фильтр пока только пишет `MissionEvent`; автоматический вызов `ITask.Decide(missionRunId)` ещё нужно подключить.
