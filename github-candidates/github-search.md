# GitHub search

Дата: 2026-05-07

## Запросы

```bash
gh search repos "task dashboard" --limit 8 --json fullName,description,stargazersCount,updatedAt,url,language
gh search repos "employee management system task" --limit 8 --json fullName,description,stargazersCount,updatedAt,url,language
```

Узкие запросы `task management dashboard employee checklist` и `field service task management app` вернули пустой результат.

## Найденные кандидаты

| Repo | Stars | Language | Updated | Описание | Вывод |
|---|---:|---|---|---|---|
| `8ware/task-dashboard` | 71 | Perl | 2026-04-26 | tmux dashboard for taskwarrior | Интересный CLI/dashboard, но не подходит для лендинга и бизнес-MVP. |
| `danfimov/taskiq-dashboard` | 26 | Python | 2026-05-06 | Admin dashboard for Taskiq | Ближе к backend/admin, не к пользовательскому task tracker. |
| `SwamiTheDev/Task-Dashboard` | 9 | HTML | 2024-08-27 | Daily task dashboard | Можно посмотреть визуально, но мало звёзд и неизвестное качество. |
| `github-samples/task-dashboard` | 6 | JavaScript | 2026-02-08 | Demo task dashboard app | Лучший учебный кандидат: React, Vite, README, тесты. |
| `kiegroup/jbpm-dashboard` | 5 | n/a | 2023-01-28 | jBPM Process & Task Dashboard | Enterprise/process dashboard, тяжёлый и старый. |

Employee-management запросы в основном вернули учебные репозитории с 0 звёзд, поэтому для сравнения не брались.

## Развёрнутый кандидат

Repo:
`https://github.com/github-samples/task-dashboard`

Локально:
`github-candidates/cloned/task-dashboard`

Проверки:

```text
npm install — ok, 5 vulnerabilities: 2 moderate, 3 high
npm run build — ok, CSS @import warning
npm test — ok, 7 files / 59 tests passed, React prop warnings
npm start — ok, http://localhost:3000/
```

## Сравнение с разработкой с нуля

| Критерий | Готовый repo `task-dashboard` | Наш лендинг с нуля |
|---|---|---|
| Назначение | Реальное task-dashboard demo приложение | Упаковка оффера `Вектор внимания` |
| Скорость запуска | Быстро, но нужны зависимости | Мгновенно, static HTML |
| Риск | 5 vulnerabilities, React warnings | Минимальный, нет зависимостей |
| Польза для ДЗ | Закрывает GitHub search + deploy candidate | Закрывает landing/MVP |
| Готовность к Vercel | Да, Vite app | Да, static site |
| Подходит для продукта | Как референс функциональности | Как MVP-демо для клиента |

## Решение

Для быстрого закрытия 16-08 основной артефакт — наш static landing. `github-samples/task-dashboard` оставляем как референс для будущего интерфейса задачника.
