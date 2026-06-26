# BoreholeDrilled

Задача 3 миссии [DEMO](../DEMO/description.md): «Пробурить разведочную скважину».

| Поле | Значение |
| --- | --- |
| Code | `BoreholeDrilled` |
| Title | Пробурить разведочную скважину |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен создать площадку, запланировать разведочную скважину и задать профиль с конструкцией — пройти полный flow бурения.

## EvaluationRuleJson

```json
{ "minRequired": 1 }
```

## ProgressValue (ValueJson)

```json
{ "entityIds": [] }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Boreholes.Create"`, `EntityType = "PurchasedBorehole"`.
- Накапливает уникальные `EntityId` в `entityIds`.
- Критерий: `entityIds.Count >= 1` → `Passed`.

## Decision

`DemoEntityCountTaskDecision(CompletedCount, RequiredCount, IsPassed)`.

## Примечание

Стартовые скважины приходят из `MissionRunInitialConfig` и не порождают событие `Boreholes.Create`, поэтому в счётчик попадают только скважины, созданные игроком.
