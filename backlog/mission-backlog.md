# Mission Backlog

## После MVP

- Вынести `MissionPolicyDefinitions` из hardcoded-каталога в нормальную конфигурацию через админку.
- Добавить хранение mission policy definitions в БД: код миссии, связи с `ActionPolicies`, режимы доступности и audit изменений.
- Обновить сборку `ActionPolicySnapshot`, чтобы она читала mission restrictions из БД, а hardcoded definitions остались только bootstrap/default fallback.
- Уточнить audit-события переходов `MissionAttempt` и формат payload для `MissionReviewed` / `MissionResultsPublished`.
