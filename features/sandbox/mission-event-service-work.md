# MissionEventService: описание работ

## Контекст

`MissionEvent` фиксирует выполненные actions активной `MissionAttempt`.

Архитектурное решение: не вводим отдельный доменный `EventType`. Для событий миссии считаем:

```text
MissionEvent == выполненный ActionPolicy
```

У события может быть payload, ссылка на сущность и режим уникальности, но идентичность события берется из `ActionPolicy` key.

`PolicySet` для `GRR_2026` уже создан и применен к миссии. End-to-end проверку влияния `PolicySet` на `ActionPolicySnapshot` и `UiPolicy` выполняет другой разработчик. Этот документ описывает следующий независимый слой: запись выполненных actions.

## Цель

Добавить сервис, через который backend сможет фиксировать actions активной `MissionAttempt`:

- обычные audit-actions пишутся каждый раз;
- progress-actions с уникальностью пишутся один раз на сущность;
- успешные API actions автоматически пишутся через существующую разметку `[ActionPolicy]`.

Lifecycle actions миссии в MVP не фиксируем. В mission-сервисы пока не добавляем запись events.

## MVP API сервиса

Статус: базовый сервис добавлен в `OilCaseX.Domain.Services/Missions/MissionEventService.cs`.

Сервис живет в mission/domain-services слое:

```csharp
public sealed class MissionEventService
{
    Task<MissionEvent> RecordAsync(MissionEventCreateArgs args, CancellationToken cancellationToken = default);
    Task<MissionEvent?> RecordUniqueAsync(MissionEventCreateArgs args, CancellationToken cancellationToken = default);
}
```

`RecordAsync` всегда создает новую запись.

`RecordUniqueAsync` создает запись только если для текущего attempt еще нет события с тем же ключом, иначе возвращает `null`:

```text
MissionAttemptId + ActionPolicyKey + EntityType + EntityId
```

## MissionEventCreateArgs

Минимальный контракт:

```csharp
public sealed class MissionEventCreateArgs
{
    public int MissionAttemptId { get; init; }
    public int MissionRunId { get; init; }
    public string? UserId { get; init; }
    public required string ActionPolicyKey { get; init; }
    public string? EntityType { get; init; }
    public string? EntityId { get; init; }
    public string PayloadJson { get; init; } = "{}";
}
```

Payload должен быть маленьким и audit-friendly. Большие ответы игрока хранятся не в событиях, а в отдельных submission-моделях.

`MissionEvent.EventType` переименован в `MissionEvent.ActionPolicyKey`; миграция `RenameMissionEventTypeToActionPolicyKey` сохраняет существующие данные через `RenameColumn`.

## Автоматическая запись после ActionPolicy

Статус: базовый `MissionEventActionFilter` добавлен в `OilCaseX.Api/Auth` и зарегистрирован глобально для MVC controllers.

Для игровых действий не нужен отдельный event map вида `ActionPolicy -> EventType`.

Filter должен работать после успешного выполнения action:

1. Прочитать `ActionPolicyAttribute` с endpoint metadata.
2. Проверить, есть ли активная `MissionAttempt` для текущего `MissionRun`.
3. Для каждого action type получить стабильный `ActionPolicyKey` из `ActionPolicyCatalog`.
4. Построить `MissionEventCreateArgs`.
5. Вызвать `RecordAsync` или `RecordUniqueAsync`.

Если action запрещен policy-фильтром, событие не пишется.

Если активной `MissionAttempt` нет, событие не пишется.

Ошибка записи action-based события не должна ломать игровое действие; ее нужно логировать.

## Где фиксировать event

На текущем этапе events фиксируются только для API actions.

Обычные игровые действия фиксируются отдельным ASP.NET filter после успешного выполнения action с `[ActionPolicy]`.

Поток:

```text
HTTP request
-> ActionPolicy filter проверил, что action разрешен
-> controller/service выполнил игровое действие
-> mission event filter увидел успешный результат
-> mission event filter записал MissionEvent с ActionPolicyKey
```

Этот filter не должен быть частью `ActionPolicyAttribute`. `ActionPolicyAttribute` отвечает за permission boundary, а mission event filter отвечает за audit/progress запись выполненного action.

Ожидаемое место в коде:

```text
OilCaseX.Api/Auth
```

или отдельная папка:

```text
OilCaseX.Api/Filters
```

Текущее имя:

```csharp
public sealed class MissionEventActionFilter : IAsyncActionFilter
```

Filter уже делает базовую action-based запись:

- читает endpoint metadata и находит `ActionPolicyAttribute`;
- берет action types из атрибута;
- получает `ActionPolicyKey` через `ActionPolicyCatalog`;
- определяет текущий `MissionRunId`;
- находит активную `MissionAttempt` для этого `MissionRunId`;
- вызывает `MissionEventService.RecordAsync`.

Если action завершился ошибкой или вернул неуспешный HTTP result, событие не пишется.

Ограничение текущего шага: filter пишет только API actions и пока не применяет `MissionActionRecordOptions`, поэтому `EntityType`, `EntityId`, payload и unique-режим будут добавлены отдельным слоем.

Mission-сервисы пока не пишут `MissionEvent`. Actions вроде `MissionAttempt.Created`, `MissionAttempt.Submit`, `MissionAttempt.Review`, `MissionAttempt.PublishResults` остаются за пределами этого этапа.

## Специальные view/progress actions

Если progress связан с просмотром или открытием экрана, предпочтительно тоже заводить `ActionPolicy` key и писать через filter.

Например:

```text
Results.StartBorehole.View
MissionAttempt.FinalForm.Open
```

Если endpoint уже существует, его нужно пометить `[ActionPolicy(...)]`. Если view-action не является permission boundary, key все равно можно добавить в `ActionPolicies` как стабильный identifier для mission history.

## Record options

Отдельный `MissionActionEventMap` не нужен. Но для записи все равно могут понадобиться настройки по action key:

- писать всегда или уникально;
- как достать `EntityType` и `EntityId`;
- нужен ли payload.

Это не каталог новых событий, а настройки записи action history.

Пример:

```csharp
public static class MissionActionRecordOptions
{
    public static readonly IReadOnlyDictionary<Type, MissionActionRecordOption> Options =
        new Dictionary<Type, MissionActionRecordOption>
        {
            [typeof(ActionPolicies.Results.StartBorehole.View)] = new(
                RecordMode: MissionEventRecordMode.RecordUnique,
                EntityType: "StartBorehole"),

            [typeof(ActionPolicies.Map.Seismic.Create)] = new(
                RecordMode: MissionEventRecordMode.Record),
        };
}
```

Если action отсутствует в options, MVP может:

- либо писать его через `RecordAsync` без entity;
- либо не писать автоматически.

Рекомендация для первого шага: писать только actions из options, чтобы не получить шумный audit.

## Action keys для первых событий

| ActionPolicyKey | Режим | Источник |
| --- | --- | --- |
| `Results.StartBorehole.View` | `RecordUniqueAsync` | пользователь открыл стартовую скважину |
| `Map.Seismic.Create` | `RecordAsync` | `[ActionPolicy(typeof(ActionPolicies.Map.Seismic.Create))]` |
| `Boreholes.Create` | `RecordAsync` | `[ActionPolicy(typeof(ActionPolicies.Boreholes.Create))]` |
| `Boreholes.Research.Purchase` | `RecordAsync` | покупка исследований скважины |
| `MissionAttempt.FinalForm.Open` | `RecordUniqueAsync` | пользователь открыл финальную форму |

Если для view/progress actions еще нет ключей в `ActionPolicies`, их нужно добавить в каталог. Даже если они не используются как строгий permission boundary, они становятся стабильными action identifiers для mission history.

## ActionPolicy coverage перед MissionEvent

Coverage по игровым actions перед `MissionEvent` выполнен.

Закрыты `[ActionPolicy]`:

- игровые API V1 для сейсмики, одиночных скважин, исследований, сети, ООА, production info и mission-run actions;
- legacy `Views/Browser/*` endpoints для экономики, статистики, результатов, карты, бурения, исследований, GTM и end-turn views;
- view endpoints, которые раньше могли обходить UI policy прямым вызовом.

Осознанные исключения текущего pass:

- anonymous restore и test/debug debit helpers;
- static info endpoints вроде hints и OOA model;
- admin/static-config endpoints, которые живут в admin permission model, а не в игровом `ActionPolicy`.

Следующий шаг - использовать эту разметку как источник `ActionPolicyKey` для action-event filter.

## Acceptance criteria

- [x] `MissionEventService` зарегистрирован в DI.
- [x] `MissionEvent` хранит `ActionPolicyKey`, а не отдельный `EventType`.
- [x] `RecordUniqueAsync` не создает дубликаты для одного `MissionAttemptId + ActionPolicyKey + EntityType + EntityId`.
- [x] Action-based filter пишет события только после успешного API action.
- [x] Отсутствие активной `MissionAttempt` не вызывает ошибку.
- [x] Ошибка записи action-based события логируется и не ломает обычный игровой action.
- Mission-сервисы не пишут events в рамках этого этапа.
- Для `GRR_2026` можно получить progress по первым задачам на базе action keys.
