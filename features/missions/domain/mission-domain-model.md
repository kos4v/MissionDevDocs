# Доменная модель миссий

Индекс документации по миссионной фиче.

## Документы

| Документ | Что описывает |
| --- | --- |
| [mission-domain-current-state.md](mission-domain-current-state.md) | `Squad`, `MissionRun`, `MissionRunInitialConfig` |
| [mission-core-model.md](mission-core-model.md) | `Mission`, `MissionTask`, `MissionAttempt`, `MissionEvent` |
| [mission-task-model.md](mission-task-model.md) | задачи, прогресс, `MissionSubmission` |
| [mission-attempt-lifecycle.md](mission-attempt-lifecycle.md) | создание attempt и lifecycle |
| [mission-event-model.md](mission-event-model.md) | механизм записи `MissionEvent` |
| [mission-definition-policy.md](mission-definition-policy.md) | policy и progress |

## Главная идея

Миссия — сценарный слой поверх `MissionRun`. Миссионный слой отвечает за:

- определение, что `MissionRun` проходит миссию;
- применение policy-ограничений;
- запись `MissionEvent` (факты, которые нельзя восстановить из `Purchased*`);
- расчёт прогресса задач;
- финальную интерпретацию игрока.

## Словарь сущностей

- `Squad` — группа пользователей.
- `MissionRun` — игровое прохождение.
- `Mission` — сценарий: задачи, конфиг, policy.
- `MissionTask` — задача из пула.
- `MissionTaskAssignment` — включение задачи в миссию.
- `MissionTaskTag` — тег задачи из пула.
- `MissionTaskTagLink` — связь задачи и тега.
- `MissionTaskMetric` — фактическая метрика задачи.
- `MissionAttempt` — конкретное прохождение миссии поверх `MissionRun`.
- `MissionAttemptTaskProgress` — прогресс задачи для прохождения.
- `MissionSubmission` — пользовательские ответы.
- `MissionEvent` — журнал action-фактов.
