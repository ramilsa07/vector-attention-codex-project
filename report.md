# Report

## 2026-05-07

- Создан Codex Project folder: `vector-attention-codex-project`.
- Созданы роли чатов: `идея`, `разработка`, `GitHub search`, `landing`, `упаковка` в `docs/chat-map.md`.
- Сохранены идея и требования в Markdown.
- Создан Vercel-ready static landing: `landing/index.html`.
- GitHub plugin и Browser Use уже включены в глобальном Codex config.
- HiggsField MCP подключён ранее; Context7 MCP ещё нужно подключить.
- Vercel CLI не установлен, деплой требует отдельного шага авторизации/токена.

## Осталось

- Push проекта в GitHub.
- Vercel deploy после установки/авторизации Vercel.

## 2026-05-07 — update 2

- Context7 MCP добавлен: `codex mcp add context7 -- npx -y @upstash/context7-mcp`.
- GitHub search выполнен, результаты сохранены в `github-candidates/github-search.md`.
- Развёрнут кандидат `github-samples/task-dashboard` в `github-candidates/cloned/task-dashboard`.
- Проверки кандидата:
  - `npm install` ok, но 5 vulnerabilities.
  - `npm run build` ok, есть CSS warning.
  - `npm test` ok, 59 tests passed, есть React prop warnings.
  - `npm start` ok, доступен на `http://localhost:3000/`.
- Локальный landing проверен через `curl`: `http://127.0.0.1:8123/` отдаёт 200 OK и содержит текст `Вектор внимания`.

## 2026-05-07 — update 3

- Landing продублирован в `index.html`, чтобы Vercel мог раздать сайт из корня проекта.
- Добавлен `vercel.json`.
- Добавлен `.gitignore`: локально развёрнутый кандидат `github-candidates/cloned/`, `node_modules`, `dist` и env-файлы не попадут в GitHub.
- Browser Use plugin включён в Codex config. В текущей сессии отдельный browser tool не отдался, поэтому QA сценарий зафиксирован как HTTP-проверка локального лендинга; полноценную in-app browser проверку можно повторить после перезапуска Codex.
- Supabase не подключался: для статического MVP без базы данных он сейчас не нужен.
