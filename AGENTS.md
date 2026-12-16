# AGENTS.md — loza_admin

## Деплой

**Канонический репозиторий: `rickytickytavylm/loza_admin_panel`** (remote `origin`).
Именно он обслуживает рабочий адрес https://rickytickytavylm.github.io/loza_admin_panel/
через GitHub Pages.

Репозиторий `rickytickytavylm/loza-admin` — **устаревший архив**. НЕ пушить туда:
его Pages живёт на /loza-admin/ и никем не используется, коммиты туда создают
расхождение историй (уже случалось 05.12.2026).

Деплой: `git push` (origin) → GitHub Pages пересобирает за ~1–2 мин.
Если изменения не видны — service worker/кэш, нужна переустановка/очистка.

## Стек

Vanilla JS без сборки. `index.html` — версии ассетов через `?v=N` (поднимать при
изменениях js/css, иначе SW отдаст старое). `js/api.js` — все вызовы API,
`js/app.js` — всё приложение (~2200 строк), `config.js` — адрес API.

## API

Бэкенд: `loza_backend` (Express+Prisma), прод `https://api.loza-club.ru`.
Админ-эндпоинты под `requireAdmin`. Токен: POST /api/auth/login
(admin@loza.app). Полезные: /api/admin/summary, /users, /payments,
/sources, /prodamus-events, /ai-debug, /schema-sync (POST).

## Versionado de assets (IMPORTANTE)

Al cambiar JS/CSS hay que bump TODOS estos lugares o el service worker sirve
lo viejo: `index.html` (cada `?v=N`) y `sw.js` (`ASSET_VERSION`). En el PWA
(`loza_classic_frontent_pwa`) son TRES: `?v=N`, `BUILD` en index.html y
`ASSET_VERSION` en sw.js.
