# Mission Analytics Index

Этот индекс нужен как карта документов по миссионной фиче.

## Актуальные документы

- [planning/mission-development-plan.md](planning/mission-development-plan.md) - общий план и текущая архитектурная рамка;
- [domain/mission-domain-model.md](domain/mission-domain-model.md) - индекс доменной модели;
- [domain/mission-domain-current-state.md](domain/mission-domain-current-state.md) - текущая база `Squad` / `MissionRun`;
- [domain/mission-core-model.md](domain/mission-core-model.md) - `Mission`, `MissionTask`, `MissionAttempt`, `MissionEvent`;
- [domain/mission-task-model.md](domain/mission-task-model.md) - задачи, критерии, метрики и ответы;
- [domain/mission-attempt-lifecycle.md](domain/mission-attempt-lifecycle.md) - назначение mission attempt и lifecycle;
- [domain/mission-event-model.md](domain/mission-event-model.md) - запись и каталог mission-событий;
- [domain/mission-definition-policy.md](domain/mission-definition-policy.md) - bootstrap `GRR_2026`, policy и progress;
- [api/mission-api-contracts.md](api/mission-api-contracts.md) - текущие API-контракты;
- [diagrams/ИКС 2026.drawio](diagrams/ИКС%202026.drawio) - диаграмма;
- [../policy/policy-index.md](../policy/policy-index.md) - независимый слой policy, который используют миссии;
- [../../missions/geological_exploration/description.md](../../missions/geological_exploration/description.md) - описание первой миссии.

## Что здесь важно зафиксировать

- сначала стабилизируем `MissionRun` как игровое состояние;
- миссия опирается на уже существующий X, а не дублирует его;
- активный контекст выбирается через `ActiveMissionRunId`;
- аналитика миссии строится поверх событий, задач и финальной интерпретации.
