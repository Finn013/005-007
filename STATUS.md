# STATUS — 005-007 «Заметки — Sticky Note Scribe» (расширенная версия с редактором)

> Handoff-памятка для AI-агентов и разработчиков. Проверено по коду на 2026-12-30.
> Статус: **самая свежая и полная версия приложения заметок** (последний коммит 05.08.2025). Рабочий кандидат для продолжения.

## Назначение
Мобильное офлайн-PWA заметок-«стикеров»: три типа карточек — заметка, список-чеклист и документ-«редактор» (rich-text или Markdown), цвета, теги, размер шрифта, сортировка (дата/название/теги/тип/цвет/вручную, drag-and-drop), корзина со сроком хранения, тёмная тема, экспорт/импорт JSON, «поделиться» (Web Share API, в т.ч. Android), QR-код заметки. Интерфейс на русском.

## Стек
React 18 + TypeScript, Vite, Tailwind, shadcn/ui (Radix), EasyMDE (Markdown). Сгенерирован в **Lovable** (`vite_react_shadcn_ts`). Данные — `localStorage`: `sticky-notes`, `trashed-notes`, `app-settings`. PWA — свой `public/sw.js` (`sticky-notes-v6`) + `public/manifest.json`.

## Карта файлов
- `src/pages/Index.tsx` — главный экран, состояние заметок/корзины/настроек.
- `src/components/NoteCard.tsx` — карточка (заметка/список, drag-and-drop, футеры).
- `src/components/EditorPage.tsx`, `ModeSelector.tsx`, `MarkdownEditor.tsx` (EasyMDE), `RichTextEditor.tsx` + `RichTextEditor/` (тулбар, таблицы), диалоги `ImageDialog`, `ImageUploadDialog`, `LinkDialog`, `TableDialog`.
- `src/components/Header.tsx` — меню, экспорт/импорт, сортировка, мобильное меню.
- `src/components/SettingsPage.tsx`, `TrashPage.tsx`, `TagSelector.tsx`.
- `src/types/note.ts` — `Note`, `ListItem`, `AppSettings`.
- `src/utils/exportUtils.ts`, `qrGenerator.ts`, `idGenerator.ts`; `src/hooks/useLocalStorage.ts`, `useDebounce.ts`.
- `src/components/ui/` — сгенерированные компоненты shadcn (не править вручную без нужды).
- `.github/workflows/deploy.yml` — деплой на GitHub Pages (официальные `actions/deploy-pages`).

## Как запустить
`npm install --legacy-peer-deps && npm run dev` (CI тоже ставит с `--legacy-peer-deps`). Сборка: `npm run build` → `dist/`. Pages: https://finn013.github.io/005-007/ (живость не проверялась).

## Что сделано
Всё из «Назначения»; по коммитам: надёжное автосохранение редактора и списков, офлайн-стратегия PWA, свои иконки (авг. 2025); исправления экспорта/импорта и QR на Android (июль 2025).

## Не доделано / проблемы
- TODO в коде нет; README — стандартный шаблон Lovable (не описывает приложение).
- QR-код генерируется внешним сервисом `api.qrserver.com` → **не работает офлайн** и отправляет текст заметки третьей стороне.
- Пути в `public/sw.js` зашиты как `/005-007/...`, `base` в `vite.config.ts` — `/005-007/` для production: при переименовании репо править оба.
- Нет синхронизации между устройствами (только экспорт/импорт).
- Сборку локально не проверял.

## Связанные репозитории
- **`sticky-note-scribe-mobile`** — исходник: общая история коммитов до 14.06.2025; README обоих ссылается на один и тот же Lovable-проект. 005-007 — надмножество (добавлены редактор, корзина, настройки). Ключи `localStorage` совпадают, но на Pages это разные origin-пути — данные не общие.
- **Не путать** с линейкой `005`/`005-01`/`005-02` (отдельный bolt.new-редактор): здесь только имя продолжает нумерацию.

## Подводные камни
- Если правки идут через Lovable, он коммитит прямо в `main`; проверьте, к какому репо привязан Lovable-проект (README указывает тот же ID, что и у `sticky-note-scribe-mobile`).
- При изменении кэшируемых файлов поднимайте `CACHE_NAME` в `public/sw.js`.
- `index.html` содержит статическую разметку-заглушку внутри `#root`, React её заменяет.
