# Зависимости ActionPolicySnapshot

`ActionPolicySnapshot` строится для текущего request, пользователя и активного `MissionRun`.

Он не хранит бизнес-сущности как источник истины навсегда. Он делает read-only снимок факторов, которые влияют на доступность backend-действий.

## Основной контекст

| Зависимость | Откуда брать | Зачем нужна |
| --- | --- | --- |
| `UserId` | `HttpContext.User` | определить текущего пользователя |
| `UserRoles` | claims / ASP.NET Identity | запретить admin/expert/dev действия обычному игроку |
| `ActiveMissionRunId` | JWT claim | понять активное прохождение |
| `EnvironmentName` | `IHostEnvironment` | закрыть dev-only действия в production |

## Пользователь и Squad

| Зависимость | Откуда брать | Зачем нужна |
| --- | --- | --- |
| `User.SquadId` | `OilCaseXContext.Users` | проверить доступ к активному `MissionRun` |
| `SquadPermission` | `OilCaseXContext.SquadPermissions` | получить флаги доступа для squad |
| `MissionRun.OwnerSquadId` | `OilCaseXContext.MissionRuns` | связать прохождение с squad |

Минимальное правило:

```text
User.SquadId == MissionRun.OwnerSquadId
```

Если правило не выполняется, большинство action policies должны быть запрещены.

## MissionRun

| Зависимость | Зачем нужна |
| --- | --- |
| `MissionRun.Id` | базовая привязка к игровому состоянию |
| `MissionRun.OwnerSquadId` | проверка доступа |
| `MissionRun.MissionRunInitialConfigId` | сценарный контекст и будущие ограничения |
| `MissionRun.GameStepLeft` | потенциальные ограничения по завершению хода |
| `MissionRun.StartDate` | потенциальные time-based ограничения |

Для MVP не нужно грузить все `Purchased*` в snapshot. Проверки, которым нужен конкретный объект, выполняются в доменном сервисе. Payload-зависимые action policy checks оставляем на следующий этап.

## Permissions

| Зависимость | Что влияет |
| --- | --- |
| `SquadPermission.IsDev` | dev/debug actions |
| `SquadPermission.IsResettable` | reset actions |

Исторически эти флаги были `MissionRunPermission`, сейчас доступ идет через `SquadPermission`.

## Mission attempt

| Зависимость | Что влияет |
| --- | --- |
| `MissionAttempt.MissionId` | какую миссию загрузить |
| `MissionAttempt.Status` | можно ли менять игровое состояние |
| `MissionAttempt.IsActive` | применять ли mission restrictions |
| `Mission.ResultVisibilityMode` | доступность итогов миссии |

Если активного `MissionAttempt` нет, mission restrictions не применяются.

## Mission

На MVP `Mission` хранится в БД, а первая запись может создаваться из bootstrap-конфига `GRR_2026`.

| Поле | Что влияет |
| --- | --- |
| `Code` | выбор mission restrictions и bootstrap/default fallback |
| `MissionRunInitialConfigId` | какой стартовый конфиг используется при создании `MissionRun` |
| `Tasks` | из чего считать progress |
| `DeniedActions` | список запрещенных action policy types |
| `ResultVisibilityMode` | доступность результатов |
| будущие payload-rules | не входят в MVP; ограничения вроде запрета статуса `Mining` |

Пример:

```csharp
DeniedActions =
[
    typeof(ActionPolicies.Map.Network.CreatePipe),
    typeof(ActionPolicies.Map.Network.CreateNode),
    typeof(ActionPolicies.Map.OOA.Create),
    typeof(ActionPolicies.Economy.Production.View)
];
```

## Payload-зависимые данные после MVP

В MVP actions не зависят от payload. Позже некоторые action нельзя будет решить только по snapshot.

Примеры:

| Action | Payload |
| --- | --- |
| `Borehole.Status.Change` | `boreholeId`, `nextStatus` |
| `Map.OOA.Create` | `objectType` |
| `Borehole.Research.Purchase` | `boreholeId`, `researchType` |

Для таких случаев snapshot хранит общий контекст, а конкретные параметры передаются в `Decide` / `Require`.

## Что не должно входить в snapshot

- Полные коллекции `Purchased*`.
- Большие графы EF entities.
- UI nodes.
- Тексты frontend-компонентов.
- Финальные результаты миссии.

Snapshot должен быть маленьким и быстрым для request-level использования.
