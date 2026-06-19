# План реализации Policy

## 1. Domain model

Каталог: `OilCaseX.Domain/Models/Policy`.

Добавить:

- `ActionPolicies`;
- `UiPolicyKeys`;
- `UiPolicyActionMap`;
- `ActionPolicyDecision`;
- `ActionPolicyReasonCode`;
- `UiPolicyDenyMode`;
- `UiPolicyActionBinding`;
- `UiPolicyResult`;
- `UiPolicyNode`.

## 2. Snapshot

Каталог: `OilCaseX.Domain.Services/Policy`.

Добавить:

- `ActionPolicySnapshot`;
- `IActionPolicyAccessor`;
- `ActionPolicyAccessor`;
- `ActionPolicySnapshotBuilder`;
- startup validation для action types и UI mapping.

`ActionPolicyAccessor` должен быть scoped и lazy: snapshot строится при первом обращении в request.

## 3. API enforcement

Каталог: `OilCaseX.Api`.

Добавить:

- `ActionPolicyAttribute`;
- filter, который читает action types из атрибута;
- вызов `IActionPolicyAccessor`;
- `403`, если хотя бы один action запрещен.

Правила:

- если action type не зарегистрирован, это ошибка конфигурации;
- если action type зарегистрирован и запретов нет, action разрешен;
- payload в MVP не учитывается.

## 4. UiPolicy API

Добавить endpoint:

```text
GET /Api/V1/UiPolicy
```

Endpoint возвращает `UiPolicyResult` для текущего пользователя и активного `MissionRun`.

Frontend должен повторно запрашивать endpoint после выбора активного `MissionRun`.

## 5. Mission integration

Миссии не получают отдельный `MissionPolicyService`.

Активный `MissionAttempt` указывает на `Mission`, а `Mission` дает список запрещенных `ActionPolicies`:

```csharp
DeniedActions =
[
    typeof(ActionPolicies.Map.Network.CreatePipe),
    typeof(ActionPolicies.Map.Network.CreateNode),
    typeof(ActionPolicies.Map.OOA.Create)
];
```

`ActionPolicySnapshotBuilder` применяет эти запреты, если есть активный `MissionAttempt`.

## 6. Первые подключения

Подключить policy к минимальному набору действий:

- reset / restore `MissionRun`;
- создание ОО;
- создание узлов и трубопроводов сети;
- просмотр экономических экранов добычи и закачки;
- dev-only действия.

После этого расширять каталог по контроллерам и страницам.

## 7. Mission event integration

`ActionPolicyAttribute` также используется миссиями как разметка backend-действий.

Сам `ActionPolicyAttribute` не должен знать про `MissionEvent`. Связь хранится отдельно в mission-слое:

```text
ActionPolicy type -> MissionEventType + RecordMode
```

После успешного выполнения API action mission event filter читает action policy types endpoint-а и пишет `MissionEvent` только для тех types, которые есть в `MissionActionEventMap`.
