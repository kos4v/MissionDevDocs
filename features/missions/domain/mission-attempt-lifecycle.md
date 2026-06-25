# Создание и lifecycle MissionAttempt

## Назначение миссии

Администратор назначает миссию команде — система создаёт `MissionRun` и `MissionAttempt`. Каждый attempt получает отдельный `MissionRun`.

## Поток создания

1. Admin выбирает опубликованную `Mission` и `Squad`.
2. Система создаёт `MissionRun` из `Mission.MissionRunInitialConfigId`.
3. Проставляет `MissionRun.OwnerSquadId` и `LithologicalModelId`.
4. Создаёт `MissionAttempt` со статусом `InProgress`.
5. Вызывает `InitTaskProgress` для каждой задачи, сохраняет `MissionAttemptTaskProgress`.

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
