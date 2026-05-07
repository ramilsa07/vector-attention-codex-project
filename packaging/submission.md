# 16-08 submission

## Проект

`/Users/ramilsaifullin/Documents/VKProjects/MyProjects/vector-attention-codex-project`

GitHub:
`https://github.com/ramilsa07/vector-attention-codex-project`

## Что сдаём

- Codex Project folder с общей файловой директорией.
- Чаты/роли описаны в `docs/chat-map.md`.
- Идея и требования сохранены в Markdown.
- Лендинг готов к Vercel как статический сайт.
- `report.md` фиксирует статус.

## Проверки

- GitHub plugin: включён в `~/.codex/config.toml`.
- Browser Use plugin: включён в `~/.codex/config.toml`.
- HiggsField MCP: подключён.
- Context7 MCP: подключён через `codex mcp add context7 -- npx -y @upstash/context7-mcp`.
- GitHub search: выполнен, таблица сохранена в `github-candidates/github-search.md`.
- Найденный кандидат: `github-samples/task-dashboard`, локально развёрнут и проверен.
- Supabase: сейчас не нужен, потому что MVP статический и без базы данных.
- Codex automation: создана `Vector Attention Landing QA`.

## Vercel

Vercel CLI сейчас не установлен. Для публичной ссылки нужен один из вариантов:

- установить Vercel CLI и авторизоваться;
- дать Vercel token;
- подключить Vercel plugin/MCP.

Проект подготовлен к Vercel: корневой `index.html` и `vercel.json` добавлены.
