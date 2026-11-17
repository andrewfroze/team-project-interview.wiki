## 1. Общий подход

Для совместной разработки используются:

- GitHub Repository;
- GitHub Issues;
- GitHub Projects;
- Feature Branch Workflow;
- Pull Requests;
- Code Review.

Изменения не должны напрямую добавляться в основную ветку `main`.

## 2. Ветки

Основные типы веток:

| Префикс | Назначение |
|---|---|
| `feature/` | Новая функциональность |
| `fix/` | Исправление ошибок |
| `refactor/` | Рефакторинг |
| `test/` | Добавление или изменение тестов |
| `docs/` | Документация |
| `chore/` | Настройка инструментов и инфраструктуры |

Примеры:

```text
feature/product-catalog
feature/shopping-cart
fix/cart-quantity
test/cart-service
docs/update-readme
```

## 3. Коммиты

Рекомендуется использовать Conventional Commits.

Формат:

```text
type(scope): description
```

Примеры:

```text
feat(catalog): add product search
feat(cart): implement quantity update
fix(cart): prevent negative quantity
test(cart): add total calculation tests
docs(api): describe product endpoints
chore(config): configure vitest
```

## 4. Pull Request

Каждая задача должна проходить через Pull Request.

PR должен содержать:
- понятный заголовок;
- описание изменений;
- ссылку на соответствующий Issue;
- информацию о выполненных проверках;
- скриншоты, если изменения затрагивают UI.

## 5. Code Review

Второй участник команды проверяет:

- соответствие требованиям задачи;
- читаемость кода;
- корректность TypeScript-типов;
- отсутствие дублирования;
- обработку ошибок;
- наличие тестов для бизнес-логики.

При необходимости автор вносит исправления.

## 6. Слияние

После одобрения PR изменения объединяются с `main`.

Рекомендуемый способ — Squash and Merge, если команда не договорилась об ином.

## 7. GitHub Projects

Для отслеживания задач используются статусы:

- Todo;
- In Progress;
- In Review;
- Done.

После завершения задачи необходимо обновить её статус.

## 8. Основные правила

- Не коммитить напрямую в `main`.
- Не отправлять в репозиторий `node_modules` и `dist`, если это не требуется настройками проекта.
- Не добавлять секреты и токены в Git.
- Перед началом работы синхронизировать локальную ветку с `main`.
- Не объединять несвязанные задачи в один PR.