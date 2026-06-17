# Как миссии работают с текущим OilCaseX

## Общая схема

Текущий OilCaseX уже умеет выполнять игровые действия: создать команду, выдать стартовые условия, купить сейсмику, пробурить скважину, назначить исследования, завершать ходы, смотреть результаты и экономику. Миссия должна использовать эти возможности, а не дублировать их.

Базовый поток:

1. Админ готовит начальные условия через существующий `TeamInitialConfig` или через шаблонную команду.
2. Админ создает `Mission` и выбирает начальные условия, литологическую модель, ограничения и задачи.
3. Админ назначает миссию игроку или команде.
4. Игрок нажимает "Начать прохождение".
5. Система создает `MissionAttempt` и отдельную `Team` X для этой попытки.
6. Игрок работает в привычном X: карта, бурение, сейсмика, исследования, результаты.
7. `MissionPolicyService` ограничивает недоступные действия.
8. `MissionEventService` пишет события, нужные для проверки.
9. Игрок завершает миссию и отправляет финальную форму.
10. `MissionEvaluator` считает автоматические метрики.
11. Эксперт проверяет ответы и публикует итоги.

## Точка интеграции 1. Начальные условия

В X уже есть `TeamInitialConfig`, где лежат:

- стартовая дата;
- стартовые ресурсы;
- размер карты;
- флаг `EnableNetwork`;
- стартовые объекты;
- стартовые скважины с ГИС, керном и ГДИ.

Для миссии ГРР можно сделать отдельный конфиг:

```json
{
  "Name": "GRR_2026",
  "StartDate": "2026-01-01",
  "EnableNetwork": false,
  "InitialResources": {
    "OC": 0,
    "TU": 1095,
    "EU": 500,
    "WFU": 150
  },
  "StartObjects": [
    {
      "ObjectName": "ExitPoint",
      "X": 250,
      "Y": 1,
      "Z": 125
    },
    {
      "ObjectName": "AutonomousGenerator",
      "X": 245,
      "Y": 10,
      "Z": 125
    },
    {
      "ObjectName": "LivingQuarterModule",
      "X": 255,
      "Y": 10,
      "Z": 125
    }
  ],
  "StartBoreholes": [
    {
      "Id": 1,
      "CellX": 290,
      "CellY": 306,
      "CellZ": 2711,
      "Nickname": "E01",
      "Gis": ["GR", "ILD", "NGR", "DT"],
      "Core": ["LITH_CORE", "SW_CORE", "PORO_CORE", "PERM_CORE"],
      "Gdi": [
        {
          "Name": "DST",
          "From": 2355,
          "To": 2378
        }
      ]
    }
  ]
}
```

Это ложится на текущий механизм `TeamManagerService.InitTeam`: он создает `Team`, карту, стартовые объекты, стартовые скважины и переводит стартовые скважины в ликвидированное состояние. Для ГРР это даже полезно: стартовые скважины доступны для просмотра, но не должны уходить в добычу или нагнетание.

## Точка интеграции 2. Старт попытки через шаблонную команду

Есть два рабочих режима.

### Режим A. Старт из TeamInitialConfig

Подходит, если стартовое состояние можно полностью описать JSON-конфигом:

```text
Mission.TeamInitialConfigId -> TeamManagerService.CreateTeam -> MissionAttempt.MissionRunId
```

Плюсы:

- проще миграции;
- понятный JSON;
- удобно версионировать стартовые условия.

Минусы:

- сложно подготовить нестандартное состояние, которое не поддерживает `TeamInitialConfig`.

### Режим B. Старт из шаблонной команды

Подходит, если админ хочет заранее в X "натыкать" нужное состояние: объекты, исследования, будущие записи, пользовательские данные.

```text
Mission.TemplateTeamId -> TeamSnapshotService.CreateTeamFromTemplateAsync -> MissionAttempt.MissionRunId
```

Плюсы:

- используется уже существующий `TeamSnapshotService`;
- можно стартовать из любой подготовленной песочницы;
- меньше специальных полей в `TeamInitialConfig`.

Минусы:

- нужен порядок работы с шаблонными командами;
- надо следить, чтобы шаблон не был случайно изменен.

Для ГРР лучше начать с режима A, а режим B оставить как расширение для сложных миссий.

## Точка интеграции 3. Ограничения действий

Сейчас игровые действия проходят через существующие сервисы:

- сейсмика: `PurchasedSeismicService.PurchaseSeismic`;
- бурение: `BoreholeDevelopmentService.PurchaseBorehole`;
- исследования: `BoreholeResearchService.PurchaseLogName`;
- керн: `BoreholeDevelopmentService.SetCoreSelection`;
- перфорация и ГТМ: `DrillingService.PurchasePerforation`, `DrillingService.PurchasedInterventions`;
- объекты обустройства: `PurchasedOOAService.PurchaseObjectOfArrangement`;
- узлы: `PurchasedNodeService.PurchaseNode`;
- трубы: `PurchasedPipeService.PurchasePipe`;
- статусы скважин: `BoreholeDevelopmentService.ChangeStatus` и `ChangeBoreholeStatus`;
- параметры эксплуатации: `ChangeBHP`, `ChangeChokeBean`, `ChangeInjectivity`.

Чтобы миссия была честной, ограничения должны проверяться на backend. Скрыть кнопку на фронте полезно, но недостаточно.

Пример интеграции:

```csharp
public IActionResult PurchaseSeismic([FromBody] PurchasedSeismicArgs args)
{
    missionPolicy.EnsureAllowed(
        teamId: TeamId,
        action: "Purchased.Seismic.Create",
        payload: args);

    var purchaseSeismicId = sService.PurchaseSeismic(UserId, args);

    missionEvents.Record(
        teamId: TeamId,
        userId: UserId,
        eventType: "SeismicPurchased",
        entityType: "PurchasedSeismic",
        entityId: purchaseSeismicId.ToString(),
        payload: args);

    return Ok(purchaseSeismicId);
}
```

Проверку можно поставить на уровне контроллеров или на уровне доменных сервисов. Лучше на уровне сервисов, потому что так запрет нельзя обойти другим API. Но для MVP можно начать с контроллеров, если нужно быстрее получить демонстрационный результат.

## Пример. Ограничения ГРР

### Сейсмика

Правило:

- можно заказать от 4 до 8 профилей;
- минимум 2 Север-Юг;
- минимум 2 Запад-Восток;
- нельзя заказать один и тот же профиль дважды.

Что уже делает X:

- не дает купить дубль по `Line + Direction`;
- хранит все покупки в `PurchasedSeismic`.

Что добавляет миссия:

- проверяет максимум 8 при покупке;
- на экране прогресса считает минимум по направлениям;
- при финальной проверке считает покрытие перспективной зоны по правилу проверки.

### Бурение

Правило:

- минимум 2 новые разведочные скважины;
- только одиночные скважины;
- профиль и конструкция обязательны;
- хотя бы одна скважина должна попасть в продуктивную или краевую зону.

Что уже делает X:

- создает кустовую площадку и скважину;
- хранит траекторию в `TrajectoryPoint`;
- хранит конструкцию в `PurchasedInterval`;
- хранит историю статусов в `BoreholeHistoryRecord`.

Что добавляет миссия:

- запрещает кусты больше 1 скважины;
- считает новые скважины отдельно от стартовых;
- сравнивает координаты новых скважин с ожидаемым контуром по правилу проверки;
- проверяет, что скважина прошла до исследования или заморозки.

### Исследования

Правило:

- для каждой новой скважины нужен полный комплекс ГИС;
- нужен минимум один интервал керна;
- нужен ГДИ или испытание в открытом стволе;
- для продуктивной скважины нужно испытание продуктивного интервала.

Что уже делает X:

- хранит купленные исследования в `PurchasedLogName`;
- хранит отбор керна на скважине через `CoreSelectionStartMd` и `CoreSelectionEndMd`;
- хранит перфорации и интервальные исследования через `PurchasedPerforation` и `PurchasedIntervention`.

Что добавляет миссия:

- знает список обязательных исследований для конкретной миссии;
- отличает стартовые скважины от новых;
- проверяет полноту комплекса по каждой новой скважине;
- считает избыточные и пропущенные исследования.

Временное решение для MVP:

- если в текущем X нет отдельного инструмента испытания интервала, миссия принимает технический прокси через `PurchasedPerforation` / `PurchasedIntervention`, явно помеченный как сценарий испытания;
- evaluator `RESEARCH_PROGRAM` должен считать и прямой путь, и этот прокси;
- это решение нужно реализовать до финальной автопроверки, иначе `RESEARCH_PROGRAM` остается непроверяемой задачей.

### Отключение инфраструктуры

Правило:

- новые АГЗУ, ВРБ, УПСВ/УПН/УПВ, генераторы и жилые блоки запрещены;
- нефтепроводы, газопроводы, водоводы и узлы запрещены;
- стартовые служебные объекты можно оставить доступными для просмотра.

Что уже делает X:

- имеет список объектов, доступных к строительству;
- имеет флаг `TeamInitialConfig.EnableNetwork`, который влияет на расчетную модель сети;
- имеет сервисы покупки объектов, узлов и труб.

Что добавляет миссия:

- запрещает `Purchased.ObjectOfArrangement.Create`;
- запрещает `Purchased.Network.Node.Create`;
- запрещает `Purchased.Network.Pipe.Create`;
- скрывает соответствующие инструменты на карте.

## Точка интеграции 4. Видимость UI

Фронту нужен единый endpoint, который скажет, какие вкладки и инструменты доступны в текущей попытке:

```http
GET /Api/V1/Missions/Current/UiPolicy
```

Пример ответа:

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
    "missionFinish": true,
    "leaderboard": false
  }
}
```

Правило преобразования:

- `allow` в `FunctionalRestrictionSet.policy.tabs` превращается в `true`;
- `deny` превращается в `false`;
- отсутствующий ключ трактуется как `false`;
- агрегированный `economics` вычисляется из дочерних `economics.*`: если хотя бы один дочерний ключ доступен, родительский раздел считается доступным.

Важно: UI-policy не является источником безопасности. Это только подсказка фронту. Настоящие запреты живут в `MissionPolicyService`.

## Точка интеграции 5. Прогресс задач

Endpoint:

```http
GET /Api/V1/Missions/Current/Progress
```

Пример ответа для ГРР:

```json
{
  "missionCode": "GRR_2026",
  "attemptStatus": "InProgress",
  "tasks": [
    {
      "code": "START_WELL_ANALYSIS",
      "title": "Проанализировать стартовый фонд разведочных скважин",
      "status": "InProgress",
      "metrics": {
        "viewedStartBoreholes": 7,
        "totalStartBoreholes": 10,
        "classifiedStartBoreholes": 5
      }
    },
    {
      "code": "SEISMIC_PROGRAM",
      "title": "Провести рациональную программу сейсмики",
      "status": "Completed",
      "metrics": {
        "totalProfiles": 4,
        "snProfiles": 2,
        "weProfiles": 2,
        "maxProfiles": 8
      }
    }
  ]
}
```

Часть метрик можно получить из текущих таблиц X:

- количество профилей - `PurchasedSeismic`;
- количество новых скважин - `PurchasedBorehole`;
- исследования - `PurchasedLogName`;
- керн - поля отбора керна на скважине;
- затраты - существующая экономика и `TeamBudget`.

Часть метрик требует `MissionEvent`:

- просмотр стартовых скважин;
- просмотр сейсмического изображения;
- открытие финальной формы;
- факт выбора варианта контура до отправки формы.

## Точка интеграции 6. Финальная форма интерпретации

Для ГРР финальная форма должна собирать не только текст, а структурированные ответы.

Пример вопросов:

```json
[
  {
    "code": "CLASSIFY_START_WELLS",
    "answerType": "Table",
    "columns": [
      "wellName",
      "class",
      "topMd",
      "bottomMd",
      "comment"
    ]
  },
  {
    "code": "CHOOSE_DEPOSIT_CONTOUR",
    "answerType": "MapContourChoice",
    "options": ["A", "B", "C", "D"]
  },
  {
    "code": "RESERVES_OOIP",
    "answerType": "Numeric",
    "unit": "t",
    "tolerancePercent": 30
  },
  {
    "code": "EXPLAIN_DECISION",
    "answerType": "Text",
    "requiresExpertReview": true
  }
]
```

Отправка формы:

```http
POST /Api/V1/Missions/Current/Submit
```

После отправки:

- `MissionAttempt.Status = OnReview`;
- игровые действия можно заблокировать;
- автоматическая проверка считает предварительные метрики;
- игрок видит сообщение "Ожидайте результат проверки от экспертной комиссии".

## Точка интеграции 7. Автоматическая проверка

Проверка читает три источника:

1. Текущее состояние X: `Team`, `Purchased*`, бюджеты, статусы.
2. `MissionEvent`: просмотры, открытия, действия, не видимые в финальном состоянии.
3. `MissionAnswer`: финальная интерпретация игрока.

Пример проверки задачи сейсмики:

```csharp
var profiles = context.PurchasedSeismic
    .Where(x => x.TeamId == attempt.TeamId)
    .ToArray();

var sn = profiles.Count(x => x.Direction == EnumSeismicDirection.SN);
var we = profiles.Count(x => x.Direction == EnumSeismicDirection.WE);

var completed =
    profiles.Length >= 4 &&
    profiles.Length <= 8 &&
    sn >= 2 &&
    we >= 2;
```

Пример проверки ответа по запасам:

```csharp
var userOoip = answer.GetNumeric("RESERVES_OOIP");
var expectedOoip = question.GetExpectedNumeric("RESERVES_OOIP");
var errorPercent = Math.Abs(userOoip - expectedOoip) / expectedOoip * 100;
var completed = errorPercent <= 30;
```

## Точка интеграции 8. Экспертная проверка

Эксперт в админке должен видеть:

- список попыток в статусе `OnReview`;
- ответы игрока;
- автоматические метрики;
- сравнение с ожидаемыми значениями;
- поля комментариев;
- итоговое решение комиссии.

Endpoint-скетч:

```http
GET  /Api/V1/Admin/Missions/Attempts?status=OnReview
GET  /Api/V1/Admin/Missions/Attempts/{attemptId}
POST /Api/V1/Admin/Missions/Attempts/{attemptId}/Review
POST /Api/V1/Admin/Missions/Attempts/{attemptId}/PublishResults
```

После публикации:

- `MissionAttempt.Status = ResultsPublished`;
- игроку открывается экран итогов;
- если включен режим показа "после проверки эксперта", результаты становятся доступны только здесь.

## Точка интеграции 9. Экран итогов

Экран итогов миссии ГРР собирается из:

- `MissionEvaluationResult`;
- `MissionTaskResult`;
- `MissionAnswer`;
- экспертных комментариев;
- сохраненных ожидаемых значений и правил проверки;
- текущих данных X.

Пример структуры:

```json
{
  "decision": "AcceptedWithNotes",
  "totalScore": 78,
  "tasks": [
    {
      "code": "SEISMIC_PROGRAM",
      "score": 18,
      "maxScore": 20,
      "metrics": {
        "totalProfiles": 5,
        "coveragePercent": 72
      }
    }
  ],
  "commissionComment": "Материалы приняты с замечаниями: требуется уточнить ВНК и контур на восточном крыле.",
  "expectedComparison": {
    "ooipErrorPercent": 24,
    "areaErrorPercent": 18,
    "extraAreaPercent": 9,
    "missedAreaPercent": 12
  }
}
```

## Как это выглядит для игрока в текущем X

### Старт

Игрок логинится как обычно. Если у него есть активная миссия, frontend получает `UiPolicy` и показывает:

- обычную карту;
- обычное бурение;
- обычные результаты;
- новую панель "Миссия";
- скрытую статистику;
- экономику только в части затрат.

### В процессе

Игрок заказывает сейсмику через текущий экран карты. X покупает `PurchasedSeismic`, а миссия пишет событие и обновляет прогресс.

Игрок ставит разведочную скважину через текущие сценарии бурения. X создает `PurchasedWellpad` и `PurchasedBorehole`, а миссия проверяет, что куст одиночный и что лимиты не нарушены.

Игрок назначает ГИС, керн и ГДИ через текущие экраны исследований. X создает `PurchasedLogName` и связанные сущности, а миссия проверяет полноту комплекса.

### Завершение

Игрок нажимает "Завершить миссию". Вместо обычного финала система открывает финальную форму интерпретации. После отправки X можно оставить доступным только на чтение до решения эксперта.

### Итоги

После проверки экспертной комиссией игрок видит экран итогов. Это уже не просто экономика X, а разбор качества геологоразведочного решения.

## Ограничения текущей архитектуры

1. Сейчас пользователь жестко связан с `TeamId` в токене. Для сценария "один аккаунт - несколько миссий" нужен механизм выбора активной команды или отдельная таблица членства `UserTeam`.
2. Не все критерии можно восстановить из текущего состояния. Например, "просмотрено 10/10 стартовых скважин" требует журнала событий.
3. Фронтовая блокировка вкладок должна быть продублирована backend-проверками.
4. Инструмент контура залежи лучше внедрять поэтапно: сначала выбор из вариантов, потом рисование полигона.
5. Нужно отдельно решить поведение стартовых генераторов и жилых блоков: можно ли их демонтировать или они должны быть read-only.
