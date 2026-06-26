# План разработки фичи "Миссии"

Живой план на 2026-06-26. Подробная сводка для возвращения после паузы: [mission-summary-after-vacation.md](../mission-summary-after-vacation.md).

---

## Где мы сейчас

Фундамент миссий уже реализован в X:

- `Squad` владеет `MissionRun`; пользователи получают доступ к попыткам через принадлежность к `Squad`.
- `MissionAttemptService.CreateAttempt` назначает опубликованную миссию команде, создаёт отдельный `MissionRun` и `MissionAttempt`.
- `MissionSelectionController` отдаёт доступные пользователю attempts.
- `MissionTaskProgressService` отдаёт список задач, агрегированный прогресс, формы, submit и ручной recalculate.
- `MissionTaskBootstrapService` сидирует зарегистрированные `ITask` в каталог.
- `MissionEventActionFilter` пишет `MissionEvent` по успешным API actions с `[ActionPolicy]`.
- Задачи миссии группируются через `MissionTaskAssignment.GroupName`.
- Задачи имеют теги через `MissionTaskTag` / `MissionTaskTagLink`.
- В админке есть управление миссиями, tasks assignments, тегами задач, attempts и squads.
- Во фронте есть выбор миссии и вкладка `Задачи` с группами, тегами, формами, submit и recalculate.
- Для новой витрины миссий есть mock endpoints `Views/Browser/Missions/Showcase`.

## Реализованные task-классы

DEMO:

- `MapViewedTask`
- `SeismicOrderedTask`
- `BoreholeDrilledTask`
- `ResearchOrderedTask`
- `ProductionBoreholeBuiltTask`
- `FacilityBuiltTask`
- `PipelineBuiltTask`
- `CostsViewedTask`
- `TurnCompletedTask`
- `MissionProgressCheckedTask`

GRR / базовые аналитические:

- `WellsViewedTask`
- `SeismicProgramTask`
- `NewBoreholeResearchTask`
- `WellClassificationTask`

## В работе дальше

Цель ближайшей итерации: пройти DEMO end-to-end на реальной БД и снять главные разрывы событий.

1. Дочинить entity context для action-based задач:
   - `Map.Seismic.Create` должен вернуть entity context для `PurchasedSeismic`;
   - `Boreholes.Research.View` должен дать `EntityType = PurchasedBorehole` и `EntityId = boreholeId`.
2. Решить постоянную точку автоматического пересчёта после записи `MissionEvent`. Сейчас есть ручной `Recalculate`.
3. Создать `MissionRunInitialConfig` для DEMO.
4. Засидировать `Mission` с кодом `DEMO`, назначить 10 задач, группы и теги.
5. Создать `PolicySet` для DEMO.
6. Назначить DEMO тестовой `Squad` через админку и пройти пользовательский сценарий во Front.

## Следующая итерация

1. Lifecycle-команды attempt: `Submit`, `Review`, `PublishResults`, `Cancel`, `Block`.
2. Backend-policy для read-only статусов `Submitted`, `Reviewed`, `ResultsPublished`.
3. Подключить UI policy states к отдельным элементам страницы прогресса и витрины.
4. Засидировать GRR mission на `GRR_2026`, назначить задачи и PolicySet.
5. Проверить GRR на реальных данных: `WellsViewed`, `SeismicProgram`, `NewBoreholeResearch`, `WellClassification`.

## Бэклог

- Эталонная ГДМ в БД + админка: контур, контакты, запасы, классификация скважин, интервалы.
- Редактор `EvaluationRuleJson` и метрик миссии в админке.
- Новые поля форм: `multiChoice`, `text`, табличный репитер, `contour`.
- Экран итогов, автосравнение с эталоном и решение комиссии.
- Audit изменений `PolicySet` и защита от удаления используемых наборов.
- Убрать legacy `PolicyDefinitions`, когда миссии полностью живут в БД.

## Риски

| Код | Риск | План |
| --- | --- | --- |
| RISK-001 | Нет инструмента «испытание интервала» для GRR | MVP — ГДИ или прокси через Perforation/Intervention |
| RISK-002 | Эталонная ГДМ не готова | Сначала мок/сид, потом БД+админка |
| RISK-003 | `MissionEvent` без `EntityId` ломает count-задачи | Довести entity context перед полной проверкой DEMO/GRR |
