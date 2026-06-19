# ActionPolicyDecision

## ActionPolicyDecision

`ActionPolicyDecision` - результат проверки одного backend action для текущего request.

```csharp
public sealed class ActionPolicyDecision
{
    public required Type ActionType { get; init; }
    public required bool IsAllowed { get; init; }
    public ActionPolicyReasonCode? ReasonCode { get; init; }
    public string? Source { get; init; }
}
```

Правила:

- `IsAllowed = true` - action можно выполнять;
- `IsAllowed = false` - API должен вернуть запрет, а `UiPolicy` должен скрыть или отключить связанный UI;
- `ReasonCode` - enum со стабильным кодом для frontend и логов;
- `ReasonText` не хранится в decision, а получается через `ReasonCode.GetLocalization()`;
- `Source` - источник запрета: mission code, environment, permission, catalog.

## ReasonCode

Стартовый набор:

| Code | Когда использовать |
| --- | --- |
| `ActionUnknown` | action type не зарегистрирован |
| `MissionRestricted` | действие запрещено активной миссией |
| `MissionLocked` | миссия отправлена или завершена, изменения закрыты |
| `NoMissionRunAccess` | пользователь не имеет доступа к `MissionRun` |
| `NoPermission` | не хватает permission-флага |
| `DevOnly` | действие доступно только в dev-режиме |
| `ProductionRestricted` | действие запрещено в production |

В C# эти значения хранятся в `ActionPolicyReasonCode`, а frontend получает строковый код и локализованный текст из `GetLocalization()`.

```csharp
public enum ActionPolicyReasonCode
{
    ActionUnknown,
    MissionRestricted,
    MissionLocked,
    NoMissionRunAccess,
    NoPermission,
    DevOnly,
    ProductionRestricted
}
```

## UI deny mode

`Hidden` или `Disabled` задается не в `ActionPolicyDecision`, а в UI binding-е.

`ActionPolicyDecision` отвечает только на вопрос: можно ли выполнить backend action.

`UiPolicyActionBinding` отвечает на вопрос: как запрет этого action должен выглядеть в интерфейсе для конкретного UI-элемента.

```csharp
public sealed record UiPolicyActionBinding(
    string UiPolicyKey,
    Type[] RequiredActions,
    UiPolicyDenyMode DenyMode
);

public enum UiPolicyDenyMode
{
    Hidden,
    Disabled
}
```

Дефолт:

- navigation/pages/tabs - `Hidden`, если раздел не должен быть виден в сценарии;
- action buttons - `Disabled` с reason, если пользователю полезно понять, почему действие недоступно;
- dev/admin-only элементы - `Hidden` для обычного пользователя;
- временно недоступные действия - `Disabled`.

Пример:

```csharp
new UiPolicyActionBinding(
    UiPolicyKeys.NavigationStatistic,
    [typeof(ActionPolicies.Statistic.View)],
    UiPolicyDenyMode.Hidden
);

new UiPolicyActionBinding(
    UiPolicyKeys.MapNetworkCreatePipe,
    [typeof(ActionPolicies.Map.Network.CreatePipe)],
    UiPolicyDenyMode.Disabled
);
```
