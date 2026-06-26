# ResearchOrdered

Задача 4 миссии [DEMO](../DEMO/description.md): «Провести ГИС/РИГИС».

| Поле | Значение |
| --- | --- |
| Code | `ResearchOrdered` |
| Title | Получить ГИС/РИГИС |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен заказать минимум одно исследование (ГИС/каротаж) по новой скважине — понять связь скважины и исследований.

## EvaluationRuleJson

```json
{ "minRequired": 1 }
```

## ProgressValue (ValueJson)

```json
{ "entityIds": [] }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Boreholes.Research.Purchase"`, `EntityType = "PurchasedBorehole"`.
- Накапливает уникальные `EntityId` в `entityIds`.
- Критерий: `entityIds.Count >= 1` → `Passed`.

## Decision

`DemoEntityCountTaskDecision(CompletedCount, RequiredCount, IsPassed)`.
