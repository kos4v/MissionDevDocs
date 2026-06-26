# Каталог UI policy keys

Документ фиксирует текущие страницы `OilCaseX.Front`, которые нужно покрыть `UiPolicyKey`.

Источник: `OilCaseX.Front/src/pages/index.ts`, `src/modules/*/index.ts`, `src/widgets/sidebar/model/items.ts`.

## Верхний уровень

| UiPolicy key | Route | Front source | Назначение |
| --- | --- | --- | --- |
| `navigation.home` | `/` | `modules/Home` | Главная |
| `navigation.map` | `/map` | `pages/Map/map.vue` | Карта |
| `navigation.boreholes` | `/boreholes` | `modules/Boreholes` | Бурение |
| `navigation.results` | `/results` | `modules/Result` | Результаты |
| `navigation.statistic` | `/statistic` | `modules/Statistic` | Статистика |
| `navigation.economy` | `/economy` | `modules/Economy` | Экономика |
| `navigation.endTurn` | `/endturn` | `modules/EndTurn/endturn.vue` | Завершение хода |
| `navigation.systemState` | `/system-state` | `modules/SystemState` | Состояние системы |
| `auth.login` | `/login` | `pages/LogIn` | Авторизация |

## Sidebar-заготовки без полноценных маршрутов

Эти пункты уже есть в sidebar, но сейчас ведут в `#` или внешний ресурс. Их можно включить в базовый каталог как скрытые/заглушки.

| UiPolicy key | Sidebar text | Текущий url |
| --- | --- | --- |
| `navigation.planning` | Планирование | `#` |
| `navigation.notifications` | Уведомления | `#` |
| `navigation.profile` | Профиль | `#` |
| `navigation.knowledgeBase` | База знаний | `#` |
| `navigation.settings` | Настройки | `#` |
| `navigation.support` | Поддержка | `https://t.me/oilcase_support` |
| `auth.logout` | Выход | `/login` |

## Главная

`ROUTE_ENDPOINTS.HOME = "/"`.

| UiPolicy key | Child route | Tab id | Назначение |
| --- | --- | --- | --- |
| `home.legend` | `/legend` | `legend` | Легенда |
| `home.tasks` | `/tasks` | `tasks` | Задачи |
| `home.rules` | `/rules` | `rules` | Правила |
| `home.materials` | `/materials` | `materials` | Материалы |

## Бурение

`ROUTE_ENDPOINTS.BOREHOLES = "/boreholes"`.

| UiPolicy key | Route | Route name | Назначение |
| --- | --- | --- | --- |
| `boreholes.empty` | `/boreholes` | `no-boreholes` | Экран без выбранной скважины |
| `boreholes.process` | `/boreholes/:id/process` | `process` | Рабочий процесс |
| `boreholes.profile` | `/boreholes/:id/profile` | `profile` | Профиль скважины |
| `boreholes.construction` | `/boreholes/:id/construction` | `construction` | Конструкция |
| `boreholes.research` | `/boreholes/:id/research` | `research` | Исследования |
| `boreholes.gtm` | `/boreholes/:id/gtm` | `gtm` | ГТМ |

## Исследования скважины

| UiPolicy key | Route | Tab id | Назначение |
| --- | --- | --- | --- |
| `boreholes.research.gis` | `/boreholes/:id/research/gis` | `gis` | ГИС |
| `boreholes.research.core` | `/boreholes/:id/research/core` | `core` | Керн |
| `boreholes.research.gdi` | `/boreholes/:id/research/gdi` | `gdi` | ГДИ |

## Экономика

`ROUTE_ENDPOINTS.ECONOMY = "/economy"`.

| UiPolicy key | Route | Route name | Назначение |
| --- | --- | --- | --- |
| `economy.indicators` | `/economy` | `indicators` | Ключевые показатели |
| `economy.costs` | `/economy/costs` | `costs` | Затраты и инвестиции |
| `economy.revenue` | `/economy/revenue` | `revenue` | Добыча и ППД |

## Результаты

`ROUTE_ENDPOINTS.RESULTS = "/results"`.

| UiPolicy key | Route | Route name | Назначение |
| --- | --- | --- | --- |
| `results.list` | `/results` | `Results` | Общий список результатов |
| `results.borehole` | `/results/:id` | `ResultBorehole` | Результаты по скважине |

## Статистика

`ROUTE_ENDPOINTS.STATISTIC = "/statistic"`.

| UiPolicy key | Route | Route name | Назначение |
| --- | --- | --- | --- |
| `statistic.field` | `/statistic/field` | `StatisticField` | Статистика месторождения |
| `statistic.borehole` | `/statistic/:id?` | `Statistic` | Статистика по скважине |

## Карта

Текущий route один: `/map`. Для policy нужны отдельные ключи действий внутри карты.

| UiPolicy key | Назначение |
| --- | --- |
| `map.view` | открыть карту |
| `map.seismic.create` | заказать сейсмику |
| `map.ooa.create` | построить объект обустройства |
| `map.ooa.changeStatus` | изменить статус ОО |
| `map.network.createNode` | создать узел |
| `map.network.createPipe` | создать трубу |
| `map.network.changePipeStatus` | изменить статус трубы |
| `map.borehole.viewOnMap` | перейти к скважине на карте |

## Для GRR_2026

Минимальный mission patch для ГРР должен закрыть:

- `navigation.statistic`;
- `economy.indicators`;
- `economy.revenue`;
- `map.ooa.create`;
- `map.network.createNode`;
- `map.network.createPipe`;
- добычные действия внутри `boreholes.process` и `boreholes.gtm`.
