# Текущая доменная база миссий

## Сущности

- `Squad` — группа пользователей; `User.SquadId` — принадлежность.
- `MissionRun` — игровое состояние; `MissionRun.OwnerSquadId` — владелец.
- `ActiveMissionRunId` — JWT claim с выбранным прохождением.
- `MissionRunInitialConfig` — стартовые условия прохождения.
- `Purchased*` — игровые сущности, привязанные к `MissionRunId`.

## MissionRunInitialConfig

Конфиги в `OilCaseX.Domain/Data/Base/Economic/InitialConfig/MissionRunInitialConfigs/`.

Для `GRR_2026`: `InitialResources.EU = 0`, `WFU = 0` — мощности берутся из стартовых ОО (автономные генераторы, жилые блоки).

## Связи

```mermaid
erDiagram
    Squad ||--o{ User : contains
    Squad ||--o{ MissionRun : owns
    Mission ||--o{ MissionTaskAssignment : contains
    MissionTask ||--o{ MissionTaskMetric : measures
    MissionTask ||--o{ MissionTaskAssignment : reused_by
    Mission ||--o{ MissionAttempt : creates
    MissionAttempt ||--o{ MissionAttemptTaskProgress : tracks
    MissionAttempt ||--o{ MissionSubmission : submits
    MissionAttempt ||--|| MissionRun : runs_in
    MissionAttempt ||--o{ MissionEvent : records
    MissionRun ||--o{ IPurchased : contains
    MissionRunInitialConfig ||--o{ Mission : configures
    MissionRunInitialConfig ||--o{ MissionRun : starts
```
