# API-контракты миссий

## Назначение

Этот документ фиксирует минимальные request/response контракты для mission runtime и для постоянного домена после его ввода.

Цель:

- убрать догадки между backend и frontend;
- отделить MVP runtime API от будущей полной CRUD-модели;
- зафиксировать payload'ы до начала реализации.

## Player API

### Правило выбора Current

Для этапов runtime-first действует простое правило:

- у одного игрового состояния X (`TeamId` в текущем X) может быть только один активный `MissionContext`;
- `GET /Api/V1/Missions/Current` определяется только по текущему `TeamId` из пользовательского контекста;
- если у пользователя есть несколько назначенных миссий, одновременно активной считается только та, для которой уже поднято отдельное игровое состояние X;
- полноценный выбор между несколькими миссиями переносится на этап после ввода `PlayerTeam` / `MissionRun` и отдельного механизма переключения.

### `GET /Api/V1/Missions/Current`

Возвращает текущий mission-контекст для активного игрового состояния.

В runtime-first API поле `teamId` означает текущее игровое состояние X. После рефактора доменной модели это поле должно маппиться в `MissionRunId`.

```json
{
  "missionCode": "GRR_2026",
  "status": "InProgress",
  "teamId": 12345,
  "resultVisibilityMode": "AfterManualPublish",
  "startedAtUtc": "2026-06-16T10:15:00Z"
}
```

### `GET /Api/V1/Missions/Current/UiPolicy`

```json
{
  "missionCode": "GRR_2026",
  "attemptStatus": "InProgress",
  "tabs": {
    "main": true,
    "map": true,
    "drilling": true,
    "results": true,
    "economics": true,
    "economics.costs": true,
    "economics.indicators": false,
    "economics.production": false,
    "monitoring": true,
    "finishTurn": true,
    "statistics": false
  },
  "tools": {
    "missionProgress": true,
    "missionFinish": true
  }
}
```

### `GET /Api/V1/Missions/Current/Progress`

```json
{
  "missionCode": "GRR_2026",
  "status": "InProgress",
  "tasks": [
    {
      "code": "SEISMIC_PROGRAM",
      "title": "Провести программу сейсмики",
      "status": "InProgress",
      "metrics": {
        "totalProfiles": 4,
        "snProfiles": 2,
        "weProfiles": 2,
        "maxProfiles": 8
      }
    }
  ],
  "updatedAtUtc": "2026-06-16T10:40:00Z"
}
```

### `GET /Api/V1/Missions/Current/Form`

```json
{
  "missionCode": "GRR_2026",
  "status": "InProgress",
  "questions": [
    {
      "code": "RESERVES_OOIP",
      "prompt": "Укажите предварительную оценку OOIP",
      "answerType": "Numeric",
      "required": true,
      "unit": "t"
    },
    {
      "code": "CHOOSE_DEPOSIT_CONTOUR",
      "prompt": "Выберите контур залежи",
      "answerType": "MapContourChoice",
      "required": true,
      "options": ["A", "B", "C", "D"]
    }
  ],
  "draft": {
    "answers": []
  }
}
```

### `PUT /Api/V1/Missions/Current/Form/Draft`

Request:

```json
{
  "answers": [
    {
      "questionCode": "RESERVES_OOIP",
      "value": 12450000
    },
    {
      "questionCode": "CHOOSE_DEPOSIT_CONTOUR",
      "value": "B"
    }
  ]
}
```

Response:

```json
{
  "saved": true,
  "savedAtUtc": "2026-06-16T11:02:00Z"
}
```

На runtime-first этапах draft может храниться внутри `MissionContext` или в отдельной runtime-таблице. После ввода постоянной БД draft должен быть перенесен в `MissionAnswerDraft`.

### `POST /Api/V1/Missions/Current/Submit`

Request:

```json
{
  "answers": [
    {
      "questionCode": "RESERVES_OOIP",
      "value": 12450000
    },
    {
      "questionCode": "CHOOSE_DEPOSIT_CONTOUR",
      "value": "B"
    },
    {
      "questionCode": "EXPLAIN_DECISION",
      "value": "Контур выбран по совокупности скважин и сейсмики."
    }
  ]
}
```

Response:

```json
{
  "status": "OnReview",
  "submittedAtUtc": "2026-06-16T11:05:00Z",
  "message": "Ожидайте результат проверки от экспертной комиссии"
}
```

## Admin API

### Runtime-first MVP

Пока нет полной CRUD-модели миссий, достаточно ограниченного admin API.

#### `POST /Api/V1/Admin/Missions/Runtime/Start`

Request:

```json
{
  "missionCode": "GRR_2026",
  "teamId": 12345,
  "runtimeMode": "TeamInitialConfig",
  "teamInitialConfigId": 77
}
```

Response:

```json
{
  "missionCode": "GRR_2026",
  "status": "InProgress",
  "teamId": 12345
}
```

### После ввода полной БД домена

#### `POST /Api/V1/Admin/Missions`

```json
{
  "code": "GRR_2026",
  "title": "ГРР",
  "missionKind": "Exploration",
  "teamInitialConfigId": 77,
  "resultVisibilityMode": "AfterManualPublish"
}
```

#### `POST /Api/V1/Admin/Missions/{missionId}/Assign`

```json
{
  "teamId": 501,
  "attemptLimit": 3
}
```

#### `GET /Api/V1/Admin/Missions/Attempts`

```json
{
  "items": [
    {
      "attemptId": 901,
      "missionCode": "GRR_2026",
      "status": "OnReview",
      "teamId": 12345,
      "startedAtUtc": "2026-06-16T10:15:00Z",
      "submittedAtUtc": "2026-06-16T11:05:00Z"
    }
  ]
}
```

#### `GET /Api/V1/Admin/Missions/Attempts/{attemptId}`

```json
{
  "attemptId": 901,
  "missionCode": "GRR_2026",
  "status": "OnReview",
  "answers": [
    {
      "questionCode": "RESERVES_OOIP",
      "value": 12450000,
      "autoScore": 0.9,
      "autoComment": "Ошибка в допустимом диапазоне"
    }
  ],
  "evaluation": {
    "totalAutoScore": 78,
    "taskResults": [
      {
        "taskCode": "SEISMIC_PROGRAM",
        "status": "Completed",
        "score": 18,
        "metrics": {
          "totalProfiles": 5
        }
      }
    ]
  }
}
```

#### `POST /Api/V1/Admin/Missions/Attempts/{attemptId}/Review`

Request:

```json
{
  "decision": "AcceptedWithNotes",
  "taskReviews": [
    {
      "taskCode": "PRELIMINARY_RESERVES",
      "expertScore": 14,
      "comment": "Нужно уточнить ВНК на восточном крыле."
    }
  ]
}
```

Response:

```json
{
  "status": "Reviewed",
  "reviewedAtUtc": "2026-06-16T12:00:00Z"
}
```

#### `POST /Api/V1/Admin/Missions/Attempts/{attemptId}/PublishResults`

Response:

```json
{
  "status": "ResultsPublished",
  "publishedAtUtc": "2026-06-16T12:05:00Z"
}
```

## Ошибки API

Минимальные коды ошибок, которые должны быть единообразны:

| Код | Когда возвращать |
| --- | --- |
| `MISSION_NOT_ACTIVE` | mission-контекст не найден |
| `MISSION_ACTION_FORBIDDEN` | действие запрещено policy |
| `MISSION_INVALID_STATUS` | вызов не соответствует текущему статусу |
| `MISSION_REQUIRED_ANSWERS_MISSING` | форма отправлена не полностью |
| `MISSION_REVIEW_ALREADY_FINISHED` | попытка уже проверена |
| `MISSION_RESULTS_ALREADY_PUBLISHED` | результаты уже опубликованы |

## Что нельзя оставлять неявным

До начала реализации должны быть дополнительно согласованы:

1. Какие поля обязательны в player payload'ах.
2. Нужна ли отдельная ручка `GET /Api/V1/Missions`.
3. Какой отдельный endpoint переключения активной миссии вводится после этапа `PlayerTeam` / `MissionRun`.
4. Какие коды ошибок становятся пользовательскими текстами, а какие остаются техническими.
