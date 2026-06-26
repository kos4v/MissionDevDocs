# План разработки фичи "Миссии"

Живой план: только текущий статус и следующее. Спецификации — в `domain/*`.

> 🟡 **kos4v** — маркер "нужно решение от тебя".

---

## Где мы сейчас

Скелет миссий стоит на постоянной БД и частично подключён к API:

- доменные сущности: `Mission`, `MissionAttempt`, `MissionTask`, `MissionTaskAssignment`, `MissionTaskMetric`, `MissionAttemptTaskProgress`, `MissionSubmission`, `MissionEvent`;
- `MissionTaskCriterion` **удалён** — поля влиты в `MissionTask`;
- `ActionPolicy`: каталог ключей, `ActionPolicySnapshotBuilder`, `UiPolicyService`;
- `MissionEventActionFilter` пишет `MissionEvent` для успешных API actions с `[ActionPolicy]`;
- `EntityActionContext` через `Ok<TEntity>(value, entityId)` — явный способ передать `EntityType/EntityId` в фильтр;
- `MissionTaskBootstrapService` сидирует executable-задачи в каталог при старте;
- реализованы task-классы: `WellsViewedTask`, `SeismicProgramTask`, `NewBoreholeResearchTask`, `WellClassificationTask`;
- для задач есть `MissionTaskController`: `GET /Api/V1/MissionTask`, `GET /Api/V1/MissionTask/Progress`, `GET {code}/Form`, `POST {code}/Submit`;
- для ручной проверки прогресса есть `POST /Api/V1/MissionTask/Recalculate` и `POST /Api/V1/MissionTask/{code}/Recalculate`;
- в админке можно управлять составом задач миссии: добавить задачу из пула, изменить балл/порядок/обязательность, удалить задачу;
- во фронте таб `Задачи` показывает прогресс active attempt, формы задач, submit и ручной пересчёт;
- `MissionAttemptService.CreateAttempt` создаёт `MissionRun` + `MissionAttempt` для `Squad`.

---

## В работе

Цель: связать уже реализованные task-классы с lifecycle attempt и записью событий.

- [ ] Вызывать `InitTaskProgress` из `MissionAttemptService.CreateAttempt` для задач, включённых в миссию
- [ ] Решить постоянную точку вызова пересчёта после записи `MissionEvent`; сейчас доступен ручной `Recalculate`
- [ ] Пометить `Boreholes.Research.View` как entity-action и вернуть `Ok<PurchasedBorehole>(..., boreholeId)` в endpoints просмотра скважины
- [ ] Вернуть `Ok<PurchasedSeismic>(..., purchasedSeismicId)` в endpoint покупки сейсмики
- [ ] Проверить `Map.Seismic.Create` delete endpoint: это удаление, но сейчас размечено тем же action key, что создание
- [ ] Подключить отдельные UI policy keys к элементам страницы прогресса миссии

---

## Следующая итерация

- [ ] Lifecycle-команды attempt: `Submit`, `Review`, `PublishResults`
- [ ] Финальная форма ГРР: решить, остаётся ли `MissionSubmission` как агрегатная отправка или достаточно task-level `Submit`
- [ ] Редактор эталонных правил задач (`EvaluationRuleJson`) и метрик миссии в админке

---

## Принятые решения

- **Стартовые скважины** — все `PurchasedBorehole` прохождения на момент `InitTaskProgress`. Флага «стартовости» нет, набор фиксируется в `ValueJson`.
- **Канонический сигнал просмотра скважины** — `ActionPolicyKey = "Boreholes.Research.View"` + `EntityType = "PurchasedBorehole"` + endpoint `BoreholeLog/{boreholeId}`.
- **Дедупликация просмотров** — через `DISTINCT EntityId` в `Evaluate`, не через `RecordUniqueAsync`.
- **Submission-based задачи** — через `ISubmittableTask`, универсальный `TaskForm`, общий `MissionTaskController`.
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
