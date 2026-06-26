# TurnCompleted

Задача 9 миссии [DEMO](../DEMO/description.md): «Завершить ход».

| Поле | Значение |
| --- | --- |
| Code | `TurnCompleted` |
| Title | Завершить ход |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен выполнить переход на следующий шаг — понять механику времени.

## EvaluationRuleJson

```json
{}
```

## ProgressValue (ValueJson)

```json
{ "completed": false }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "MissionRun.CompleteMove"`.
- Критерий: ≥ 1 событие → `completed = true` → `Passed`.

## Decision

`DemoTaskDecision(Completed, IsPassed)`.
