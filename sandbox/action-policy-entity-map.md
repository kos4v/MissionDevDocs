# Карта ActionPolicyKey → сущность домена

Спецификация для `MissionActionRecordOptions`. Фильтр по этой карте определяет `EntityType`, источник `EntityId` и нужно ли писать событие.

Источники `EntityId`: `route:<имя>`, `query:<имя>`, `body:<поле>`, `result` (id из ответа), `context:MissionRunId`, `undefined`.

---

## Карта

### Карта (`Map.*`)

| ActionPolicyKey | EntityType | EntityId | Запись |
| --- | --- | --- | --- |
| `Map.View` | — | — | нет |
| `Map.Seismic.Create` | `Seismic` | `result` | **да** |
| `Map.OOA.Create` | `ObjectOfArrangement` / `Wellpad` | `result` | да |
| `Map.OOA.ChangeStatus` | `ObjectOfArrangement` / `Wellpad` | `body:Id` / `route` | да |
| `Map.Network.CreateNode` | `Node` | `result` | да |
| `Map.Network.CreatePipe` | `Pipe` | `result` | да |
| `Map.Network.ChangeNodeStatus` | `Node` | `route:nodeId` | да |
| `Map.Network.ChangePipeStatus` | `Pipe` | `route:pipeId` | да |
| `Map.OOA.View` / `Map.Network.View` / `Map.Borehole.ViewOnMap` | — | — | нет |

### Скважины (`Boreholes.*`)

| ActionPolicyKey | EntityType | EntityId | Запись |
| --- | --- | --- | --- |
| `Boreholes.View` | `PurchasedBorehole` (если есть id) / — | `route:boreholeId` / `query:boreholeId` | да (одиночный) |
| `Boreholes.Create` | `PurchasedBorehole` | `result` | **да** |
| `Boreholes.Copy` | `PurchasedBorehole` | `result` | да |
| `Boreholes.Delete` | `PurchasedBorehole` | `route:boreholeId` | да |
| `Boreholes.ChangeStatus` | `PurchasedBorehole` | `body:BoreholeId` / `route` | да |
| `Boreholes.Research.View` | `PurchasedBorehole` | `route:boreholeId` | **да** (прогресс WellsViewed) |
| `Boreholes.Research.Purchase` | `LogName` / `Perforation` / `Intervention` | `result` / `route` | **да** |
| `Boreholes.Research.CoreSelection` | `PurchasedBorehole` | `body:BoreholeId` / `route` | да |
| `Boreholes.Gtm.Purchase` | `Intervention` | `result` | да |
| `Boreholes.Production.View` / `Boreholes.Gtm.View` | — | — | нет |

### Экономика / Результаты / Статистика

Все — без сущности, запись нет.

### Прохождение (`MissionRun.*`)

| ActionPolicyKey | EntityType | EntityId | Запись |
| --- | --- | --- | --- |
| `MissionRun.Reset` / `Restore` / `CompleteMove` / `SendProjectToCalculation` | `MissionRun` | `context:MissionRunId` | да (audit) |

---

## Прогресс-релевантные ключи GRR_2026

| Задача | ActionPolicyKey | EntityType |
| --- | --- | --- |
| `WellsViewed` | `Boreholes.Research.View` | `PurchasedBorehole` |
| `SeismicProgram` | `Map.Seismic.Create` | `Seismic` |
| `ExplorationDrilling` | `Boreholes.Create` | `PurchasedBorehole` |
| `ResearchProgram` | `Boreholes.Research.Purchase` | `LogName` / `Perforation` / `Intervention` |

---

## Открытые вопросы

1. **Списки не пишем** — `Boreholes.View` на `All`, `Map.Borehole.ViewOnMap`, `Results.BoreholeView` без `EntityId` — `undefined`, запись нет.
   > 🟡 **kos4v** — подтверди.
2. **Смешанный источник id** — `Boreholes.ChangeStatus` берёт id из `body` или `route`. Селектор пробует `route → query → body` по порядку.
   > 🟡 **kos4v** — ок?
