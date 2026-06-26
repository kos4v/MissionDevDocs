# Механика задачи WellsViewed

## Что это

Задача `WellsViewed` (код `WellsViewed`, класс `WellsViewedTask`): игрок должен открыть каротаж всех стартовых скважин прохождения.

**Стартовые скважины** — все `PurchasedBorehole` прохождения, зафиксированные в `ValueJson` при `InitTaskProgress`. Отдельного флага «стартовости» нет.

## Канонический сигнал просмотра

`GET Api/V1/LithologicalData/BoreholeLog/{boreholeId}` → `ActionPolicyKey = "Boreholes.Research.View"`, `EntityType = "PurchasedBorehole"`, `EntityId = boreholeId`.

Контроллер вызывает `Ok<PurchasedBorehole>(result, boreholeId)` — это пишет `EntityActionContext` в `HttpContext.Items`, `MissionEventActionFilter` читает и сохраняет `MissionEvent`.

## Расчёт прогресса

`WellsViewedTask.Decide(missionRunId)` вызывает `Evaluate`:

```text
viewedEntityIds = MissionEvents
  .Where(MissionAttemptId, ActionPolicyKey="Boreholes.Research.View",
         EntityType="PurchasedBorehole", EntityId != null)
  .Select(EntityId).Distinct()

→ помечает viewed[boreholeId] = true
→ Score = MaxScore * completed / total
→ Status = NotStarted | InProgress | Passed
```

Дедупликация — через `DISTINCT EntityId`, не `RecordUniqueAsync`.

## Что нужно дописать

- `Ok<PurchasedBorehole>(result, boreholeId)` в `BoreholeLog` endpoint.
- Вызов `Decide` из `MissionEventActionFilter` при `Boreholes.Research.View`.
- `Boreholes.Research.View` → `Entity<PurchasedBorehole>()` в `ActionPolicyCatalog`.
