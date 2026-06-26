# ТЗ: страница прогресса миссии в OilCaseX.Front

## Цель

Сделать пользовательскую страницу, на которой участники активной миссии видят состав задач, текущий прогресс, формы для заполнения task-level ответов и могут вручную обновить расчёт прогресса.

Страница работает с выбранным `MissionRun` из JWT. Выбор mission run уже выполняется на странице `OilCaseX.Front/src/modules/Missions/ui/MissionsPage.vue`.

## Место в интерфейсе

Страница должна быть доступна после выбора миссии.

Реализованный вариант MVP:

- использовать существующий таб `Задачи` на главном экране;
- внутри таба показывать прогресс активного `MissionAttempt`;
- если активного attempt нет, показывать пустое состояние с переходом на страницу выбора миссии.

Страница не должна заменять текущие рабочие экраны карты, экономики, сети и прочих инструментов. Она является обзором и точкой входа в задачи.

## Пользовательский сценарий

1. Пользователь выбирает миссию на странице выбора mission run.
2. Front получает JWT с `MissionRunId`.
3. Пользователь открывает таб `Задачи`.
4. Страница загружает список задач активного attempt.
5. Пользователь видит:
   - общий статус attempt;
   - суммарный прогресс;
   - список задач;
   - статус, баллы и описание каждой задачи;
   - доступные формы для задач, требующих ответа.
6. Пользователь заполняет форму задачи и отправляет ответ.
7. Front обновляет прогресс задачи.
8. Пользователь может вручную запустить пересчёт прогресса.

## Данные на странице

### Header

Показывать:

- название миссии;
- код миссии;
- название текущего `MissionRun`;
- статус attempt;
- дату старта;
- суммарный score: `получено / максимум`;
- количество выполненных обязательных задач.

### Список задач

Для каждой задачи показывать:

- `code`;
- `title`;
- `description`;
- `kind`;
- `status`;
- `score`;
- `maxScore`;
- признак `isRequired`;
- дату последнего расчёта `calculatedAtUtc`;
- короткий reason или value summary, если backend его отдаёт.

Сортировка: сначала `SortOrder`, затем `Title`.

### Карточка задачи

Карточка должна иметь состояния:

- `NotStarted`;
- `InProgress`;
- `Passed`;
- `Failed`;
- `NotApplicable`.

Для required задач нужен явный визуальный маркер, но без перегруза интерфейса.

## Формы задач

Форма отображается только для задач, которые backend считает submittable.

MVP-логика:

- `GET /Api/V1/MissionTask/{code}/Form` возвращает описание формы;
- Front рендерит универсальную форму по этому описанию;
- `POST /Api/V1/MissionTask/{code}/Submit` отправляет плоский JSON: `field.key -> value`;
- после успешного submit Front обновляет список задач или вызывает пересчёт конкретной задачи.

Если форма недоступна:

- для action-based задач показывать подсказку, что задача выполняется через действия в системе;
- для disabled/hidden задач ориентироваться на `Policy`.

## Обновление прогресса

Нужны два действия:

- обновить всё: `POST /Api/V1/MissionTask/Recalculate`;
- обновить одну задачу: `POST /Api/V1/MissionTask/{code}/Recalculate`.

После пересчёта Front должен заново загрузить список задач.

Кнопки пересчёта:

- глобальная кнопка в header страницы;
- локальная кнопка в карточке задачи.

На время пересчёта блокировать только соответствующую кнопку, не всю страницу.

## API, который нужен Front

Текущий backend уже имеет:

- `GET /Api/V1/MissionTask`;
- `GET /Api/V1/MissionTask/{code}/Form`;
- `POST /Api/V1/MissionTask/{code}/Submit`;
- `POST /Api/V1/MissionTask/Recalculate`;
- `POST /Api/V1/MissionTask/{code}/Recalculate`.

Для удобной страницы прогресса добавлен агрегированный endpoint:

```http
GET /Api/V1/MissionTask/Progress
```

Ответ MVP:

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
  status: string;
  score?: number | null;
  maxScore: number;
  sortOrder: number;
  isRequired: boolean;
  calculatedAtUtc?: string | null;
  hasForm: boolean;
}
```

Страница `OilCaseX.Front/src/modules/MissionProgress/ui/MissionProgressPage.vue` использует именно агрегированный endpoint.

## Policy

Страница должна учитывать `Policy`:

- если action задачи запрещён, форма не отправляется;
- если UI key скрыт, элемент не отображается;
- если UI key disabled, элемент виден, но disabled с reason.

Изменение объектов на карте и в рабочих инструментах управляется action policy существующих ручек. Страница прогресса только отображает последствия этих действий.

## Ошибки и пустые состояния

Нужны состояния:

- загрузка;
- нет активной миссии;
- mission attempt найден, но задач нет;
- ошибка загрузки;
- ошибка submit;
- ошибка пересчёта;
- задача уже недоступна из-за статуса attempt.

Для `Reviewed` и `ResultsPublished` формы должны быть read-only, изменение данных недоступно.

## Ограничения MVP

- Не делать редактор `EvaluationRuleJson` во Front.
- Не делать финальную отправку всей миссии, пока не утверждён сценарий `MissionSubmission`.
- Не делать сложный конструктор форм: достаточно поддержать поля, которые реально нужны текущим задачам ГРР.
- Не дублировать админские функции управления составом задач.

## План реализации

1. [x] Добавить frontend types для progress page.
2. [x] Добавить `missionTaskApi`.
3. [x] Добавить страницу `MissionProgressPage` в таб `Задачи`.
4. [x] Добавить список задач.
5. [x] Добавить универсальную форму для `singleChoice` и `decimal`.
6. [x] Подключить submit и recalculate.
7. [ ] Подключить policy states к отдельным UI key.
8. [ ] Проверить сценарий ГРР на реальных данных: seismic program, viewed wells, new borehole research, well classification.
