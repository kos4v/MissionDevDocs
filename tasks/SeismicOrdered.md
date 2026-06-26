# SeismicOrdered

Задача 2 миссии [DEMO](../DEMO/description.md): «Заказать 2D-сейсмику».

| Поле | Значение |
| --- | --- |
| Code | `SeismicOrdered` |
| Title | Провести 2D-сейсмику |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен создать минимум один сейсмический профиль. Упрощённая версия каталожной `SeismicProgram` — без требований к направлениям и количеству.

## EvaluationRuleJson

```json
{ "minRequired": 1 }
```

## ProgressValue (ValueJson)

```json
{ "entityIds": [] }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Map.Seismic.Create"`, `EntityType = "PurchasedSeismic"`.
- Накапливает уникальные `EntityId` в `entityIds`.
- Критерий: `entityIds.Count >= 1` → `Passed`.

## Decision

`DemoEntityCountTaskDecision(CompletedCount, RequiredCount, IsPassed)`.
