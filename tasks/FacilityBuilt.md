# FacilityBuilt

Задача 6 миссии [DEMO](../DEMO/description.md): «Построить объект обустройства».

| Поле | Значение |
| --- | --- |
| Code | `FacilityBuilt` |
| Title | Построить объект обустройства |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен разместить на карте минимум один объект обустройства (ОО) — сепаратор, насосную станцию или другой базовый ОО, необходимый для добычи.

## EvaluationRuleJson

```json
{}
```

## ProgressValue (ValueJson)

```json
{ "completed": false }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Map.OOA.Create"`.
- Критерий: ≥ 1 событие → `completed = true` → `Passed`.

## Decision

`DemoTaskDecision(Completed, IsPassed)`.
