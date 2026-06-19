# Mission bootstrap, policy и progress

## Bootstrap-конфиг миссии

На MVP миссия `GRR_2026` может создаваться из hardcoded bootstrap-конфига или seed-данных. После создания основным источником становится EF-сущность `Mission`.

```csharp
public sealed class MissionBootstrapDefinition
{
    public required string Code { get; init; }
    public required string Title { get; init; }
    public required string MissionRunInitialConfigName { get; init; }
    public int LithologicalModelId { get; init; }
    public EnumMissionResultVisibilityMode ResultVisibilityMode { get; init; }
    public required IReadOnlyCollection<Type> DeniedActions { get; init; }
    public required IReadOnlyList<MissionTaskDefinition> TaskPool { get; init; }
    public required IReadOnlyList<MissionTaskAssignmentDefinition> TaskAssignments { get; init; }
}
```

Для первой миссии:

```text
Code = GRR_2026
MissionRunInitialConfigName = GRR_2026
ResultVisibilityMode = AfterManualPublish
```

Bootstrap нужен только для первичного наполнения. `MissionTask` хранит общий пул задач, `MissionTaskAssignment` хранит состав конкретной миссии, а `MissionAttempt` - состояние конкретного прохождения.

## MissionAttemptService

Сервис текущего прохождения миссии.

Ответственность:

- получить `ActiveMissionRunId`;
- найти активный `MissionAttempt` по `MissionRunId`;
- вернуть `null`, если это обычная песочница;
- бросить понятную ошибку, если действие требует активной миссии;
- загрузить `Mission`, `MissionTaskAssignment` и `MissionTask` для активного прохождения;
- проверить, что миссия не в закрытом статусе перед изменением игрового состояния.

Ориентировочный интерфейс:

```csharp
public interface IMissionAttemptService
{
    MissionAttempt? GetCurrent(int missionRunId);
    MissionAttempt RequireCurrent(int missionRunId);
    Mission? GetMission(int missionRunId);
    Mission RequireMission(int missionRunId);
}
```

## ActionPolicy restrictions

Миссия не получает отдельный `MissionPolicyService`. Она добавляет ограничения в общий слой `ActionPolicy`.

`ActionPolicy` - это backend-источник истины для разрешения или запрета действий. `UiPolicy` использует решения `ActionPolicy`, чтобы скрывать или блокировать элементы интерфейса.

Для `GRR_2026` первые правила:

| Блок | Правило |
| --- | --- |
| Сеть | создание труб и узлов запрещено |
| ОО | строительство новых объектов обустройства запрещено, стартовые ОО уже есть в конфиге |
| Сейсмика | можно заказать 4-8 профилей, минимум 2 Север-Юг и 2 Запад-Восток для прогресса |
| Бурение | только одиночные разведочные скважины |
| Добычные статусы | добыча, нагнетание и промышленная эксплуатация запрещены |
| Экономика добычи | показатели разработки и добычи скрыты/заблокированы |
| Reviewed / ResultsPublished | изменение X запрещено, просмотр страниц остается доступным |

Точки интеграции:

| Действие | Где проверять |
| --- | --- |
| Покупка сейсмики | сервис покупки сейсмики |
| Создание скважины | сервисы бурения и кустов |
| Изменение статуса скважины | сервис статусов скважин |
| Покупка исследований | сервис исследований |
| Строительство ОО | `PurchasedOOAService` |
| Узлы и трубы | `PurchasedNodeService`, `PurchasedPipeService` |
| Завершение хода | complete move / calculation session flow |

## Интеграция с Policy

`Policy` не является частью миссий. Это отдельный слой доступности backend-действий и интерфейса.

Миссия должна отдавать список запрещенных action policy types. На первом этапе используем hardcoded `MissionPolicyDefinitions`. Позже это нужно вынести в админку и БД.

Применять ограничения нужно через активный `MissionAttempt -> Mission`.

- `typeof(ActionPolicies.Map.OOA.Create)`;
- `typeof(ActionPolicies.Map.Network.CreateNode)`;
- `typeof(ActionPolicies.Map.Network.CreatePipe)`;
- `typeof(ActionPolicies.Economy.Production.View)`;
- добычные статусы скважин.

Итоговый `UiPolicyResult` собирает общий `UiPolicyService`, объединяя миссионные ограничения с правами пользователя, `SquadPermission`, окружением и состоянием прохождения.

## MissionProgress

Progress для MVP можно считать без отдельной таблицы результатов. Он собирается на лету из `MissionEvent` и `Purchased*`.

Первые задачи ГРР:

| Код | Источник данных | Что считать |
| --- | --- | --- |
| `START_WELL_ANALYSIS` | `MissionEvent.StartBoreholeViewed` | просмотрено 10 стартовых скважин |
| `SEISMIC_PROGRAM` | `PurchasedSeismic` и/или `MissionEvent.SeismicPurchased` | количество профилей и направления |
| `EXPLORATION_DRILLING` | `PurchasedBorehole` | количество новых одиночных разведочных скважин |
| `RESEARCH_PROGRAM` | `PurchasedLogName`, керн, ГДИ | полнота исследований по новым скважинам |
| `PRELIMINARY_RESERVES` | `MissionSubmission.AnswerJson` | отправлены интерпретация и запасы |

`MissionTaskCriterion` задает подпункты проверки внутри задачи из пула. Например, сейсмика разбивается на minimum count, maximum count, Север-Юг и Запад-Восток.

`MissionTaskAssignment` задает, какие задачи входят в `GRR_2026`, в каком порядке они отображаются, обязательны ли они и какой максимальный балл дают в этой миссии.

`MissionSubmission` нужен там, где ответ игрока нельзя восстановить из X: классификация стартовых скважин, интервалы, контур, контакты, подсчетные параметры и запасы.

## Целевая модель после MVP

После проверки `GRR_2026` можно расширять постоянный домен:

- `MissionAssignment`;
- `MissionQuestion`;
- `MissionAnswerDraft`;
- `MissionReferenceModel`;
- `MissionEvaluationResult`;
- `MissionTaskResult`.

Эти сущности не нужны для первого скелета. Их стоит добавлять после того, как станет ясно, что `Mission + MissionTaskAssignment + MissionTask + MissionAttempt + Policy + Event` хорошо ложатся на текущий X.
