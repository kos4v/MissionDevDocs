# Backlog

- Референсные значения ГДМ в БД + админка (контур, контакты OWC/GOC, запасы OOIP/OGIP, классификация стартовых скважин).
- Убрать legacy `PolicyDefinitions`, когда миссии полностью живут в БД.
- Audit изменений `PolicySet` и защита от удаления используемых наборов.
- Lifecycle events для переходов `MissionAttempt` (`Submit`, `Review`, `PublishResults`, `Cancel`, `Block`).
- DEMO seed: `MissionRunInitialConfig`, `Mission`, task assignments, groups, tags, `PolicySet`.
- GRR seed: `Mission`, task assignments, groups, tags, `PolicySet` на `GRR_2026`.
- Entity context для mission events: `Map.Seismic.Create`, `Boreholes.Research.View`, остальные count-based действия.
- Автопересчёт задач после записи `MissionEvent`.
- Целевые сущности: `MissionQuestion`, `MissionAnswerDraft`, `MissionReferenceModel`, `MissionEvaluationResult`, `MissionTaskResult`.
