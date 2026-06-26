# API страницы прогресса и витрины миссий

## Progress page

`OilCaseX.Front/src/modules/MissionProgress/ui/MissionProgressPage.vue` использует агрегированный endpoint:

```http
GET /Api/V1/MissionTask/Progress
```

Остальные endpoints задач:

```http
GET  /Api/V1/MissionTask
GET  /Api/V1/MissionTask/{code}/Form
POST /Api/V1/MissionTask/{code}/Submit
POST /Api/V1/MissionTask/Recalculate
POST /Api/V1/MissionTask/{code}/Recalculate
```

Ответ progress page:

```ts
interface IMissionProgressPage {
  attempt: IMissionAttemptSummary;
  totalScore: number;
  maxScore: number;
  requiredPassed: number;
  requiredTotal: number;
  tasks: IMissionTaskProgressItem[];
}

interface IMissionTaskProgressItem {
  code: string;
  title: string;
  description?: string | null;
  kind: string;
  groupName: string;
  tags: IMissionTaskTag[];
  status: string;
  score?: number | null;
  maxScore: number;
  sortOrder: number;
  isRequired: boolean;
  calculatedAtUtc?: string | null;
  hasForm: boolean;
}

interface IMissionTaskTag {
  id: number;
  code: string;
  title: string;
}
```

## Mission selection

Страница выбора миссии использует:

```http
GET  /Api/V1/MissionSelection/AvailableAttempts
POST /Api/V1/SelectMissionRun/{missionRunId}
```

Доступ определяется по `User.SquadId` и `MissionRun.OwnerSquadId`.

## Mock showcase

Для нового пользовательского дизайна карточек миссий добавлены временные browser endpoints без подключения доменных сервисов:

```http
GET  /Views/Browser/Missions/Showcase
GET  /Views/Browser/Missions/Showcase/{missionId}
POST /Views/Browser/Missions/Showcase/{missionId}/Attempts
POST /Views/Browser/Missions/Showcase/Attempts/{attemptId}/Select
```

Контракт:

- `MissionListItemResult`: `id`, `code`, `title`, `description`, `lockReason`, `progress`;
- `MissionDetailResult` наследует list item и добавляет `scenario`, `goal`, `tasks`, `attempts`;
- `progress` — массив `MissionAttemptStatusCountResult`, статус локализуется через `GetLocalization`;
- `MissionAttemptResult` отдаёт `startedAtUtc`, а не порядковый номер.

Текущие endpoints моковые и размечены `SkipActionPolicy`; доменные сервисы к ним ещё не подключены.
