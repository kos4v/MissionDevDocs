# PipelineBuilt

Задача 7 миссии [DEMO](../DEMO/description.md): «Построить коммуникацию».

| Поле | Значение |
| --- | --- |
| Code | `PipelineBuilt` |
| Title | Построить коммуникацию |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен соединить скважину, объект обустройства или точку реализации трубопроводом. Задача показывает, как строится транспортная сеть на карте.

## EvaluationRuleJson

```json
{}
```

## ProgressValue (ValueJson)

```json
{ "completed": false }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Map.Network.CreatePipe"`.
- Критерий: ≥ 1 событие → `completed = true` → `Passed`.

## Decision

`DemoTaskDecision(Completed, IsPassed)`.
