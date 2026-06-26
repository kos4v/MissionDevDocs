# MissionProgressChecked

Задача 10 миссии [DEMO](../DEMO/description.md): «Пересчитать прогресс миссии».

| Поле | Значение |
| --- | --- |
| Code | `MissionProgressChecked` |
| Title | Проверить прогресс миссии |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен открыть вкладку «Задачи» и нажать «Пересчитать всё» — увидеть mission progress.

## EvaluationRuleJson

```json
{}
```

## ProgressValue (ValueJson)

```json
{ "completed": false }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Mission.Progress.View"`.
- Критерий: ≥ 1 событие → `completed = true` → `Passed`.

## Decision

`DemoTaskDecision(Completed, IsPassed)`.

## Особенность

Задача само-референтна: событие `Mission.Progress.View` пишется при открытии/пересчёте прогресса. Если событие появилось после текущего пересчёта, задача перейдёт в `Passed` на следующем пересчёте или обновлении прогресса.
