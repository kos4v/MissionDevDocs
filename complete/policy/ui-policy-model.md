# UI projection policy

## Назначение

`UiPolicy` - read-only frontend-проекция общего слоя `Policy`.

Она строится из готового `ActionPolicySnapshot`, UI-каталога и UI-only правил.

Миссия не владеет `UiPolicy`. Миссия добавляет ограничения в `ActionPolicy`, а `UiPolicy` отображает эти ограничения для frontend.

## Базовая модель

```csharp
public sealed class UiPolicyResult
{
    public required IReadOnlyDictionary<string, UiPolicyNode> Nodes { get; init; }
}

public sealed class UiPolicyNode
{
    public bool IsVisible { get; init; }
    public bool IsEnabled { get; init; }
    public ActionPolicyReasonCode? ReasonCode { get; init; }
    public string? ReasonText { get; init; }
}
```

Ключи `Nodes` - стабильные идентификаторы UI-элементов. Текущий каталог страниц и ключей фронта лежит в [ui-policy-pages.md](ui-policy-pages.md).

## Правила сборки

`UiPolicy` строится из готового `ActionPolicySnapshot` и UI-каталога.

```csharp
public sealed class ActionPolicySnapshot
{
    public required IReadOnlyDictionary<Type, ActionPolicyDecision> Decisions { get; init; }
}
```

Сборка идет консервативно:

- если хотя бы один required action запрещен, UI-элемент запрещен;
- `IsVisible = false` сильнее, чем `IsEnabled = false`;
- причина запрета берется из `ActionPolicyDecision`;
- отсутствующий ключ по умолчанию считается недоступным, если он не описан в базовом каталоге UI.

## Источники для MVP

`ActionPolicySnapshot` один раз собирается для текущего пользователя и `ActiveMissionRunId`.

| Источник | Что учитывает |
| --- | --- |
| Базовый каталог actions | известные backend-действия |
| `SquadPermission` | `IsDev`, `IsResettable`, доступность reset/restore |
| Активная миссия | mission-specific запреты |
| Статус миссии | запрет write-actions после submit |
| Окружение | dev/prod ограничения |

## Связь с ActionPolicy

`UiPolicy` не должен проверять бизнес-правила самостоятельно. Для действий он использует mapping:

```text
UiPolicyKey -> required ActionPolicyTypes[]
```

В C# реализации `ActionPolicyTypes[]` представлены как `Type[]` из дерева `ActionPolicies`.

Например:

```csharp
UiPolicyKeys.MapNetworkCreatePipe ->
[
    typeof(ActionPolicies.Map.Network.CreatePipe)
]

UiPolicyKeys.EconomyRevenue ->
[
    typeof(ActionPolicies.Economy.Production.View),
    typeof(ActionPolicies.Economy.Injection.View)
]
```

Если required action запрещен, UI node становится disabled или hidden с причиной из `ActionPolicy`.

Режим `hidden` или `disabled` задается в binding-е:

```csharp
public sealed record UiPolicyActionBinding(
    string UiPolicyKey,
    Type[] RequiredActions,
    UiPolicyDenyMode DenyMode
);
```

`ReasonText` формируется из `ActionPolicyReasonCode` через `GetLocalization()`.

## Связь с миссиями

Миссия запрещает action keys, а не UI keys. Например `GRR_2026` запрещает:

- `typeof(ActionPolicies.Map.OOA.Create)`;
- `typeof(ActionPolicies.Map.Network.CreateNode)`;
- `typeof(ActionPolicies.Map.Network.CreatePipe)`;
- `typeof(ActionPolicies.Economy.Production.View)`;
- добычные статусы скважин.

`UiPolicyService` отображает эти запреты через mapping на `map.ooa.create`, `map.network.createPipe`, `economy.revenue` и другие UI-ключи.

## API MVP

```text
GET /Api/V1/UiPolicy
```

Контекст берется из текущего пользователя и `ActiveMissionRunId`.

Пример ответа:

```json
{
  "nodes": {
    "navigation.map": {
      "isVisible": true,
      "isEnabled": true
    },
    "map.network.createPipe": {
      "isVisible": false,
      "isEnabled": false,
      "reasonCode": "MISSION_RESTRICTED",
      "reasonText": "В миссии ГРР строительство трубопроводов недоступно"
    }
  }
}
```

## Важное ограничение

`UiPolicy` не является security boundary.

Она помогает фронту показывать правильный интерфейс, но каждый изменяющий API должен отдельно проверять свои доменные правила.
