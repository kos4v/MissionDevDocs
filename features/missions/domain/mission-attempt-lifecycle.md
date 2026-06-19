# Создание и lifecycle MissionAttempt

## Назначение миссии

`MissionAttempt` назначает администратор. Пользователь может иметь сколько угодно назначенных прохождений и свободно переключаться между ними через выбор активного `MissionRun`.

Ограничение `ActiveMissionRunId` остается только текущим выбором пользователя, а не признаком единственной доступной миссии.

## Поток создания attempt

1. Admin выбирает опубликованную `Mission`.
2. Admin выбирает `Squad` или пользователя, которому нужно назначить миссию.
3. Система создает новый `MissionRun` из `Mission.MissionRunInitialConfigId`.
4. Система проставляет `MissionRun.OwnerSquadId` и `MissionRun.LithologicalModelId`.
5. Система создает `MissionAttempt` со статусом `InProgress`.
6. Система связывает `MissionAttempt` с `Mission` и созданным `MissionRun`.
7. Пользователь видит новый attempt в списке доступных прохождений.
8. При выборе attempt пользователь получает новый `ActiveMissionRunId`.

Каждый `MissionAttempt` получает отдельный `MissionRun`. Один `MissionRun` не переиспользуется между несколькими attempt.

## Переключение между attempt

Переключение не меняет сам `MissionAttempt`. Оно только меняет активный `MissionRun` пользователя.

Проверки доступа:

- пользователь должен входить в `Squad`, которому принадлежит `MissionRun`;
- `MissionAttempt.MissionRunId` должен совпадать с выбранным `MissionRun`;
- закрытые attempt можно открывать для просмотра, если это разрешено policy.

## Lifecycle

```text
InProgress -> Submitted -> Reviewed -> ResultsPublished
```

Дополнительные терминальные статусы:

- `Cancelled`;
- `Blocked`.

## Статусы

| Статус | Смысл |
| --- | --- |
| `InProgress` | пользователь выполняет миссию |
| `Submitted` | пользователь отправил ответы |
| `Reviewed` | проверка завершена, но итог еще не опубликован |
| `ResultsPublished` | итог опубликован пользователю |
| `Cancelled` | прохождение отменено |
| `Blocked` | прохождение заблокировано администратором или системой |

## Policy после review

Для `Reviewed` и `ResultsPublished` нужны отдельные `ActionPolicy` restrictions.

Правило:

- изменение X недоступно;
- просмотр страниц и результатов остается доступным;
- действия навигации, открытия карт, чтения результатов, просмотра скважин, сейсмики, затрат и итогов не блокируются.

Ориентировочные policy groups:

| Policy | Что запрещает |
| --- | --- |
| `MissionAttempt.Reviewed.MutateX` | любые изменения X после проверки |
| `MissionAttempt.ResultsPublished.MutateX` | любые изменения X после публикации результатов |

Эти groups должны запрещать create/update/delete actions для `Purchased*`, complete move, reset, restore и другие операции, меняющие игровое состояние.

## События переходов

События нужны для audit и восстановления истории прохождения. Используем явные event types, по одному событию на важный переход.

| EventType | Когда писать |
| --- | --- |
| `MissionAttemptCreated` | admin назначил миссию и система создала attempt |
| `MissionAttemptSelected` | пользователь выбрал attempt как активный |
| `MissionSubmitted` | пользователь отправил ответы |
| `MissionReviewed` | проверка завершена |
| `MissionResultsPublished` | результаты опубликованы пользователю |
| `MissionCancelled` | attempt отменен |
| `MissionBlocked` | attempt заблокирован |

Явные события проще читать, фильтровать и использовать в аналитике. Общий механизм записи описан в [mission-event-model.md](mission-event-model.md).
