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
3. Читает `EntityActionContext` из `HttpContext.Items` (приоритет) или `MissionActionRecordOptions` (fallback).
4. Записывает `MissionEvent` через `MissionEventService`.

Ошибка записи логируется и **не ломает** игровое действие.

## EntityActionContext

Контроллер пишет явный контекст сущности через `Ok<TEntity>(value, entityId)`:

```csharp
return Ok<PurchasedBorehole>(result, boreholeId);
// → EntityType="PurchasedBorehole", EntityId=boreholeId
```

## MissionActionRecordOptions

Fallback-карта `ActionPolicy → (EntityType, EntityIdSelector)`. Селектор достаёт id из route / query / body / result.

Если у action нет доменной сущности — событие не пишется или пишется без `EntityId`.

## Каталог прогресс-событий GRR_2026

| ActionPolicyKey | EntityType | Задача |
| --- | --- | --- |
| `Boreholes.Research.View` | `PurchasedBorehole` | WellsViewed |
| `Map.Seismic.Create` | `Seismic` | SeismicProgram |
| `Boreholes.Create` | `PurchasedBorehole` | ExplorationDrilling |
| `Boreholes.Research.Purchase` | `LogName` / `Perforation` / `Intervention` | ResearchProgram |
