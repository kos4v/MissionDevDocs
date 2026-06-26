# CostsViewed

Задача 8 миссии [DEMO](../DEMO/description.md): «Посмотреть экономику».

| Поле | Значение |
| --- | --- |
| Code | `CostsViewed` |
| Title | Проверить экономику |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен открыть экран затрат и увидеть стоимость действий.

## EvaluationRuleJson

```json
{}
```

## ProgressValue (ValueJson)

```json
{ "completed": false }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Economy.Costs"`.
- Критерий: ≥ 1 событие → `completed = true` → `Passed`.

## Decision

`DemoTaskDecision(Completed, IsPassed)`.
