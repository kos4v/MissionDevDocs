# Доменная модель миссий

Этот файл - индекс актуальной доменной модели миссий. Детали разнесены по небольшим документам, чтобы каждый файл оставался удобным для ревью.

## Документы

| Документ | Что описывает |
| --- | --- |
| [mission-domain-current-state.md](mission-domain-current-state.md) | текущая база X: `Squad`, `MissionRun`, `MissionRunInitialConfig`, границы ответственности |
| [mission-core-model.md](mission-core-model.md) | базовая модель: `Mission`, `MissionTask`, `MissionAttempt`, `MissionEvent` |
| [mission-task-model.md](mission-task-model.md) | задачи, критерии, метрики, progress критериев и `MissionSubmission` |
| [mission-attempt-lifecycle.md](mission-attempt-lifecycle.md) | назначение миссии админом, создание attempt и lifecycle |
| [mission-event-model.md](mission-event-model.md) | механизм записи `MissionEvent`, режимы `Record` / `RecordUnique` |
| [mission-definition-policy.md](mission-definition-policy.md) | bootstrap-конфиг `GRR_2026`, `MissionAttemptService`, policy и progress |

## Главная идея

Миссия - это сценарный слой поверх текущего `MissionRun`. Она не заменяет игровое состояние OilCaseX и не переносит в себя скважины, сейсмику, обустройство, ресурсы, карту или расчеты.

Миссионный слой должен отвечать только за то, чего нет в обычном X:

- понять, что активный `MissionRun` сейчас проходит миссию;
- применить правила и ограничения миссии;
- записать события, которые нельзя надежно восстановить из итогового состояния;
- посчитать прогресс задач;
- собрать финальную интерпретацию игрока;
- позже выполнить автопроверку и экспертную публикацию результата.

## Граница MVP

Для первой миссии `GRR_2026` не создаем полноценную универсальную платформу назначений, ответов и проверки. Но базовые сущности миссии нужны сразу, потому что `MissionRunInitialConfig` не хранит сценарий и задачи.

1. `Mission` в БД.
2. `MissionTask` в БД как общий пул задач.
3. `MissionTaskAssignment` в БД как состав конкретной миссии.
4. `MissionTaskCriterion` в БД.
5. `MissionTaskMetric` в БД.
6. `MissionAttempt` в БД.
7. `MissionAttemptCriterionProgress` в БД или on-demand progress service.
8. `MissionSubmission` в БД.
9. `MissionEvent` в БД.
10. Bootstrap-конфиг `GRR_2026` в коде или seed-данных.
11. `MissionEventService`.
12. `MissionAttemptService`.
13. `ActionPolicy` restrictions from active mission.
14. `MissionProgressService`.

Таблицы `MissionQuestion`, `MissionEvaluationResult` и `MissionTaskResult` пока считаются целевой моделью следующего этапа, а не обязательной частью MVP.

## Принцип именования

- `Squad` - только группа пользователей.
- `MissionRun` - только игровое прохождение.
- `Mission` - сценарий миссии, задачи и ссылка на стартовый `MissionRunInitialConfig`.
- `MissionTask` - задача из общего пула задач.
- `MissionTaskAssignment` - включение задачи в конкретную миссию.
- `MissionTaskCriterion` - проверяемый подпункт задачи.
- `MissionTaskMetric` - фактическая метрика задачи.
- `MissionAttempt` - конкретное прохождение миссии поверх `MissionRun`.
- `MissionAttemptCriterionProgress` - состояние критерия для конкретного прохождения.
- `MissionSubmission` - пользовательские ответы по миссии.
- `MissionEvent` - журнал миссионно значимых фактов.

Слово `Context` в именах сущностей миссий не используем, чтобы не путать их с EF `DbContext`.
Слово `Team` в новой модели миссий не используем, чтобы не вернуть старую путаницу.
