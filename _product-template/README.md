---
type: dashboard            # dashboard | data-product | ai-agent
owner: @team
status: wip
stack: [gp, pg, dpfw, java, react]
audience: [analysts, pm]
last-reviewed: YYYY-MM-DD
---

# <Название продукта>

## Что это и для кого

Одно-два предложения: что это за продукт, какую бизнес-задачу решает,
кто основные потребители.

## Заинтересованные стороны

- **Заказчик**: имя, роль
- **Команда**: @team
- **Потребители**: количество и категории

## Где смотреть

- **UI** (если есть): URL
- **Архитектура**: [architecture.md](architecture.md)
- **Решения**: [decisions/](decisions/)

## Стэк

| Технология | Роль | Файлы |
|---|---|---|
| Greenplum | <роль> | [gp/](gp/) |
| Postgres | <роль> | [pg/](pg/) |
| DPFW | <роль> | [dpfw/](dpfw/) |
| Java | <роль> | [java/](java/) |
| React | <роль> | [react/](react/) |

> Удали строки и папки технологий, которых нет в твоём продукте.

## Текущие проблемы / лимитации

- ...

## On-call

@team, эскалация → @team-lead
