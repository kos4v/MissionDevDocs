# План разработки фичи "Миссии"

Живой план: только текущий статус и следующее. Спецификации — в `domain/*`.

> 🟡 **kos4v** — маркер "нужно решение от тебя".

---

## Где мы сейчас

Скелет миссий стоит на постоянной БД:

- доменные сущности: `Mission`, `MissionAttempt`, `MissionTask`, `MissionTaskAssignment`, `MissionTaskMetric`, `MissionAttemptTaskProgress`, `MissionSubmission`, `MissionEvent`;
- `MissionTaskCriterion` **удалён** — поля влиты в `MissionTask`;
- `GRR_2026` живёт в БД как обычная миссия (bootstrap удалён);
- `ActionPolicy`: каталог ключей, `ActionPolicySnapshotBuilder`, `UiPolicyService`;
- `MissionEventActionFilter` пишет `MissionEvent` для успешных API actions с `[ActionPolicy]`;
- `EntityActionContext` через `Ok<TEntity>(value, entityId)` — явный способ передать `EntityType/EntityId` в фильтр;
- **`WellsViewedTask`** реализована: `MissionTaskBase` → `WellsViewedTask`, `MissionTaskBootstrapService`.

---

## В работе

Цель: довести запись событий и расчёт прогресса до рабочего состояния для `WellsViewed`.

- [ ] Добавить `Ok<PurchasedBorehole>(result, boreholeId)` в endpoint `LithologicalData/BoreholeLog/{boreholeId}` — чтобы `EntityId` писался в `MissionEvent`
- [ ] Вызывать `InitTaskProgress` из `MissionAttemptService.CreateAttempt` (сохранять возвращённый `MissionAttemptTaskProgress`)
- [ ] Вызывать `Decide(missionRunId)` из `MissionEventActionFilter` при `ActionPolicyKey == "Boreholes.Research.View"`
- [ ] Пометить `Boreholes.Research.View` как `Entity<PurchasedBorehole>()` в `ActionPolicyCatalog`
- [ ] `GET /Api/V1/Missions/Current/Progress` — эндпоинт прогресса

---

## Следующая итерация

- [ ] Lifecycle-команды attempt: `Submit`, `Review`, `PublishResults`
- [ ] Финальная форма ГРР: `GET /Form`, `PUT /Form/Draft`, `POST /Submit`
- [ ] Редактор задач/метрик миссии в админке

---

## Принятые решения

- **Стартовые скважины** — все `PurchasedBorehole` прохождения на момент `InitTaskProgress`. Флага «стартовости» нет, набор фиксируется в `ValueJson`.
- **Канонический сигнал просмотра скважины** — `ActionPolicyKey = "Boreholes.Research.View"` + `EntityType = "PurchasedBorehole"` + endpoint `BoreholeLog/{boreholeId}`.
- **Дедупликация просмотров** — через `DISTINCT EntityId` в `Evaluate`, не через `RecordUniqueAsync`.
- **EU/WFU стартовые** — `0` в конфиге, берутся из стартовых ОО.
- **Стартовые ОО** — можно демонтировать (не read-only).
- **ResultVisibilityMode GRR_2026** — `AfterManualPublish`.
- **Эталонные значения ГДМ** — на MVP мок; реальные — в бэклоге.

---

## Бэклог

- Референсные значения ГДМ в БД + админка (контур, контакты, запасы, классификация)
- Убрать legacy `PolicyDefinitions`
- Audit изменений `PolicySet`
- Lifecycle events для переходов `MissionAttempt`
- Миграция БД для текущих изменений домена (когда сервер доступен)

## Риски

| Код | Риск | План |
| --- | --- | --- |
| RISK-001 | Нет инструмента «испытание интервала» | MVP — ГДИ или прокси через Perforation/Intervention |
| RISK-003 | Несколько миссий на команду затрагивают JWT | Отложено после стабилизации ГРР-MVP |
