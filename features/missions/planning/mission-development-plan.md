# План разработки фичи "Миссии"

## Цель

Этот документ хранит только незавершенные задачи по миссиям. Все уже сделанные переименования, JWT-переход на `ActiveMissionRunId`, `Reset/Restore/Permission/CompleteMove` и save/restore-контракты сюда больше не входят.

## Summary

Сейчас у миссий уже есть базовая доменная опора: `Mission`, пул `MissionTask`, назначение задач в миссию, `MissionAttempt`, отдельный `MissionRun` для прохождения и bootstrap первой миссии `GRR_2026`.

Админка уже получила первый рабочий слой управления миссиями:

- `Mission runs` объединяет назначение миссий командам и список назначенных прохождений;
- `Миссии` позволяет создавать и редактировать миссии;
- `Policy` позволяет создавать и редактировать самостоятельные `PolicySet`;
- готовый `PolicySet` применяется к миссии через `Mission.PolicySetId`.

`ActionPolicySnapshotBuilder` уже умеет читать ограничения из `Mission -> PolicySet`. Для `GRR_2026` уже добавлен `PolicySet` и применен к миссии. Если у миссии `PolicySet` не задан, остается legacy fallback через `PolicyDefinitions` по initial config.

End-to-end влияние `PolicySet` на `ActionPolicySnapshot` и `UiPolicy` будет проверено позже: задача передана другому разработчику. Следующий смысловой слой для этого потока - подключить автоматическую фиксацию `MissionEvent` по успешным backend actions и считать progress по первым задачам.

Полный проход по игровым контроллерам для `ActionPolicy` выполнен: закрыты API V1 и legacy `Views/Browser/*` endpoints для экономики, статистики, результатов, карты, сейсмики, одиночных скважин, исследований, сети, добычных статусов, GTM и end-turn views. Служебные/dev/static-info endpoints вроде anonymous restore, test debit helpers, hints и static model info не включались в этот pass.

## Что еще осталось

1. Проверить end-to-end влияние `PolicySet` на `ActionPolicySnapshot` и `UiPolicy` для `GRR_2026` (передано другому разработчику).
2. Добавить `MissionEventService` с `RecordAsync` и `RecordUniqueAsync`.
3. Добавить action-event filter, который пишет `MissionEvent` по успешным actions с `[ActionPolicy]`; `MissionEvent` хранит `ActionPolicyKey`, отдельный `EventType` не вводим.
4. Добавить события просмотра стартовых скважин.
5. Добавить progress по `START_WELL_ANALYSIS` и `SEISMIC_PROGRAM`.
6. Добавить lifecycle-команды `Submit`, `Review`, `PublishResults`.
7. Добавить редактор задач, критериев и метрик миссии в админке.
8. Добавить проверки целостности миссии перед публикацией.

## Следующий шаг

Ближайший шаг в этом потоке - подготовить `MissionEventService` и event-filter поверх `[ActionPolicy]`. На текущем этапе events фиксируем только для успешных API actions; запись lifecycle events из mission-сервисов откладываем.

## Бэклог после MVP

- Убрать legacy `PolicyDefinitions`, когда `GRR_2026` и следующие миссии будут полностью жить в БД.
- Добавить audit изменений `PolicySet` и назначений `PolicySet` на миссии.
- Запретить удаление или опасное изменение `PolicySet`, если он используется опубликованными миссиями.
- Уточнить audit-события переходов `MissionAttempt` и формат payload для `MissionReviewed` / `MissionResultsPublished`.
