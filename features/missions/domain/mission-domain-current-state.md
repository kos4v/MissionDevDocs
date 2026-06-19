# Текущая доменная база миссий

## Текущие сущности

В текущей архитектуре:

- `Squad` - группа пользователей;
- `User.SquadId` - принадлежность пользователя к группе;
- `MissionRun` - игровое прохождение OilCaseX;
- `MissionRun.OwnerSquadId` - группа, которой принадлежит прохождение;
- `ActiveMissionRunId` - JWT claim с выбранным активным прохождением;
- `MissionRunInitialConfig` - стартовые условия прохождения;
- `Purchased*` - игровые сущности, привязанные к `MissionRunId`.

## Squad

`Squad` - текущая настоящая группа пользователей. Это новое имя вместо будущей путаницы с `Team`.

Правила:

- пользователь связан с `Squad` через `User.SquadId`;
- `MissionRun` принадлежит `Squad` через `MissionRun.OwnerSquadId`;
- доступ пользователя к прохождению проверяется через совпадение `User.SquadId` и `MissionRun.OwnerSquadId`;
- `Squad` не хранит ресурсы, карту, скважины или HDM-сессию.

## MissionRun

`MissionRun` - игровое состояние, поверх которого запускается миссия.

В нем остаются:

- ресурсы и текущий шаг;
- дата старта;
- `MissionRunInitialConfigId`;
- `LithologicalModelId`;
- `MissionRunMap`;
- `IPurchased` / `Purchased*`: скважины, сейсмика, ОО, трубы, узлы и другие игровые покупки;
- save/restore/snapshot;
- reset/complete move.

`MissionAttempt` ссылается на `MissionRunId`, но миссионный слой не дублирует игровые данные.

## MissionRunInitialConfig

`MissionRunInitialConfig` задает стартовые условия `MissionRun`.

Для статических данных конфиги разнесены по одному файлу на конфиг:

```text
OilCaseX.Domain/Data/Base/Economic/InitialConfig/MissionRunInitialConfigs/
  Default.json
  October2025.json
  hakasia26.json
  GRR_2026.json
```

Для `GRR_2026` важное правило: `InitialResources.EU` и `InitialResources.WFU` должны быть равны `0`, потому что эти ресурсы считаются из рабочих объектов обустройства. Стартовые мощности миссии обеспечиваются предустановленными ОО: автономными генераторами и жилыми блоками.

## Связи MVP

```mermaid
erDiagram
    Squad ||--o{ User : contains
    Squad ||--o{ MissionRun : owns
    Mission ||--o{ MissionTaskAssignment : contains
    MissionTask ||--o{ MissionTaskAssignment : reused_by
    MissionTask ||--o{ MissionTaskCriterion : checks
    MissionTask ||--o{ MissionTaskMetric : measures
    Mission ||--o{ MissionAttempt : creates
    MissionAttempt ||--o{ MissionAttemptCriterionProgress : tracks
    MissionAttempt ||--o{ MissionSubmission : submits
    MissionAttempt ||--|| MissionRun : runs_in
    MissionAttempt ||--o{ MissionEvent : records
    MissionRun ||--o{ IPurchased : contains
    MissionRunInitialConfig ||--o{ Mission : configures
    MissionRunInitialConfig ||--o{ MissionRun : starts
```
