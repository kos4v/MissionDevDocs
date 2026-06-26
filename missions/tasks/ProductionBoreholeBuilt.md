# ProductionBoreholeBuilt

Задача 5 миссии [DEMO](../DEMO/description.md): «Построить эксплуатационную скважину».

| Поле | Значение |
| --- | --- |
| Code | `ProductionBoreholeBuilt` |
| Title | Построить эксплуатационную скважину |
| Kind | `ActionBased` |
| MaxScore | 1 |
| IsRequired | true |

## Описание

Пользователь должен пробурить вторую скважину — эксплуатационную. Задача выполняется после `BoreholeDrilled` и требует суммарно ≥ 2 созданных скважин в прохождении.

## EvaluationRuleJson

```json
{ "minRequired": 2 }
```

## ProgressValue (ValueJson)

```json
{ "entityIds": [] }
```

## Evaluate

- Источник: `MissionEvent` с `ActionPolicyKey = "Boreholes.Create"`, `EntityType = "PurchasedBorehole"`.
- Накапливает уникальные `EntityId` в `entityIds` (те же события, что у `BoreholeDrilled`).
- Критерий: `entityIds.Count >= 2` → `Passed`.

## Decision

`DemoEntityCountTaskDecision(CompletedCount, RequiredCount, IsPassed)`.

## Примечание

Стартовые скважины из `MissionRunInitialConfig` не порождают событие `Boreholes.Create` — в счётчик попадают только скважины, созданные игроком. Задача считается отдельной от `BoreholeDrilled` для явного разделения этапов «разведка» и «добыча» в UI.
