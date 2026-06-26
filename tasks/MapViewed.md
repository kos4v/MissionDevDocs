# MapViewed

Задача 1 миссии [DEMO](../DEMO/description.md): «Открыть карту».

| Поле | Значение |
| --- | --- |
| Code | `MapViewed` |
| Title | Открыть карту |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен запланировать покупку карты, завершить ход и открыть готовую карту лицензионного участка. Задача знакомит с циклом «заказ → завершение хода → результат».

## EvaluationRuleJson

```json
{}
```

## ProgressValue (ValueJson)

```json
{ "completed": false }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Map.View"`.
- Критерий: ≥ 1 событие → `completed = true` → `Passed`.

## Decision

`DemoTaskDecision(Completed, IsPassed)`.
