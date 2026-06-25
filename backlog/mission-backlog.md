# Mission Backlog

## После MVP

- Референсные значения ГДМ в БД + админка (контур, контакты OWC/GOC, запасы OOIP/OGIP, классификация стартовых скважин).
- Убрать legacy `PolicyDefinitions`, когда миссии полностью живут в БД.
- Audit изменений `PolicySet` и защита от удаления используемых наборов.
- Lifecycle events для переходов `MissionAttempt` (`Submit`, `Review`, `PublishResults`, `Cancel`, `Block`).
- Миграция БД: `MergeMissionTaskCriterionIntoTask` (применить когда сервер доступен).
- Целевые сущности: `MissionQuestion`, `MissionAnswerDraft`, `MissionReferenceModel`, `MissionEvaluationResult`, `MissionTaskResult`.
