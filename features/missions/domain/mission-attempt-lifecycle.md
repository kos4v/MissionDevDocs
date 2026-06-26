# Создание и lifecycle MissionAttempt

## Назначение миссии

Администратор назначает миссию команде — система создаёт `MissionRun` и `MissionAttempt`. Каждый attempt получает отдельный `MissionRun`.

## Поток создания

1. Admin выбирает опубликованную `Mission` и `Squad`.
2. Система создаёт `MissionRun` из `Mission.MissionRunInitialConfigId`.
3. Проставляет `MissionRun.OwnerSquadId` и `LithologicalModelId`.
4. Создаёт `MissionAttempt` со статусом `InProgress`.

Текущий код: `MissionAttemptService.CreateAttempt` создаёт `MissionRun` и `MissionAttempt`.

`MissionAttemptTaskProgress` создаётся лениво в `MissionTaskProgressService`, когда пользователь открывает список задач, отправляет форму или запускает ручной пересчёт.

## Lifecycle

```text
NotStarted → InProgress → Submitted → Reviewed → ResultsPublished
```

Терминальные: `Cancelled`, `Blocked`.

| Статус | Смысл |
| --- | --- |
| `NotStarted` | попытка ещё не начата; используется в витрине и сводках |
| `InProgress` | пользователь выполняет миссию |
| `Submitted` | ответы отправлены |
| `Reviewed` | проверка завершена |
| `ResultsPublished` | итог опубликован |
| `Cancelled` / `Blocked` | прохождение прервано |

## Policy после завершения

После `Submitted` / `Reviewed` / `ResultsPublished` — изменения X должны быть запрещены, просмотр страниц остаётся доступным.

Пока lifecycle-команды и блокировки статусов не реализованы полностью: фронтовая страница прогресса уже делает формы read-only для `Submitted`, `Reviewed`, `ResultsPublished`, но backend policy для всех мутаций ещё нужно довести.

## Пользовательский выбор attempt

Пользователь видит назначенные ему попытки через:

```text
GET /Api/V1/MissionSelection/AvailableAttempts
```

Доступ определяется через `User.SquadId` и `MissionRun.OwnerSquadId`. После выбора mission run в JWT появляется `ActiveMissionRunId`.
