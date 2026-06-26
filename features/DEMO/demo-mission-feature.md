# Фича: миссия DEMO «Знакомство с OilCaseX»

Реализация обучающей миссии по [description.md](../../../../missions/DEMO/description.md).

## Цель

Провести пользователя по базовому маршруту: `карта → данные скважин → сейсмика → бурение → исследования → затраты → ход → прогресс задач`. Миссия не оценивает качество разработки — только факт прохождения действий.

## Состав

- 1 опубликованный `Mission` с кодом `DEMO`.
- 1 простой `MissionRunInitialConfig` (минимум: 1 стартовая скважина, 1 тип сейсмики, 1 тип исследования, ресурсы под все действия).
- 10 задач каталога (`MissionTask`), назначенных миссии через `MissionTaskAssignment`.
- `PolicySet`, открывающий минимальный функционал и скрывающий лишнее.

Все задачи — `ActionBased` (кроме явно отмеченных), оцениваются по `MissionEvent`. Описание каждой — в [tasks/](../tasks/), имя файла = `Code`.

| # | Задача из description | Code | Источник события (ActionPolicyKey) |
| --- | --- | --- | --- |
| 1 | Купить карту | [MapViewed](../../../missions/tasks/MapViewed.md) | `Map.View` |
| 2 | Провести 2D-сейсмику | [SeismicOrdered](../../../missions/tasks/SeismicOrdered.md) | `Map.Seismic.Create` |
| 3 | Построить разведочную скважину | [BoreholeDrilled](../../../missions/tasks/BoreholeDrilled.md) | `Boreholes.Create` |
| 4 | Провести ГИС | [ResearchOrdered](../../../missions/tasks/ResearchOrdered.md) | `Boreholes.Research.Purchase` |
| 5 | Построить эксплуатационную скважину | [ProductionBoreholeBuilt](../../../missions/tasks/ProductionBoreholeBuilt.md) | `Boreholes.Create` |
| 6 | Построить объект обустройства | [FacilityBuilt](../../../missions/tasks/FacilityBuilt.md) | `Map.OOA.Create` |
| 7 | Построить коммуникацию | [PipelineBuilt](../../../missions/tasks/PipelineBuilt.md) | `Map.Network.CreatePipe` |
| 8 | Посмотреть экономику | [CostsViewed](../../../missions/tasks/CostsViewed.md) | `Economy.Costs` |
| 9 | Завершить ход | [TurnCompleted](../../../missions/tasks/TurnCompleted.md) | `MissionRun.CompleteMove` |
| 10 | Пересчитать прогресс миссии | [MissionProgressChecked](../../../missions/tasks/MissionProgressChecked.md) | `Mission.Progress.View` |

## PolicySet миссии

**Открыто:** `Navigation.Home`, `Navigation.Map` + `Map.View`, `Navigation.Boreholes` + `Boreholes.View`/`Create`/`Research.View`/`Research.Purchase`, `Map.Seismic.Create`, `Navigation.Results`, `Navigation.Economy` + `Economy.Costs`, `Navigation.EndTurn` + `MissionRun.CompleteMove`.

**Скрыто/заблокировано:** промысловая сеть (`Map.Network.*`), расширенная статистика (`Statistic.*`), сложная добыча (`Economy.Production/Injection`), ГТМ (`Boreholes.Gtm.*`), итоговая комиссия.

## Что нужно реализовать

1. **Задачи каталога** — по одному классу `*Task : MissionTaskBase` на каждый Code из таблицы; зарегистрировать как `ITask`, бутстрап засидит их в каталог.
2. **ActionPolicy** `Mission.Progress.View` — для задачи `MissionProgressChecked` (нажатие «Пересчитать всё»/открытие вкладки «Задачи»).
3. **MissionRunInitialConfig** `DEMO` — учебный участок (см. формат `GRR_2026.json`).
4. **Mission `DEMO`** — `IsPublished = true`, привязка к конфигу и `PolicySet`, назначение 8 задач.
5. **Метрики/итоги** не требуются — миссия информационная, `MaxScore` номинальный.

## Критерии приёмки

- В DEMO открыты только перечисленные экраны.
- Каждая из 10 задач переходит `NotStarted → Passed` после соответствующего действия.
- «Пересчитать всё» обновляет прогресс всех задач (вызов `Decide` по каждой `ITask`).
- Прохождение всех задач завершает миссию без оценки качества.
