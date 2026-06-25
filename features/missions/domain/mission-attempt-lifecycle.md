# Создание и lifecycle MissionAttempt

## Назначение миссии

Администратор назначает миссию команде — система создаёт `MissionRun` и `MissionAttempt`. Каждый attempt получает отдельный `MissionRun`.

## Поток создания

1. Admin выбирает опубликованную `Mission` и `Squad`.
2. Система создаёт `MissionRun` из `Mission.MissionRunInitialConfigId`.
3. Проставляет `MissionRun.OwnerSquadId` и `LithologicalModelId`.
4. Создаёт `MissionAttempt` со статусом `InProgress`.

Текущий код: `MissionAttemptService.CreateAttempt` создаёт `MissionRun` и `MissionAttempt`, но пока не создаёт `MissionAttemptTaskProgress` для задач миссии. Это следующий обязательный шаг перед полноценным расчётом прогресса.

## Lifecycle

```text
InProgress → Submitted → Reviewed → ResultsPublished
```

Терминальные: `Cancelled`, `Blocked`.

| Статус | Смысл |
| --- | --- |
| `InProgress` | пользователь выполняет миссию |
| `Submitted` | ответы отправлены |
| `Reviewed` | проверка завершена |
| `ResultsPublished` | итог опубликован |
| `Cancelled` / `Blocked` | прохождение прервано |

## Policy после завершения

После `Reviewed` / `ResultsPublished` — все изменения X запрещены, просмотр страниц остаётся доступным.

## Пользовательский выбор attempt

Пользователь видит назначенные ему попытки через:

```text
GET /Api/V1/MissionSelection/AvailableAttempts
```

Доступ определяется через `User.SquadId` и `MissionRun.OwnerSquadId`. После выбора mission run в JWT появляется `ActiveMissionRunId`.
