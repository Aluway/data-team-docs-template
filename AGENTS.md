# Документация команды — карта для агентов

Этот файл — навигационная карта, не дамп знаний. Всё содержательное
живёт в файлах, на которые здесь ссылки.

## Где что искать

- **`products/<name>/`** — каждый бизнес-продукт. Тип — во frontmatter
  `type:` (`dashboard`, `data-product`, `ai-agent`).
- **`products/<name>/<tech>/`** — папки по технологиям стэка
  (`gp`, `pg`, `dpfw`, `java`, `react`). Какие папки есть — зависит
  от состава продукта.
- **`processes/`** — общие процессы команды (онбординг, деплой, ...).
- **`glossary.md`** — бизнес-термины, единственный источник истины.
- **`_product-template/`** — каркас для создания нового продукта.
- **`DESIGN.md`** — обоснование структуры (читать при сомнениях).

## Конвенции

- Имена папок и файлов — **английские**. Контент — **русский**.
- Frontmatter в каждом `.md` минимум: `owner`, `status`, `last-reviewed`.
- ADR — MADR: `decisions/NNNN-title-with-dashes.md`. Номера не перенумеровываются.
- Диаграммы — **Mermaid**, не ASCII, не картинки.
- Файлы-исключения, имя которых нельзя менять: `AGENTS.md`, `CLAUDE.md`, `README.md`.

## Как добавить продукт

```sh
cp -r _product-template/ products/<new-product>/
```

Затем:
1. Заполнить frontmatter в `products/<new-product>/README.md`.
2. Удалить папки технологий, которых нет в стэке.
3. Заполнить `<tech>/README.md` для каждой оставшейся технологии.

## Как добавить решение (ADR)

- Решения в одном продукте → `products/<product>/decisions/NNNN-*.md`
- Решения, влияющие на 2+ продукта → `decisions/NNNN-*.md` в корне
  (этой папки пока нет, заведи если надо).

Формат — MADR. Шаблон: `_product-template/decisions/0001-template.md`.

## Что НЕ делать

- НЕ дублировать определения метрик/терминов между продуктами.
  Единственное место — `glossary.md`.
- НЕ создавать ASCII-диаграммы. Только Mermaid.
- НЕ переименовывать `AGENTS.md` / `CLAUDE.md` / `README.md`.
- НЕ заводить файлы «впрок». Файл создаётся когда соответствующая
  секция в текущем README распухла. Правила роста — в [DESIGN.md](DESIGN.md), §9.

## Frontmatter — справочник

Минимум для любого `.md`:

```yaml
---
owner: @username-or-team
status: active            # active | wip | deprecated
last-reviewed: 2026-05-15
---
```

Расширение для `products/<product>/README.md`:

```yaml
---
type: dashboard           # dashboard | data-product | ai-agent
owner: @team
status: active
stack: [gp, pg, dpfw, java, react]
audience: [analysts, pm, sales-ops]
last-reviewed: 2026-05-15
---
```

## Поиск через grep

- Все дэшборды: `grep -rl "type: dashboard" products/`
- Всё, чем владеет команда X: `grep -rl "owner: @team-x"`
- Всё, что не пересматривалось >6 месяцев: `grep -rh "last-reviewed:" | ...`
