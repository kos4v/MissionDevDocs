# План разработки фичи "Миссии"

## Цель

Этот документ хранит только незавершенные задачи по миссиям. Все уже сделанные переименования, JWT-переход на `ActiveMissionRunId`, `Reset/Restore/Permission/CompleteMove` и save/restore-контракты сюда больше не входят.

## Summary

Сейчас у миссий уже есть базовая доменная опора: `Mission`, пул `MissionTask`, назначение задач в миссию, `MissionAttempt`, отдельный `MissionRun` для прохождения и bootstrap первой миссии `GRR_2026`.

Следующий смысловой слой - сделать так, чтобы миссия реально меняла доступность игровых действий через `ActionPolicy`. Для ГРР это особенно важно: нужно разрешить разведочные действия и закрыть то, что не входит в сценарий, например сеть и добычные статусы.

После `ActionPolicy` можно подключать автоматическую фиксацию `MissionEvent` по успешным backend actions и считать progress по первым задачам.

## Что еще осталось

1. Подключить миссии к общему слою `ActionPolicy`: сейсмика, одиночные скважины, запрет сети и добычных статусов.
2. Подключить `ActionPolicy` к общему слою `UiPolicy`.
3. Добавить `MissionEventService` с `RecordAsync` и `RecordUniqueAsync`.
4. Добавить `MissionActionEventMap` и filter, который пишет `MissionEvent` по успешным actions с `[ActionPolicy]`.
5. Добавить события просмотра стартовых скважин.
6. Добавить progress по `START_WELL_ANALYSIS` и `SEISMIC_PROGRAM`.
7. Добавить lifecycle-команды `Submit`, `Review`, `PublishResults`.

## Следующий шаг

После этих задач можно будет пройти первый end-to-end сценарий миссии: назначить попытку, играть в отдельном `MissionRun`, фиксировать события и считать progress.

## Бэклог после MVP

- Вынести `MissionPolicyDefinitions` из hardcoded-каталога в нормальную конфигурацию через админку.
- Добавить хранение mission policy definitions в БД: код миссии, связи с `ActionPolicies`, режимы доступности и audit изменений.
- Обновить сборку `ActionPolicySnapshot`, чтобы она читала mission restrictions из БД, а hardcoded definitions остались только bootstrap/default fallback.
- Уточнить audit-события переходов `MissionAttempt` и формат payload для `MissionReviewed` / `MissionResultsPublished`.
