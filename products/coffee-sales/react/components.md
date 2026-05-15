---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Ключевые компоненты — React UI / Продажи кофеен

Здесь — только нетривиальные / переиспользуемые компоненты. Полный
список — в репо `git/coffee-sales-web/src/components/`.

## `<RevenueCard />`

Карточка выручки с трендом. Используется на главной, на странице точки,
в сводных плашках.

**Props**:
| Prop | Тип | Обязателен | Описание |
|---|---|---|---|
| `value` | `number` | да | Сумма выручки |
| `currency` | `string` | нет (default `RUB`) | Код валюты |
| `trend` | `{ value: number, period: string }` | нет | Сравнение с прошлым периодом |
| `loading` | `boolean` | нет | Скелетон при загрузке |

**Особенности**: при `trend.value < 0` карточка подсвечивается красной
рамкой, при `> 0` — зелёной.

## `<HourlyHeatmap />`

Тепловая карта выручки по часам и дням недели.

**Props**:
| Prop | Тип | Обязателен | Описание |
|---|---|---|---|
| `data` | `HourlyDataPoint[]` | да | Массив `{day, hour, revenue}` |
| `metric` | `'revenue' \| 'checks' \| 'avg_check'` | да | Что показывать |
| `onCellClick` | `(point) => void` | нет | Хук для drill-down |

**Зависимости**: ECharts. Нетривиальная: тип `HourlyDataPoint` шарится
с API через сгенерированные orval-типы.

## `<RegisterStatusBadge />`

Цветной бейдж статуса кассы. Маленький, переиспользуется в списках и
на детальных страницах.

**Props**:
| Prop | Тип | Обязателен |
|---|---|---|
| `status` | `'open' \| 'closed' \| 'error'` | да |
| `lastSeenTs` | `string (ISO)` | нет |

**Поведение**: если `status === 'open'`, но `lastSeenTs` старше 5 минут —
бейдж становится оранжевым с подсказкой «нет heartbeat».

## `<DateRangePicker />`

Выбор периода с пресетами («сегодня», «вчера», «неделя», «месяц»,
«квартал»). Записывает в URL `?from=...&to=...&preset=...`.

**Props**:
| Prop | Тип | Обязателен |
|---|---|---|
| `value` | `{ from: Date, to: Date }` | да |
| `onChange` | `(value) => void` | да |
| `presets` | `Preset[]` | нет (default — стандартный набор) |
| `maxDays` | `number` | нет (default `90`) | API лимит |

**Особенности**: `maxDays` синхронизирован с лимитом `/revenue` на API
(см. [../java/api.md](../java/api.md), раздел «Лимиты»).

## Что лежит в общем UI-kit, не здесь

Компоненты `<Button />`, `<Modal />`, `<Toast />`, `<Spinner />`,
типографика, иконки — в `@berloga/ui` (внутренний пакет, документация
в его репо). Здесь только продуктовые компоненты.
