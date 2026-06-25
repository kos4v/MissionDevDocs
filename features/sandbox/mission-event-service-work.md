# MissionEventService — текущее состояние

## Что реализовано

- `MissionEventService` (`RecordAsync` / `RecordUniqueAsync`) — в DI.
- `MissionEvent.ActionPolicyKey` (переименован из `EventType`).
- `MissionEventActionFilter` — глобальный фильтр, пишет событие после успешного API action:
  1. читает `ActionPolicyAttribute` с endpoint;
  2. проверяет наличие `MissionAttempt` для `MissionRunId`;
  3. читает `EntityActionContext` из `HttpContext.Items` или `MissionActionRecordOptions`;
  4. вызывает `RecordAsync`.
- `EntityActionContext` — пишется контроллером через `Ok<TEntity>(value, entityId)`.
- `MissionActionRecordOptions` — fallback-карта `ActionPolicy → EntityIdSelector`.

## Acceptance criteria (выполнены)

- [x] Сервис зарегистрирован в DI.
- [x] `RecordUniqueAsync` не создаёт дубликаты.
- [x] Ошибка записи логируется и не ломает игровое действие.
- [x] Отсутствие `MissionAttempt` не вызывает ошибку.

## Что осталось

- Вызывать `Decide` из фильтра при прогресс-релевантных ключах (`Boreholes.Research.View`).
- Lifecycle events (`Submit`, `Review`, `PublishResults`) — пишутся из mission-сервисов, не из фильтра.
