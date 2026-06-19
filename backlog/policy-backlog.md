# Policy Backlog

## Mission policy configuration

Сейчас `MissionPolicyDefinitions` реализован как hardcoded MVP-каталог в backend-коде.

Нужно вынести его в нормальную конфигурацию.

Задачи:

- Добавить хранение mission policy definitions в БД.
- Добавить админский UI/API для управления policy миссий.
- Хранить код миссии, список запрещенных `ActionPolicies`, режимы доступности и audit изменений.
- Обновить `ActionPolicySnapshotBuilder`, чтобы он читал mission restrictions из БД.
- Оставить hardcoded `MissionPolicyDefinitions` только как bootstrap/default fallback.
- Добавить валидацию БД-конфига: все action types должны существовать в `ActionPolicyCatalog`.

## Policy coverage

Текущий policy закрывает рабочий вертикальный срез, но не все действия системы.

Задачи:

- Пройти по backend-контроллерам и добавить `[ActionPolicy(...)]` на все изменяющие действия.
- Отдельно покрыть действия бурения, статусы скважин, исследования, ГТМ, результаты и админские операции.
- Расширить `ActionPolicies` только по мере подключения реальных API actions.
- Добавить проверку, что изменяющие API endpoints не остаются без policy, если они требуют активный `MissionRun`.

## UiPolicy coverage

Сейчас frontend использует `UiPolicy` для sidebar.

Задачи:

- Подключить `UiPolicy` к route guards.
- Подключить `UiPolicy` к кнопкам и контекстным действиям на карте.
- Подключить `UiPolicy` к действиям внутри скважин, экономики, статистики и результатов.
- После выбора активного `MissionRun` явно перезагружать `GET /Api/V1/UiPolicy`.
- Синхронизировать frontend `UI_POLICY_KEYS` с backend `UiPolicyKeys`.

## Payload-dependent policy

В MVP action policy не зависит от payload.

Задачи:

- Спроектировать payload-dependent checks для действий, где одного snapshot недостаточно.
- Первые кандидаты: смена статуса скважины, строительство конкретного типа ОО, покупка конкретного исследования.
- Не смешивать payload checks с `UiPolicy`: frontend projection остается snapshot-based.

