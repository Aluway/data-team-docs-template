---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
repo: git/coffee-sales-web
---

# React — Продажи кофеен

## Роль в продукте

UI дэшборда. Управляющие и региональные менеджеры открывают его в
браузере: смотрят выручку, тепловые карты, топ SKU, статус касс.

## Стэк

- React 18, Vite 5
- State management: TanStack Query (для server state) + Zustand (для UI state)
- Routing: React Router v6
- API client: orval (генерация TS-типов из OpenAPI спеки)
- Charts: Apache ECharts
- UI kit: внутренний `@berloga/ui` (вымышленный для примера)

## Build / Dev

```sh
npm install
npm run dev          # http://localhost:5173, прокси API на staging
npm run build        # → dist/
npm run preview      # просмотр прод-сборки локально
```

Деплой: статика в S3 + CDN, см. [../../../processes/deploy.md](../../../processes/deploy.md).

## Подробнее

- [routes.md](routes.md) — карта маршрутов
- [components.md](components.md) — ключевые reusable-компоненты
