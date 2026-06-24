# План разработки фичи "Миссии"

## Как пользоваться этим документом

Это **живой план**, а не спека. Здесь только то, что делается сейчас и что идёт следующим.
Спецификации сущностей и контрактов живут в `domain/*` и `../policy/*` — сюда не дублируются.

Правила:

- одна итерация = 3-7 задач; если больше, итерация размылась;
- задача = одна строка с чекбоксом; если нужно больше слов — это не задача, а открытый вопрос (секция ниже);
- при смене плана редактируем секции "В работе" / "Следующая итерация", а не переписываем весь документ;
- решения, которые может принять только владелец продукта/геолог, помечены маркером **`kos4v`** — их нужно заполнить до того, как зависящая задача уйдёт в работу.

> 🟡 **kos4v** — маркер "нужно решение/данные от тебя". Грепается по слову `kos4v`. Закрытые решения переезжают в [Принятые решения](#принятые-решения).

---

## Где мы сейчас

Базовый скелет миссий уже стоит на постоянной БД (этапы аналитики и доменной модели закрыты):

- доменные сущности в БД: `Mission`, `MissionAttempt`, `MissionTask`, `MissionTaskAssignment`,
  `MissionTaskCriterion`, `MissionTaskMetric`, `MissionAttemptCriterionProgress`, `MissionSubmission`, `MissionEvent`;
- игровое состояние разведено: `Squad` (команда пользователей) / `MissionRun` (прохождение), активный контекст в JWT через `ActiveMissionRunId`;
- **миссии живут только в БД**: hardcoded bootstrap `GRR_2026` удалён, `GRR_2026` создаётся и редактируется как обычная запись `Mission`;
- админка: CRUD миссий, CRUD `PolicySet`, назначение `PolicySet` на миссию, список назначенных прохождений;
- `ActionPolicy`: каталог ключей, `ActionPolicySnapshotBuilder` читает ограничения из `Mission → PolicySet`, `UiPolicyService` строит фронт-проекцию;
- полный проход `[ActionPolicy]` по игровым контроллерам (API V1 + legacy `Views/Browser/*`) выполнен;
- `MissionEventActionFilter` пишет `MissionEvent` для успешных API-actions с `[ActionPolicy]`;
- заведён каркас `Missions/Progress/Evaluators/Grr2026` (пока пустой).

---

## В работе (текущая итерация: Event tracking → Progress)

Цель итерации: довести запись событий до состояния, из которого считается прогресс по `START_WELL_ANALYSIS` и `SEISMIC_PROGRAM`.

- [ ] Прогресс `START_WELL_ANALYSIS` строим на событии просмотра скважины через существующий ключ `Boreholes.View` — отдельной сущности "стартовая скважина" нет. "Стартовость" определяется по конфигу прохождения на этапе расчёта прогресса, а не отдельным policy-ключом
- [x] `MissionActionRecordOptions` — карта `ActionPolicy → (EntityType, EntityId-селектор)` (`OilCaseX.Api/Auth/MissionActionRecordOptions.cs`); селекторы route/query/body/result; где сущности нет — `undefined`. Спека: [sandbox/action-policy-entity-map.md](../../sandbox/action-policy-entity-map.md)
- [x] `MissionEventActionFilter` извлекает `EntityType` / `EntityId` и пишет в `MissionEvent` (только `Record`; дедуп на расчёте прогресса через `DISTINCT EntityId`)
- [ ] `MissionProgressService` — расчёт on-demand по `MissionEvent` + `Purchased*` для `START_WELL_ANALYSIS` и `SEISMIC_PROGRAM`
- [ ] `GET /Api/V1/Missions/Current/Progress`

## Сделано в этой итерации

- [x] `MissionEventService` (`RecordAsync` / `RecordUniqueAsync`)
- [x] `MissionEventActionFilter` поверх `[ActionPolicy]` (commit `deb52963`)
- [x] Swagger-фильтр `ActionPolicyOperationFilter` (commit `b29ea7ae`)
- [x] Переименование `EventType → ActionPolicyKey` в `MissionEvent` (commit `017db0a0`)

## Следующая итерация (черновик)

- [ ] **Дизайн пула задач** — продумать, как описывается пул `MissionTask`, из которого собирается миссия. Много нестандартных задач, описанных скриптами/правилами (см. открытый вопрос Q1 ниже). Это блокирует `MaxScore`/`IsRequired` и редактор задач
- [ ] Lifecycle-команды попытки: `Submit` → `OnReview`, `Review` → `Reviewed`, `PublishResults` → `ResultsPublished` (+ lifecycle policy-ключи в каталог)
- [ ] Финальная форма ГРР: `GET /Form`, `PUT /Form/Draft`, `POST /Submit` (хранение в `MissionSubmission`); контур залежи и эталон — на моках, см. бэклог
- [ ] Редактор задач/критериев/метрик миссии в админке (после дизайна пула задач)
- [ ] Проверки целостности миссии перед публикацией (есть конфиг, policy, задачи)

---

## Открытые вопросы

- **Q1. Дизайн пула задач.** Миссия состоит из пула `MissionTask`, среди которых много нестандартных задач, описанных скриптами/правилами (не только "купи N сейсмик"). Нужно продумать общую модель: как задача описывает свою проверку (`EvaluationRuleJson` / скрипт), как это ложится на `MissionTaskCriterion` и evaluator. Блокирует веса задач, редактор в админке и evaluator. Сюда же стягивается старый вопрос про канон "испытания интервала" (`ГДИ` vs прокси `Perforation/Intervention`) — это частный случай скриптовой задачи.
  > 🟡 **kos4v** — собрать примеры "необычных" задач ГРР, чтобы зафиксировать модель описания.

---

## Принятые решения

- **EU/WFU стартовые** — формируются из `StartObjects` прохождения, базовые `EU/WFU = 0` в конфиге (не задаются числом). `GRR_2026.json` правим под это.
- **Стартовые ОО (генераторы, жилые блоки)** — **можно демонтировать** (не read-only). Policy/UiPolicy ГРР под это не запрещают демонтаж.
- **GRR_2026** — не hardcode, живёт в БД как обычная миссия. Bootstrap-определение удалено.
- **Эталонные значения ГДМ (контур, контакты, запасы, классификация скважин)** — в БД пока **нет**, на MVP используем **мок**. Реальные значения и админка — в бэклоге.
- **Контур залежи в форме** — на MVP мок; финальная модель (выбор/рисование) решается вместе с эталоном ГДМ.
- **ResultVisibilityMode `GRR_2026`** — `AfterManualPublish`, на данном этапе непринципиально.
- **Версионирование правил автопроверки** — не нужно.

---

## Бэклог после MVP

- **Референсные значения ГДМ в БД + админка** — добавить хранение эталона миссии (контур, контакты OWC/GOC, запасы OOIP/OGIP, классификация и интервалы стартовых скважин) и редактор. Снимает моки финальной формы и evaluator
- Убрать legacy `PolicyDefinitions`, когда `GRR_2026` и следующие миссии полностью живут в БД
- Audit изменений `PolicySet` и назначений `PolicySet` на миссии
- Запретить удаление/опасное изменение `PolicySet`, если он используется опубликованными миссиями
- Уточнить audit-события переходов `MissionAttempt` и payload для `MissionReviewed` / `MissionResultsPublished`
- Целевые сущности после MVP: `MissionAssignment`, `MissionQuestion`, `MissionAnswerDraft`, `MissionReferenceModel`, `MissionEvaluationResult`, `MissionTaskResult`
- Синхронизировать статусы в `mission-delivery-plan.md` с реальным состоянием кода (сейчас всё `⬜`, хотя этапы 0/5 и большая часть 2 закрыты)

## Известные риски

| Код | Риск | План |
| --- | --- | --- |
| RISK-001 | Нет полноценного инструмента "испытание интервала" | На MVP — `ГДИ` или прокси через `Perforation`/`Intervention`; финализируется в дизайне пула задач (Q1) |
| RISK-002 | Не финализирован naming `MissionRun` / `MissionTemplate` / новая `Team` | До этапа 10 держим `Squad` + `MissionRun` |
| RISK-003 | Несколько миссий на команду затрагивают JWT и пользовательский контекст | Отложено на этап 10 после стабилизации ГРР-MVP |
