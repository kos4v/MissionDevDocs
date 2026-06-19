# План разработки фичи "Миссии"

## Цель

Этот документ хранит только незавершенные задачи по миссиям. Все уже сделанные переименования, JWT-переход на `ActiveMissionRunId`, `Reset/Restore/Permission/CompleteMove` и save/restore-контракты сюда больше не входят.

## Что еще осталось

1. Добавить `Mission`, `MissionTask`, `MissionTaskCriterion`, `MissionTaskMetric`, `MissionAttempt`, `MissionAttemptCriterionProgress`, `MissionSubmission` и `MissionEvent` в доменную модель.
2. Добавить назначение миссии админом и создание `MissionAttempt`.
3. Добавить `MissionAttemptService`.
4. Добавить bootstrap/seed `Mission` для `GRR_2026`.
5. Подключить миссии к общему слою `ActionPolicy`: сейсмика, одиночные скважины, запрет сети и добычных статусов.
6. Подключить `ActionPolicy` к общему слою `UiPolicy`.
7. Добавить `MissionEventService` с `RecordAsync` и `RecordUniqueAsync`.
8. Добавить события просмотра стартовых скважин.
9. Добавить progress по `START_WELL_ANALYSIS` и `SEISMIC_PROGRAM`.

## Следующий шаг

После этих задач уже можно будет увидеть живой скелет миссии, не заходя в тяжелую часть финальной проверки.

## Бэклог после MVP

- Вынести `MissionPolicyDefinitions` из hardcoded-каталога в нормальную конфигурацию через админку.
- Добавить хранение mission policy definitions в БД: код миссии, связи с `ActionPolicies`, режимы доступности и audit изменений.
- Обновить сборку `ActionPolicySnapshot`, чтобы она читала mission restrictions из БД, а hardcoded definitions остались только bootstrap/default fallback.
- Уточнить audit-события переходов `MissionAttempt` и формат payload для `MissionReviewed` / `MissionResultsPublished`.
