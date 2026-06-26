# Фича: миссия DEMO «Знакомство с OilCaseX»

Реализация обучающей миссии по [description.md](../../missions/DEMO/description.md).

## Цель

Провести пользователя по базовому маршруту: `карта → данные скважин → сейсмика → бурение → исследования → затраты → ход → прогресс задач`. Миссия не оценивает качество разработки — только факт прохождения действий.

## Состав

- 1 опубликованный `Mission` с кодом `DEMO`.
- 1 простой `MissionRunInitialConfig` (минимум: 1 стартовая скважина, 1 тип сейсмики, 1 тип исследования, ресурсы под все действия).
- 10 задач каталога (`MissionTask`), назначенных миссии через `MissionTaskAssignment`.
- `PolicySet`, открывающий минимальный функционал и скрывающий лишнее.

Все задачи — `ActionBased`, оцениваются по `MissionEvent`. Описание каждой — в [tasks/](../../tasks/), имя файла = `Code`.

| # | Задача из description | Code | Источник события (ActionPolicyKey) |
| --- | --- | --- | --- |
| 1 | Купить карту | [MapViewed](../../tasks/MapViewed.md) | `Map.View` |
| 2 | Провести 2D-сейсмику | [SeismicOrdered](../../tasks/SeismicOrdered.md) | `Map.Seismic.Create` |
| 3 | Построить разведочную скважину | [BoreholeDrilled](../../tasks/BoreholeDrilled.md) | `Boreholes.Create` |
| 4 | Провести ГИС | [ResearchOrdered](../../tasks/ResearchOrdered.md) | `Boreholes.Research.Purchase` |
| 5 | Построить эксплуатационную скважину | [ProductionBoreholeBuilt](../../tasks/ProductionBoreholeBuilt.md) | `Boreholes.Create` |
| 6 | Построить объект обустройства | [FacilityBuilt](../../tasks/FacilityBuilt.md) | `Map.OOA.Create` |
| 7 | Построить коммуникацию | [PipelineBuilt](../../tasks/PipelineBuilt.md) | `Map.Network.CreatePipe` |
| 8 | Посмотреть экономику | [CostsViewed](../../tasks/CostsViewed.md) | `Economy.Costs` |
| 9 | Завершить ход | [TurnCompleted](../../tasks/TurnCompleted.md) | `MissionRun.CompleteMove` |
| 10 | Пересчитать прогресс миссии | [MissionProgressChecked](../../tasks/MissionProgressChecked.md) | `Mission.Progress.View` |

## PolicySet миссии

**Открыто:** `Navigation.Home`, `Navigation.Map` + `Map.View`, `Navigation.Boreholes` + `Boreholes.View`/`Create`/`Research.View`/`Research.Purchase`, `Map.Seismic.Create`, `Navigation.Results`, `Navigation.Economy` + `Economy.Costs`, `Navigation.EndTurn` + `MissionRun.CompleteMove`.

**Скрыто/заблокировано:** промысловая сеть (`Map.Network.*`), расширенная статистика (`Statistic.*`), сложная добыча (`Economy.Production/Injection`), ГТМ (`Boreholes.Gtm.*`), итоговая комиссия.

## Что уже готово

- Все 10 task-классов есть в `OilCaseX.Domain/Models/Missions/Tasks/*`.
- Все 10 task-классов зарегистрированы как `ITask`.
- `Mission.Progress.View` есть и используется для просмотра/пересчёта прогресса.
- Страница прогресса во Front показывает группы, теги и прогресс задач.

## Что осталось сделать

1. **MissionRunInitialConfig `DEMO`** — учебный участок. Сейчас в данных есть `October2025` и `GRR_2026`, отдельного DEMO-конфига нет.
2. **Mission `DEMO`** — `IsPublished = true`, привязка к конфигу и `PolicySet`, назначение 10 задач.
3. **Группы и теги** — заполнить `GroupName`, `SortOrder`, `MissionTaskTag`.
4. **PolicySet DEMO** — открыть только учебный маршрут и скрыть лишнее.
5. **Entity context** — проверить задачи, которые считают уникальные сущности (`SeismicOrdered`, `BoreholeDrilled`, `ResearchOrdered`, `ProductionBoreholeBuilt`).
6. **Метрики/итоги** не требуются — миссия информационная, `MaxScore` номинальный.

## Критерии приёмки

- В DEMO открыты только перечисленные экраны.
- Каждая из 10 задач переходит `NotStarted → Passed` после соответствующего действия.
- «Пересчитать всё» обновляет прогресс всех задач (вызов `Decide` по каждой `ITask`).
- Прохождение всех задач завершает миссию без оценки качества.
