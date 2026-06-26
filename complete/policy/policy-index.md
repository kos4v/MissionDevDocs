# Policy

`Policy` - общий слой управления доступностью действий и интерфейса.

Фича не является частью миссий. Миссии только добавляют свои ограничения в общий механизм, а тот уже используется API и frontend.

## Документы

| Документ | Назначение |
| --- | --- |
| [policy-key-storage.md](policy-key-storage.md) | каталог action policy types, UI keys и mapping |
| [action-policy-decision-model.md](action-policy-decision-model.md) | формат решения, reason codes и UI deny mode |
| [action-policy-snapshot-dependencies.md](action-policy-snapshot-dependencies.md) | данные, от которых зависит snapshot |
| [ui-policy-model.md](ui-policy-model.md) | frontend-проекция policy |
| [ui-policy-pages.md](ui-policy-pages.md) | текущие страницы `OilCaseX.Front` и UI policy keys |
| [policy-implementation-plan.md](policy-implementation-plan.md) | порядок разработки |

## Слои

### ActionPolicy

`ActionPolicy` - backend-источник истины.

Он отвечает на вопрос: можно ли текущему пользователю выполнить конкретное backend-действие.

API использует `ActionPolicy` через атрибут:

```csharp
[HttpPost("CreatePipe")]
[ActionPolicy(typeof(ActionPolicies.Map.Network.CreatePipe))]
public Task<IActionResult> CreatePipe(...)
```

Если action запрещен, API возвращает `403`.

### UiPolicy

`UiPolicy` - read-only проекция для frontend.

Она отвечает на вопрос: какие элементы интерфейса показать, скрыть или отключить для текущего пользователя и активного `MissionRun`.

`UiPolicy` не является security boundary. Прямой API-вызов все равно проверяется через `ActionPolicy` и доменные сервисы.

## Основной поток

1. Backend собирает `ActionPolicySnapshot` один раз на request через scoped lazy accessor.
2. API action проверяет свои `ActionPolicies` через `ActionPolicyAttribute`.
3. `UiPolicyService` строит `UiPolicyResult` из snapshot и mapping `UiPolicyKey -> required ActionPolicyTypes[]`.
4. Frontend запрашивает `GET /Api/V1/UiPolicy`.
5. После выбора активного `MissionRun` frontend повторно запрашивает `UiPolicy`.

## Решения MVP

- Action keys хранятся как C# marker types в дереве `ActionPolicies`.
- UI keys хранятся как C# string constants в `UiPolicyKeys`.
- Связь UI и backend-действий хранится в C# mapping `UiPolicyActionMap`.
- Action не зависит от payload.
- Если action type не зарегистрирован, это ошибка конфигурации.
- Если action зарегистрирован и ограничений нет, он разрешен.
- `ActionPolicyReasonCode` - enum.
- `ReasonText` формируется через `ReasonCode.GetLocalization()`.
- `Hidden` / `Disabled` задается в `UiPolicyActionBinding`.
- Debug-поля в ответе `UiPolicy` нет.

