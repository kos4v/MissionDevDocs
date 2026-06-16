# Замечания к документации по миссиям

Дата ревью: 2026-06-16

## Что сделано хорошо

- Разделение runtime-first (Этапы 1–4) и постоянной БД (Этап 5+) чётко описано — позволяет начать реализацию без полной доменной модели.
- Интеграционные точки перечислены явно (9 точек в `mission-current-x-integration.md`) с именами реальных сервисов и примерами кода.
- State machine в `mission-attempt-lifecycle.md` полная: все переходы, предусловия, побочные эффекты.
- API-контракты разделены на Player / Admin и Runtime MVP / полная БД.
- Открытые вопросы явно зафиксированы во всех ключевых документах.

---

## Критические проблемы (блокируют реализацию)

### 1. `TeamId` в event-контракте устареет после переименования

В `mission-domain-model.md` у `MissionEvent` поле `TeamId` описано как «команда X». В `mission-runtime-contract.md` runtime-контракт тоже использует `teamId`. После переименования `Team → MissionRun` это поле должно стать `MissionRunId`, но ни один документ не фиксирует этот план для таблицы событий. Разработчик, начавший с runtime-контракта, получит устаревшее поле в схеме.

**Исправление:** добавить в `mission-runtime-contract.md` явную заметку — «поле `teamId` в событиях соответствует целевому `MissionRunId`; при переносе на постоянную БД поле переименовывается».

### 2. Нет решения о хранении `MissionContext`

`mission-runtime-contract.md` предлагает три варианта (`MissionRuntimeContext`, JSON в `Team`, key-value) и оставляет выбор открытым. Без этого решения Этапы 1–4 нельзя начать — разработчики backend и frontend упрутся в вопрос «откуда читать `missionCode`».

**Исправление:** зафиксировать выбор как ADR прямо в `mission-runtime-contract.md`.

### 3. Нет ответа на вопрос о выборе активной миссии

`GET /Api/V1/Missions/Current` отдаёт текущий контекст, но если игрок может быть в нескольких миссиях — как выбирается «Current»? Вопрос перечислен как открытый (#3 в `mission-api-contracts.md`), но он блокирует весь player API и механизм `TeamId` в JWT.

**Исправление:** закрыть вопрос #3 до начала Этапа 2.

### 4. Противоречие между приоритетом P0 в бэклоге и Этапом 10 в roadmap

`OCMIS-001/002` — приоритет P0 (переосмыслить `Team`), но в roadmap это Этап 10 — самый последний. При движении по Этапам 1–9 разработчики будут закреплять паттерн `TeamId = игровое состояние`, а потом переписывать всё.

**Исправление:** добавить в roadmap явную оговорку: «Этапы 1–9 используют временный `PlayerTeam`; рефактор `Team` — отдельный проект после стабилизации ГРР-MVP».

---

## Значимые несоответствия

### 5. Логическое противоречие в ERD (`mission-domain-model.md`)

```
Team ||--o{ MissionAttempt : owns
MissionAttempt ||--|| MissionRun : runs_in
```

`Team` здесь — новая команда пользователей, `MissionRun` — переименованная старая `Team`. Но `MissionAttempt` уже содержит `AssignmentId → MissionAssignment.TeamId`. Прямая связь `Team → MissionAttempt` дублирует эту цепочку. Нужно либо убрать прямую связь, либо объяснить, зачем оба пути.

### 6. `MissionAssignment` — `UserId` или `TeamId` без правила приоритета

Поля `UserId` (`string?`) и `TeamId` (`int?`) сосуществуют без описания, что происходит, если назначение на команду, но в попытке нужен `UserId`. Lifecycle-документ не отвечает.

**Исправление:** выбрать один субъект назначения или добавить явное правило: «если `TeamId` задан — `UserId` игнорируется».

### 7. `FunctionalRestrictionSet` смешивает запреты и критерии оценки

В примере JSON поле `"minTotal": 4` в `actions.Purchased.Seismic.Create` одновременно служит и ограничением (нельзя до 4-го профиля заблокировать?), и минимальным порогом для оценки. `MissionPolicyService` и `MissionEvaluator` — разные компоненты.

**Исправление:** разнести в структуре: `"policy": { "maxTotal": 8 }` и `"evaluationHints": { "minTotal": 4, "minByDirection": {...} }`, или явно задокументировать, что один и тот же минимум используется обоими компонентами.

### 8. `MissionReferenceModel` отсутствует в бэклоге и Этапе 5

`Mission.ReferenceModelId` ссылается на `MissionReferenceModel` — критичная сущность для evaluator ГРР (эталонный контур, запасы, классификация скважин). В `OCMIS-010` среди сущностей к добавлению её нет; в Этапе 5 roadmap она тоже не упоминается. При реализации evaluator (Этап 7) разработчик обнаружит недостающую таблицу.

**Исправление:** добавить `MissionReferenceModel` в `OCMIS-010` и в список сущностей Этапа 5.

### 9. Черновики ответов (`Form/Draft`) не имеют доменной сущности

`PUT /Api/V1/Missions/Current/Form/Draft` сохраняет черновик, но `MissionAnswer` в модели — финальная сущность с `SubmittedAtUtc`. Где хранится черновик — не описано.

**Исправление:** добавить в `mission-domain-model.md` описание хранения черновика (отдельная таблица `MissionAnswerDraft`, JSON в `MissionContext` или другое).

---

## Мелкие замечания

### 10. Опечатка в имени папки

`docs/features/missons/` → должно быть `missions/`.

### 11. Баг в коде `TeamInitialConfig.RemovePOOA`

Файл: `OilCaseX/OilCaseX.Domain/Models/Player/InitialConfig/TeamInitialConfig.cs`, строка 91:

```csharp
// Текущий (баг): Y сравнивается с x, а не с y
if ((pooa.X, pooa.Y) == (x, x))

// Правильно:
if ((pooa.X, pooa.Y) == (x, y))
```

`RemovePOOA` никогда не найдёт объект по правильным координатам при `x != y`.

### 12. `MissionAttempt.MissionId` — неявная денормализация

`MissionId` уже доступен через `AssignmentId → MissionAssignment.MissionId`. Хранить его напрямую на `MissionAttempt` — денормализация, которая нигде не объяснена как намеренная. Нужно либо убрать поле, либо добавить заметку «хранится для производительности; должно совпадать с `Assignment.MissionId`».

### 13. Коды задач ГРР расходятся между документами

В `mission-runtime-contract.md` и `mission-api-contracts.md` используется код `WATCH_10_SEISMICS`. В `mission-domain-model.md` и `mission-current-x-integration.md` — `SEISMIC_PROGRAM`, `START_WELL_ANALYSIS` и т.д. Нужна единая таблица кодов задач в `mission-domain-model.md`.

---

## Что рекомендую добавить в документы

| # | Документ | Что добавить |
|---|---|---|
| A | `mission-runtime-contract.md` | ADR о хранении `MissionContext` и заметку о переименовании `teamId → missionRunId` |
| B | `mission-backlog.md` | `MissionReferenceModel` в `OCMIS-010` |
| C | `mission-domain-model.md` | Сущность или описание хранения черновиков ответов; единая таблица кодов задач ГРР |
| D | `mission-api-contracts.md` | Закрыть открытый вопрос #3 (выбор активной миссии) |
| E | `mission-implementation-roadmap.md` | Явная оговорка о временном `PlayerTeam` на Этапах 1–9 |
| F | `mission-domain-model.md` | Разделить `policy` и `evaluationHints` в `FunctionalRestrictionSet` или явно задокументировать двойное использование |
