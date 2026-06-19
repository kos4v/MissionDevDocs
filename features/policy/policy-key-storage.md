# Каталог ключей policy

## Назначение

В policy есть два разных типа ключей:

- `ActionPolicy` type - backend-действие, которое можно разрешить или запретить;
- `UiPolicyKey` - элемент интерфейса, который можно показать, скрыть, включить или отключить.

Между ними хранится mapping:

```text
UiPolicyKey -> required ActionPolicyTypes[]
```

В MVP `ActionPolicyTypes[]` хранится как `Type[]` из дерева `ActionPolicies`.

## ActionPolicies

Backend-действия описываются C# marker types.

Пример атрибута:

```csharp
[ActionPolicy(typeof(ActionPolicies.Map.Network.CreatePipe))]
public Task<IActionResult> CreatePipe(...)
```

Каталог хранится в `OilCaseX.Domain/Models/Policy`:

```csharp
public static class ActionPolicies
{
    public static class Map
    {
        public static class Network
        {
            public sealed class View;
            public sealed class CreatePipe;
            public sealed class CreateNode;
        }
    }
}
```

Полное имя строится из вложенных типов:

```text
ActionPolicies.Map.Network.CreatePipe -> Map.Network.CreatePipe
```

Правила:

- public marker type должен быть вложен в `ActionPolicies`;
- marker type не содержит состояние;
- один marker type соответствует одному backend action;
- переименование marker type считается изменением policy key;
- удаление marker type требует обновить API attributes, mission definitions и UI mapping.

## UiPolicyKeys

UI keys остаются строковыми константами, потому что это контракт с frontend.

```csharp
public static class UiPolicyKeys
{
    public const string MapNetworkCreatePipe = "map.network.createPipe";
}
```

Правила:

- key пишется в lower camel case с точками;
- key описывает UI-элемент, а не backend action;
- key не переименовывается без миграции frontend;
- текущий каталог страниц и ключей описан в [ui-policy-pages.md](ui-policy-pages.md).

## UiPolicyActionMap

Mapping хранится в C# каталоге.

```csharp
public static class UiPolicyActionMap
{
    public static readonly IReadOnlyDictionary<string, Type[]> Map = new Dictionary<string, Type[]>
    {
        [UiPolicyKeys.MapNetworkCreatePipe] =
        [
            typeof(ActionPolicies.Map.Network.CreatePipe)
        ]
    };
}
```

Если UI key требует несколько actions, элемент доступен только когда разрешены все required actions.

## Mission restrictions

Mission-specific restrictions привязаны к `Mission` и хранятся как список `Type` из каталога `ActionPolicies`. Для первого `GRR_2026` список может приходить из bootstrap-конфига.

```csharp
public sealed class MissionPolicyBinding
{
    public int MissionId { get; init; }
    public required IReadOnlyCollection<Type> DeniedActions { get; init; }
}
```

Миссия запрещает backend actions, а не UI keys. UI получает эффект через `UiPolicyActionMap`.

## Валидация при старте

Приложение должно проверить:

- каждый `Type` из API attributes зарегистрирован в `ActionPolicies`;
- каждый `Type` из `UiPolicyActionMap` зарегистрирован в `ActionPolicies`;
- каждый `Type` из mission restrictions зарегистрирован в `ActionPolicies`;
- каждый `UiPolicyKey` из `UiPolicyActionMap` есть в `UiPolicyKeys`;
- нет дублей UI keys;
- нет пустых `RequiredActions`.
