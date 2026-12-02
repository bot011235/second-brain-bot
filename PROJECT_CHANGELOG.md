# Журнал изменений и чек-лист проекта (`PROJECT_CHANGELOG.md`)

> **ВАЖНО ДЛЯ AI-АГЕНТОВ (ВО ВСЕХ ЧАТАХ ПРОЕКТА):**
> Перед началом любой работы прочитайте этот файл, чтобы знать актуальное состояние архитектуры, облачного деплоя и всех правок из соседних чатов.
> После внесения любых изменений в код, базу данных или деплой **обязательно допишите новую запись** в раздел «Хронология изменений» и при необходимости обновите облако (`git push` в GitHub + триггер деплоя на Render).

---

## 1. Текущая инфраструктура и окружение (Production)

- **Telegram-группа (форум)**: `Notes📎` (`TG_CHAT_ID = -1003531389022`), владелец `ALLOWED_TG_USER_ID = 349407845`.
  - Топики: `General` (`None`), `Movies` (`3`), `Books` (`14`), `Ideas` (`5`).
  - Закреплённая кнопка каталога в `General`: `message_id = 203`.
- **Telegram-бот**: `@Alfred_DBv01_bot` (работает через облачный Webhook 24/7).
- **Облачная база данных (Turso / libSQL)**:
  - URL: `libsql://second-brain-vlad2582.aws-eu-central-1.turso.io` (регион Frankfurt, классический SQLite + `FTS5`).
  - Клиент: `TursoHttpConnection` в `app/db/client.py` (работает поверх HTTP Pipeline API `/v2/pipeline` без необходимости компиляции C/Rust-зависимостей на Windows и в Docker).
- **Облачный хостинг (Render.com Free Docker Web Service)**:
  - Публичный URL сервиса: **`https://second-brain-bot-4wcq.onrender.com`**
  - Витрина Telegram Mini App / Web: **`https://second-brain-bot-4wcq.onrender.com/tma/`**
  - Telegram Webhook URL: **`https://second-brain-bot-4wcq.onrender.com/webhook/telegram`**
  - Render Service ID: `srv-dbnmpuqjnfac73cqn5mg` (привязан к GitHub-репозиторию `https://github.com/bot011235/second-brain-bot`, ветка `main`).
- **Подключённые внешние API**:
  - **Кино/Сериалы (100% официальные источники)**: TMDB API (`api.themoviedb.org`), Wikidata SPARQL/Entity API (`P345` IMDb, `P2603` Кинопоиск, `P1258` Rotten Tomatoes), официальный XML-рейтинг Кинопоиска (`https://rating.kinopoisk.ru/{kp_id}.xml`), парсер Tomatometer (`rottentomatoes.com`), прямая поисковая ссылка на КП даже при отсутствии `kp_id`.
  - **Книги**: Google Books API, Русская Википедия + Wikidata (с автоисправлением опечаток вроде `гипперион` → `Гиперион`), FantLab API (`api.fantlab.ru`), Goodreads (рейтинг и ссылка), OpenLibrary.
  - **LLM (Groq)**: модели `openai/gpt-oss-120b` (основная), `openai/gpt-oss-20b` и `qwen/qwen3.8-27b` (fallback).
  - **Скрапер ссылок и постов**: YouTube Data API / oEmbed (`app/clients/youtube.py`), OpenGraph + Jina Reader / JSON-LD фолбэк для Threads/Instagram и веб-статей (`app/clients/scraper.py`).

---

## 2. Чек-лист готовности этапов

- [x] **Этап 0**: Спецификация v2 (`telegram_turso_tma.md`), отказ от неофициальных API, настройка `.env`.
- [x] **Этап 1**: База данных (`001_init.sql`, `002_originals.sql`), миграции, FTS5-индекс, дедупликация, единый обработчик `app/bot/handlers.py`.
- [x] **Этап 2**: Пайплайн фильмов и сериалов (TMDB + Wikidata + КП XML + Rotten Tomatoes + кликабельные ссылки прямо на цифрах рейтингов в HTML-карточке).
- [x] **Этап 3**: Пайплайн книг (Google Books + Википедия/Wikidata + FantLab + Goodreads + пакетная отправка списком по строкам).
- [x] **Этап 4**: Пайплайн ссылок, видео, статей, постов Threads/Instagram (с извлечением полного текста поста и автора) и авто-извлечением списков фильмов/книг через Groq LLM.
- [x] **Этап 5**: Интерактивные кнопки статусов (`В планах`, `В процессе`, `Готово`, `Брошено`), разрешение неоднозначностей (`needs_choice`), удаление карточек.
- [x] **Этап 6**: Витрина Telegram Mini App (`app/tma/`) — светлая тема, пастельные карточки по категориям, оценка без `/10`, компактная строка жанров/тегов по убыванию популярности с выпадающим списком `Ещё жанры/теги...`, переключатель режимов **«🗂 Каталог» / «📝 Оригиналы»** (`/api/originals`).
- [x] **Этап 7**: Read-only MCP сервер (`mcp_server/server.py`), скрипт бэкапов (`scripts/backup.py`), синхронизация с Turso (`scripts/sync_local_to_turso.py`), облачный деплой на Render (`scripts/deploy_render.py`).

---

## 3. Хронология изменений (Лог правок по всем чатам)

### 2026-12-02 (v39) — Мобильный UX, этап Моб-3: навигация по колонкам канбана, скраббер прогресса серий/книг, кнопка «Наверх» и полировка длинных списков (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)
- **Точки отката**: аннотированный тег `v39-mob3` для `Моб-3`, а также `v38-mob2`, `v37-mob1` и `v36-pre-mobile`.
- **Мобильный Канбан с быстрыми табами колонок (`#kanbanMobileBar`, `app/tma/`)**:
  - Над доской канбана добавлена горизонтальная полоса пилюль колонок (`renderKanbanMobileBar`, `syncKanbanActivePill`) с количеством записей и синхронизацией при горизонтальной прокрутке колонок (`scroll-snap-type: x mandatory`, `88vw`).
- **Перетягиваемый скраббер прогресса для сериалов и книг (`buildDrawerProgressHtml`)**:
  - Для сериалов (если известно число серий сезона `curSeasonEps > 1`) добавлен слайдер `data-prog-series-slider` с живым обновлением счётчика (`#drawerSeriesScrubVal`) и кнопка завершения `data-prog-series-done` на последней серии последнего сезона.
  - Для книг улучшен слайдер чтения с заголовком прогресса (`#drawerBookScrubVal`) и увеличенным touch-ползунком (`touch-action: none`).
- **Кнопка «Наверх» (`#scrollTopBtn`) и полировка длинных списков**:
  - Появляется после прокрутки более чем на `520px` и автоматически скрывается при открытых шторках, выделении или клавиатуре (`syncScrollTopButton`).
  - На узких экранах (`<= 420px`) сетка постеров фиксируется в ровные 3 колонки; кнопки `Загрузить ещё` и мобильные контролы списка получили удобные touch-цели.
- **Кэш и тесты**: версии ассетов и Service Worker обновлены до `v39` (`notes-shell-v39`), расширены проверки в `tests/test_stage6_tma.py`.

### 2026-12-02 (v38) — Мобильный UX, этап Моб-2: клавиатура (dvh/visualViewport), два положения карточки, поиск тегов и липкий футер фильтров, triage-док для большого пальца (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)
- **Точки отката**: аннотированный тег `v38-mob2` для `Моб-2`, а также `v37-mob1` (`Моб-1`) и `v36-pre-mobile` (`v36`).
- **Мобильная клавиатура и динамический вьюпорт (`dvh` + `visualViewport`)**:
  - Высоты мобильных шторок (`.detail-drawer`, `.filters-sheet`, `.quick-add-sheet`) переведены на `dvh` с `vh`-фолбэком; добавлен `initMobileKeyboardSupport()` с отслеживанием `window.visualViewport` и `focusin`/`focusout` (`html.kb-open` и `--vvh`), скрытием нижней панели `.bottom-bar` и автопрокруткой активного поля над клавиатурой.
- **Два положения детальной карточки (`<= 820px`)**:
  - Карточка открывается компактно (`74dvh` peek) и плавно раскрывается на `94dvh` (`.detail-drawer.is-expanded`) свайпом вверх, нажатием на ручку `#drawerSheetHandle`, при начале прокрутки или переходе в редактирование; свайп вниз из раскрытого состояния возвращает карточку к `74dvh`, а глубокий/быстрый свайп вниз или свайп из компактного положения закрывает её (`bindSheetSwipeToClose` с `expandable: true`, совместимо с Hero View Transitions и горизонтальными свайпами).
- **Шторка фильтров (`#filtersSheetOverlay`): живой поиск по тегам и липкий футер**:
  - Добавлен локальный поиск `#filtersTagSearchInput` (`buildFiltersTagsGridHtml`, обновление только `#filtersTagsGrid` без потери фокуса клавиатуры) при >8 тегах и закреплённая нижняя панель `#filtersSheetFooter` (`Сбросить` + `Показать (N)`).
- **Удобный triage-док для большого пальца (`#drawerTriageDock`)**:
  - В режиме «Разбор входящих» на мобильных внизу детальной карточки закреплена панель с 4 крупными кнопками (`📌 В планах`, `▶️ В работу`, `✅ Готово`, `→ Пропуск`).
- **Кэш и тесты**: версии ассетов и Service Worker обновлены до `v38` (`notes-shell-v38`), расширены проверки в `tests/test_stage6_tma.py`.

### 2026-11-27 (v37) — Мобильный UX, этап Моб-1: разгрузка шапки, «＋» в нижней панели, сворачиваемый поиск, чипы активных фильтров, вставка из буфера (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)
- **Точка отката перед серией мобильных улучшений (`v36-pre-mobile`)**:
  - Создан аннотированный тег `v36-pre-mobile` на коммите `06c99d9` (`v36`). Для быстрого отката фронтенда к `v36`: `git checkout v36-pre-mobile -- app/tma`, поднять `?v=` / `notes-shell-v...` до следующей версии (чтобы сбросить кэш PWA), закоммитить и выполнить `python scripts/push_and_deploy.py`. Этап `Моб-1` дополнительно отмечен тегом `v37-mob1`.
- **Разгрузка верхней шапки и акцентная «＋ Добавить» в нижней панели (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - В мобильной шапке оставлена только кнопка переключения вида `#viewModeSwitchMobile`: убраны дубль `+ Добавить`, лишний `↻ Обновить` (есть Pull-to-Refresh) и кнопка выхода (перенесена в самый низ шторки фильтров `#sheetLogoutBtn`, чтобы исключить случайные нажатия).
  - Нижняя панель `#mobileBottomBar` перестроена под большой палец: `Каталог` · `Итоги` · центральная кнопка **«＋ Добавить»** (`#openAddModalMobile` с кружком `.bottom-add-circle`) · `Поиск` · `Фильтры`. Переход в раздел «Оригиналы» перенесён в секцию `Раздел` внутри шторки фильтров (`data-sheet-view`).
- **Сворачиваемый мобильный поиск с мгновенным фокусом на iOS (`app/tma/styles.css`, `app/tma/app.js`)**:
  - По умолчанию строка `.controls-row` на мобильном (`<= 820px`) скрыта (`.topbar:not(.mobile-search-open) .controls-row { display: none; }`) и раскрывается по нажатию кнопки `Поиск` в нижней панели с синхронным вызовом `.focus({ preventScroll: true })` (чтобы клавиатура в iOS Safari/PWA открывалась с первого касания) или автоматически остаётся открытой, пока есть запрос.
- **Видимые чипы активных фильтров (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - Над списком добавлена панель `#activeFiltersBar` (`renderActiveFiltersBar`), показывающая выбранные `#теги`, активную сортировку (если не `По дате ↓`) и кнопку быстрого сброса.
- **Быстрое добавление из буфера в 1 тап (`app/tma/index.html`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - В форме быстрого добавления появилась кнопка `#quickAddPasteBtn` («📋 Вставить и добавить»), читающая `navigator.clipboard.readText()` и сразу отправляющая ссылку/текст (с понятной подсказкой при отказе браузера в доступе к буферу).
- **Кэш и контрактные тесты (`app/tma/index.html`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)**: версии ассетов и Service Worker обновлены до `v37` (`notes-shell-v37`), расширены проверки в `test_tma_static_ui_contract`.

### 2026-11-22 (v36) — Реализация Варианта 3 полной карточки (ультра-чистый вид без рамок и заголовков + точный прогресс серий по сезонам TMDB) (`app/clients/tmdb.py`, `app/pipeline/movies.py`, `app/tma/`, `tests/test_stage6_tma.py`)
- **Пересборка в шапке и единый нижний ряд 50/50 (`app/tma/index.html`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - Кнопка **Переобогатить (`↻`)** вынесена в правый верхний угол шторки (`#drawerReenrichHeaderBtn`) вместо меню `⋯`.
  - Внизу под компактной строкой личной заметки выведены ровно две симметричные кнопки 50/50: **`✨ + Цитата`** и **`🗑 Удалить`**.
- **Единая строка управления (`Статус` + `Оценка` + `Прогресс`) и убранные заголовки/рамки (`app/tma/app.js`, `app/tma/styles.css`)**:
  - `buildDrawerQuickControlsHtml` объединяет `Статус ▾`, `Оценка ▾` и капсулу `Прогресс ▾` (со встроенным прогресс-баром) в 1 строку; по нажатию на прогресс открываются два stepper-пода.
  - Убраны рамки и капс-заголовки у тегов (показывается до 5 тегов, остальные сворачиваются под `+N ещё` + кнопка `+`) и описания (сворачивается после 4 строк под «Показать полностью ▾»).
  - Сохранённая длинная личная заметка отображается компактной карточкой (`.drawer-note-card`, 3 строки с «Показать полностью ▾» и переходом в редактирование по нажатию); пустая заметка — одной строкой `✍️ Добавить личную заметку...`.
- **Точный расчёт прогресса сериалов по количеству серий (`app/clients/tmdb.py`, `app/pipeline/movies.py`, `app/tma/app.js`)**:
  - `TMDBClient.get_details` сохраняет `seasons_episodes` (`{season_number: episode_count}`) и `episodes_count`; в `computeSeriesProgressInfo` процент прогресса вычисляется от реального суммарного числа вышедших/известных серий по всем сезонам (а при нажатии `↻` на старых сериалах эти данные сразу догружаются).
- **Кэш и тесты**: версии ассетов и Service Worker обновлены до `v36` (`notes-shell-v36`), обновлены проверки в `tests/test_stage6_tma.py` (все 24 теста пройдены).

### 2026-11-22 (v35) — Редизайн и оптимизация полной карточки (Detail Drawer): компактный прогресс-бар, выпадающие статус/оценка и разгрузка лишних блоков (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)
- **Компактный прогресс просмотра/чтения (`buildDrawerProgressHtml`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - На десктопе и мобильных блок прогресса теперь открывается свёрнутым: видны только компактные чипы (`Сезон N` и `Эпизод M` / счётчик страниц) и тонкий прогресс-бар под заголовком (исправлен расчёт шкалы для сериалов с учётом номера серии внутри сезона).
  - В раскрытом состоянии топорная строка с браузерными стрелками заменена на два симметричных stepper-пода (`.progress-pods-grid` / `.progress-pod`) с кнопками `−` / `+` / `+1` без системных спиннеров у `<input type="number">`.
- **Выпадающие списки Статуса и Моей оценки (`app/tma/app.js`, `app/tma/styles.css`)**:
  - Вместо двух громоздких открытых блоков (5 пилюль статуса и 10 кнопок оценки) добавлена единая 2-колоночная панель выпадающих кнопок `.drawer-quick-controls` (`#drawerStatusTrigger` → `#statusPopover` и `#drawerRatingTrigger` → `#ratingPopover`), адаптированная и под `findDrawerItem` / triage-режим / скролл внутри шторки.
- **Разгрузка и порядок секций полной карточки (`app/tma/app.js`, `app/tma/styles.css`)**:
  - Длинное описание (`> 420` символов) сворачивается в 5 строк (`.drawer-summary.is-clamped`) с кнопкой «Показать полностью ▾».
  - Пустые секции «Моя заметка» и «Цитаты и хайлайты» не загромождают карточку, а свёрнуты в одну компактную строку кнопок (`.drawer-extras-bar`: `✍️ + Моя заметка`, `✨ + Цитата`); когда заметка или цитата уже есть, секция отображается сразу.
- **Кэш и контрактные тесты**: версии ассетов и Service Worker обновлены до `v35` (`notes-shell-v35`), обновлены проверки в `tests/test_stage6_tma.py` (все 24 теста пройдены).

### 2026-11-22 (v34) — Построчная пакетная загрузка книг/фильмов без тайм-аутов и релевантный поиск по FantLab/Google Books (`app/clients/books.py`, `app/pipeline/books.py`, `app/bot/handlers.py`, `app/main.py`, `app/tma/`, `tests/`)
- **Причины сбоя при пакетном добавлении 13 книг**:
  - Форма быстрого добавления в `app/tma/app.js` отправляла весь список из 13 строк в одном блокирующем `POST /api/items`, а сервер обрабатывал каждую книгу последовательно (`~10 с` на книгу, суммарно `127 с`), из-за чего HTTP-запрос обрывался по тайм-ауту Render и интерфейс зависал на «Обработка...».
  - В `BooksClient.search_candidates` запросы вида `Американский психопат — Брет Истон Эллис (1991)` передавались в Google Books «как есть» с тире и `(год)` и без проверки релевантности, из-за чего Google Books возвращал нерелевантные издания («ТЕЛЕНЕДЕЛЯ», «Мир фантастики», книги о Финчере), которые автоматически сохранялись вместо самих книг.
  - Запросы к Wikipedia API получали `403` из-за `Mozilla/5.0`-образного `User-Agent`.
- **Исправления в поиске и обогащении книг (`app/clients/books.py`, `app/pipeline/books.py`)**:
  - Добавлен парсер `parse_book_query` (очистка нумерации `1.`, выделение `(год)` и разделение `Название — Автор` без поломки дефисных названий вроде `Уловка-22`).
  - Внедрено ранжирование и фильтр релевантности (`_score_book_candidate`, `_is_relevant_book_candidate`) с нечётким сравнением автора (`SequenceMatcher`, `Бюльман` ↔ `Бьюлман`) и точным совпадением года; для кириллических запросов приоритетным источником поставлен FantLab API (с догрузкой аннотации, жанров классификатора `?classificatory=1`, `work_name_orig` и обложки через `fetch_fantlab_work_details`), добавлен корректный `WIKI_USER_AGENT` для Википедии и сокращён HTTP-тайм-аут до `6 с`.
  - В `enrich_book_candidate` поиск деталей FantLab и рейтинга Goodreads распараллелен через `ThreadPoolExecutor(max_workers=2)`.
- **Пакетная обработка без тайм-аутов (`app/bot/handlers.py`, `app/main.py`, `app/tma/app.js`)**:
  - В `_handle_message` многострочные батчи книг и фильмов предварительно ищутся/обогащаются в `ThreadPoolExecutor(max_workers=4)` (чистая сеть, без передачи `conn` в потоки) и затем последовательно записываются в БД; в `POST /webhook/telegram` обработка переведена в `BackgroundTasks` (немедленный ответ `200 {"status": "accepted"}`).
  - В `ingest_web_item` и `POST /api/items` добавлены флаги `record_original_only` и `skip_original`.
  - В `app/tma/app.js` добавлены `splitBatchLinesClient`, `fetchJsonWithTimeout` (защита от вечной «Обработка...») и построчная отправка списков (2 параллельных воркера) с живым прогрессом `Обработка i/N...` и сохранением только несохранённых строк при ошибке; версии ассетов и Service Worker обновлены до `v34` (`notes-shell-v34`).
- **База данных (Turso) и тесты**:
  - В production БД переобогащены `119`, `121`, `124`, `126`, `127`, `129` (`needs_input` -> `ok`) и добавлены недостающие 7 книг (`130–136`): все 13 книг из списка в статусе `ok` с точным годом, рейтингами FantLab + Goodreads и обложками; исходный оригинал `#86` сохранён.
  - В `tests/test_stage3_books.py` и `tests/test_stage6_tma.py` добавлены юнит-тесты; прогон `python -m unittest discover -s tests -p "test_*.py" -v` завершён успешно (24 теста `OK`).

### 2026-11-21 (v33) — Мобильный UX и аудит свайпов: свёрнутый прогресс, удаление через Undo-тост, Lightbox и стек жестов (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)
- **Прогресс просмотра/чтения свёрнут по умолчанию на мобильных (`app/tma/app.js`, `app/tma/styles.css`)**:
  - В `buildDrawerProgressHtml` заголовок прогресса стал интерактивной кнопкой `.progress-toggle-head` с бейджем (`С2 · Э5` / `25%` / `Не начато`) и шевроном `▾`/`▴`; на экранах `<= 820px` блок открывается в компактном свёрнутом виде (`state.drawerProgressExpanded`), разворачивается по тапу и остаётся открытым во время нажатий `+1 серия` / `+10`.
- **Исправлен свайп назад / влево при открытой картинке на весь экран (`app/tma/app.js`, `app/tma/styles.css`)**:
  - Введён стек истории оверлеев (`pushOverlayHistory` / `popOverlayHistory`) для `#posterLightbox`, `#zenReaderOverlay`, `#filtersSheetOverlay` и `#quickAddOverlay`: системный жест «Назад» (свайп от края на Android/iOS -> `popstate`) теперь закрывает только верхний оверлей (например, полноэкранный постер), оставляя открытую карточку на месте.
  - Добавлен прямой свайп-жест `bindLightboxSwipe` по полноэкранному постеру (влево/вправо/вверх/вниз с живым смещением и затуханием фона, без конфликта с 2-пальцевым зумом).
  - Клавиша `Esc` теперь закрывает по одному верхнему оверлею, а не все разом.
- **Мгновенное удаление из карточки с компактным Undo-тостом (`app/tma/app.js`, `app/tma/styles.css`)**:
  - В футере развёрнутой карточки убрано 2-шаговое подтверждение (которое приходилось доскролливать на мобильном): кнопка корзины (`data-drawer-delete`) сразу закрывает карточку и удаляет запись через безопасный `#undoToast` с кнопкой **«Отменить»** на 5 секунд. Тост сделан компактнее и поднят поверх панелей (`z-index: 1050`).
- **Аудит и улучшение всех свайпов (`app/tma/app.js`)**:
  - В `bindSheetSwipeToClose` добавлена строгая блокировка вертикальной оси (`dy > |dx| * 1.35`), исключение инпутов/ползунков (`.progress-slider`, `textarea`) и плавный возврат пружиной при недотянутом свайпе.
  - Добавлен горизонтальный свайп влево/вправо внутри развёрнутой карточки на мобильных (`bindDrawerHorizontalNavSwipe`) для быстрого перелистывания соседних записей (`← / →`) с защитой 28px от краёв экрана под системный Back-жест.
  - Усилены защитные проверки в `bindMobileRowSwipe` и `initPullToRefresh` (игнорирование открытого Lightbox и горизонтального канбана).
- **Кэш и контрактные тесты (`app/tma/index.html`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)**: версии ассетов и Service Worker обновлены до `v33` (`notes-shell-v33`), обновлены проверки в `test_tma_static_ui_contract`.

### 2026-11-19 (v32) — Этап 6 UI/UX: Полноэкранный Zen Reader + Цитаты/Хайлайты (FTS5), Трекер прогресса сериалов/книг и кнопка «Переобогатить» (`app/db/repo.py`, `app/bot/handlers.py`, `app/main.py`, `app/tma/`, `tests/test_stage6_tma.py`)
- **Полноэкранный режим чтения Zen Reader + Цитаты и хайлайты (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`, `app/db/repo.py`)**:
  - Добавлен полноэкранный ридер `#zenReaderOverlay` с настройкой размера шрифта (`A− / A+`, `15–24px`), ширины колонки (`narrow / medium / wide`, сохраняется в `localStorage` и `tg.CloudStorage`), **CSS Scroll-Driven Reading Progress Bar** (`animation-timeline: scroll()`, `--zen-scroll` + JS-фолбэк) и автосохранением позиции чтения (`meta.progress` `kind="read"` + `localStorage`).
  - Выделение текста в Zen Reader показывает плавающий тулбар `#zenSelectionBar` («✨ Сохранить цитату», на мобильных закрепляется снизу поверх системного меню); также добавлена ручная форма добавления цитаты с комментарием в Zen Reader и в Detail Drawer (`buildDrawerHighlightsHtml`).
  - Сохранённые цитаты хранятся в `meta.highlights` без SQL-миграций, подсвечиваются `<mark class="zen-highlight">` внутри текста ридера, автоматически **индексируются в `items_fts` (`FTS5`)** в `sync_item_fts` и попадают в умный список `✍️ С заметками` (`smart="noted"`).
  - Горячая клавиша `R` в Detail Drawer открывает Zen Reader, `Esc` и `Telegram.WebApp.BackButton` закрывают ридер обратно в карточку.
- **Трекер прогресса сериалов и книг (`app/db/repo.py`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - В Detail Drawer добавлен блок `#drawerProgressSlot` (`buildDrawerProgressHtml`): для сериалов — степпер `−1` / `+1 серия` / `+1 сезон` и поля `С / Э` (`С2 · Э5`); для книг — ползунок прогресса, поля `Стр. / из`, быстрые кнопки `+10` / `+25` и кнопка `✅ Отметить «Готово»` при достижении 100%.
  - При первом шаге прогресса (`episode > 0` или `page > 0`) статус записи из `inbox`/`planned` автоматически переключается в `in_progress`.
  - На карточках каталога (Постеры, Сетка, Список, Канбан) отображаются компактные бейджи прогресса (`С2·Э5`, `50%`), полоска `.poster-progress-bar` внизу постера и индикатор количества цитат `✨ N`.
- **Кнопка «🔄 Переобогатить» (`POST /api/items/{id}/reenrich`, `app/bot/handlers.py`, `app/main.py`, `app/db/repo.py`, `app/tma/app.js`)**:
  - Реализована функция `reenrich_item` и эндпоинт `POST /api/items/{item_id}/reenrich` для повторного получения постера, рейтингов (IMDb/КП/RT/FantLab/Goodreads), описания, тегов и полного текста статьи/поста (`upsert_extracted_text_for_item`) с гарантированным сохранением пользовательских данных (`status`, `user_rating`, `user_note`, `highlights`, `progress`, ручных тегов) и защитой от конфликтов `UNIQUE`-полей (`imdb_id`, `kp_id`, `google_books_id`, `canonical_url`).
  - В Detail Drawer добавлен баннер `.drawer-attention-banner` для записей со статусом `processing_status <> 'ok'` и кнопка `🔄 Переобогатить` в футере карточки с живым тостом списка обновлённых полей.
- **Кэш и тесты (`app/tma/index.html`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)**: версии ассетов и Service Worker обновлены до `v32` (`notes-shell-v32`), добавлен интеграционный тест `test_stage6_highlights_progress_and_reenrich` и расширен `test_tma_static_ui_contract`.

### 2026-11-19 (v31) — Плавный Hero View Transition при открытии и закрытии детальной карточки (`app/tma/styles.css`, `app/tma/app.js`, `app/tma/index.html`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)
- **Устранён конфликт анимаций при Hero-переходе (`app/tma/styles.css`, `app/tma/app.js`)**:
  - На время активного View Transition добавлен класс `html.vt-drawer-active`, который отключает CSS `animation` у `.detail-drawer` и выделяет саму панель в отдельный слой `view-transition-name: detail-drawer-panel` с плавными кривыми `vtDrawerInDesktop` / `vtDrawerOutDesktop` и `vtDrawerInMobile` / `vtDrawerOutMobile`.
  - Для карточки-источника на время перехода выставляется `.vt-source-card { content-visibility: visible !important; }`, а у `.detail-drawer` смягчена fallback-анимация (`0.22s cubic-bezier(0.22, 1, 0.36, 1)`).
- **Чистый морф только по `<img>` постера (`app/tma/app.js`, `app/tma/styles.css`)**:
  - `view-transition-name: active-poster` теперь назначается строго декодированному элементу `<img>` (`el.complete && el.naturalWidth > 0`) на карточке и `.drawer-poster > img` внутри детальной карточки (с `decoding="sync"`), чтобы статусные точки, рейтинг-пилюли и чекбоксы не растягивались вместе с постером.
  - Настроены `::view-transition-group(active-poster)` (`0.32s cubic-bezier(0.22, 1, 0.36, 1)`), `object-fit: cover` для old/new снимков и скрытие двойного дубля старого снимка (`::view-transition-old(active-poster) { opacity: 0; }`).
  - Добавлена безопасная очистка `clearActiveHeroTransition()` при быстром повторном клике или ошибке `startViewTransition`.
- **Кэш и контрактные тесты (`app/tma/index.html`, `app/tma/sw.js`, `tests/test_stage6_tma.py`)**: версии ассетов и Service Worker обновлены до `v31` (`notes-shell-v31`), добавлены проверки контракта Hero View Transition в `test_tma_static_ui_contract`.

### 2026-11-19 (v30) — Этап 5 UI/UX: Пагинация, новые сортировки, Paste/Drop, Hero View Transitions, TMA 8.0+ и Pull-to-Refresh (`app/db/repo.py`, `app/main.py`, `app/tma/`, `tests/test_stage6_tma.py`)
- **Пагинация, тоталы и новые сортировки (`app/db/repo.py`, `app/main.py`, `app/tma/`)**:
  - В `app/db/repo.py` выделен `_build_catalog_where`, добавлены `count_items_catalog`, `get_status_counts_by_tab` и поддержка `offset` + 3 новых сортировок (`updated`, `year`, `title`) в `list_items_catalog`.
  - В `GET /api/items` добавлены `offset`, `total`, `has_more` и `status_counts`; на фронтенде включена загрузка порциями по 100 записей (`CATALOG_PAGE_SIZE`), кнопка `#loadMoreBar`, автоподгрузка через `IntersectionObserver` и ускорение длинных списков через `content-visibility: auto`.
- **Мгновенный захват, Hero Transitions и Pull-to-Refresh (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - Добавлен глобальный `paste` (`Ctrl+V` / `⌘V`) и перетаскивание ссылок/текста на окно (`#globalDropOverlay`, `quickIngestFromDropOrPaste`) с живым статус-тостом `#liveToast` и кнопкой «Открыть».
  - Внедрены Hero View Transitions (`active-poster` между обложкой в каталоге и `.drawer-poster` в `Detail Drawer`) и мобильный жест Pull-to-Refresh (`#pullRefreshIndicator`, `initPullToRefresh`).
- **Telegram Mini Apps Bot API 8.0+ и PWA (`app/tma/app.js`, `app/tma/sw.js`)**:
  - Добавлены учёт `safeAreaInset` / `contentSafeAreaInset` (`syncTmaSafeArea`), переключатель полноэкранного режима (`requestFullscreen`), ярлык на главный экран (`addToHomeScreen`) и синхронизация темы/видов по категориям через `tg.CloudStorage`.
  - Service Worker (`sw.js`) и версии статических ассетов в `index.html` обновлены до `v30`.

### 2026-11-19 (v29) — Этап 4 UI/UX: Мультивыбор (Bulk Actions), редакционные «Итоги и дневник» (`/api/stats`) и PWA + Web Share Target (`app/db/repo.py`, `app/main.py`, `app/tma/`, `tests/test_stage6_tma.py`)
- **Бэкенд массовых операций и статистики (`app/db/repo.py`, `app/main.py`)**:
  - Добавлена функция `bulk_update_items` и эндпоинт `POST /api/items/bulk` (`BulkItemsPayload`) для смены статуса, добавления тега с пересборкой `items_fts` и массового удаления до 200 записей.
  - Добавлена функция `get_catalog_stats` и эндпоинт `GET /api/stats?year=` с KPI-метриками, разбивкой по 5 категориям, гистограммой оценок `1–10`, активностью по месяцам, топ-8 тегов и хронологическим дневником завершённых/оценённых записей.
  - Зарегистрирован MIME-тип `application/manifest+json` для `.webmanifest`.
- **Мультивыбор и плавающая панель Bulk Actions (`app/tma/`)**:
  - Во все 4 режима карточек (`list`, `cards`, `posters`, `kanban`) добавлены чекбоксы мультивыбора (hover на ПК, долгий тап `450ms` на мобильном, `X` / `Shift+клик` / `Ctrl+A` / `Esc`), плавающая панель `#bulkActionBar` со сменой статуса, добавлением тега и 2-шаговым удалением.
- **Раздел «Итоги и дневник» (`?view=stats`)**:
  - Добавлена вкладка «Итоги» в сайдбар и 5-кнопочную мобильную нижнюю панель с фильтром по годам, кликабельными KPI-карточками, гистограммой оценок, графиком по месяцам, прогресс-барами категорий/тегов и лентой дневника с открытием карточек.
- **PWA и Web Share Target (`manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`)**:
  - Настроены установка PWA на домашний экран (`manifest.webmanifest`, network-first `sw.js` только для `/tma/`, синхронизация `<meta name="theme-color">`, `beforeinstallprompt`) и системное меню «Поделиться» (`share_target` -> автоподстановка ссылки в шторку «Новая запись» после авторизации). Версия ассетов обновлена до `?v=29`.

### 2026-11-19 (v28) — Этап 3 UI/UX + Бэкенд-поиск: Inbox Triage, Keyboard-First UX, Умные списки, FTS5 + мульти-теги, URL-синк и Global Cmd+K (`app/db/repo.py`, `app/main.py`, `app/tma/`, `tests/test_stage6_tma.py`)
- **Умный поиск и мульти-теги без SQL-миграций (`app/db/repo.py`, `app/main.py`)**:
  - В `sync_item_fts` и `update_item_fields` добавлена индексация личных заметок (`meta.user_note`) в `items_fts`.
  - В `list_items_catalog` добавлен безопасный префиксный FTS5-поиск по Unicode-токенам (`_build_fts_prefix_query`), поиск по `#тег`, фильтрация по нескольким тегам через запятую с логикой AND (`tag=a,b`), а также 5 умных представлений (`smart`: `top_planned`, `favorites`, `noted`, `unrated_done`, `attention`), проброшенных в `GET /api/items`.
- **Inbox Triage и улучшенная кнопка «Мне повезёт» (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - В панели статусов появилась кнопка `⚡ Разобрать (N)` (и клавиша `T`), запускающая пошаговый разбор очереди `inbox` прямо в шторке с прогресс-баром, автопереходом после смены статуса/удаления, пропуском (`S`) и экраном завершения серии.
  - В шапке шторки при запуске «Мне повезёт» (клавиша `L`) появляется кнопка `🎲 Ещё`, подбирающая следующую случайную запись без повторов до обхода текущего пула.
- **Keyboard-First UX, Умные списки, Global Cmd+K и URL-синхронизация**:
  - Добавлена секция `#sidebarSmartViews` (и блок в мобильной шторке фильтров), баннер активного списка `#activeSmartBanner`, мульти-выбор тегов с крестиком `×` на активных чипах.
  - Реализованы горячие клавиши каталога (`j`/`k`/`↑`/`↓` с подсветкой `.kb-focused`, `Enter`, `t`, `l`, `/`, `n`, `⌘K`, `?`) и карточки (`1–4`/`0`, `e`, `m`, `s`, `←`/`→`, `Esc`) + модальная шпаргалка `#shortcutsOverlay`.
  - Палитра `Cmd+K` дополнена живым фоновым запросом `/api/items?q=...&limit=12` с дедупликацией результатов из всей базы (открытие любой карточки через `/api/items/{id}`).
  - Все активные фильтры и открытая карточка (`?view&tab&smart&status&tags&q&sort&item`) синхронизируются с History API и кнопками «Назад/Вперёд» (`popstate`), а статические ассеты обновлены до `?v=28`.

### 2026-11-19 (v27) — Этап 2 UI/UX + Swipe 2.0: вид «Постеры / Полка», контент-зависимые карточки, антиква Literata и двухступенчатые свайпы (`app/tma/`, `tests/test_stage6_tma.py`)
- **4-й режим отображения «Постеры / Полка» и память вида по категориям (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - Добавлен режим `posters` (`renderPosterCard`) в переключатель видов на десктопе, мобильный цикл, шторку фильтров и `Cmd+K`.
  - Для фильмов/книг выводится сетка обложек `2:3` с капсулой рейтинга и кнопкой статуса в углах + hover-панелью на ПК; для YouTube — широкая галерея `16:9`; для записей без обложки — типографическая карточка `.poster-fallback-cover`.
  - Внедрена память вида для каждой категории в `localStorage` (`sb_view_modes_by_tab_v1`, `getViewModeForTab` / `saveViewModeForTab`): по умолчанию `Кино` и `Книги` открываются в «Постерах», `YouTube` — в «Карточках», `Статьи` и `Идеи` — в «Списке».
- **Контент-зависимые карточки и редакционная типографика (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - Подключена кириллическая антиква **Literata** (`display=swap` с системным фолбэком) для `--font-serif`.
  - Для видео YouTube во всех режимах используется `16:9` превью с play-бейджем (`.poster-video`, `.card-video-thumb`, `.drawer-video-hero`).
  - У текстовых заметок (`idea`, `post`, `article` без обложки) убраны пустые вертикальные прямоугольники постеров — в списке показывается компактный бейдж типа/источника (`.list-type-badge`) и 2-строчный сниппет описания (`.list-summary-snippet`), в карточках — `.card-eyebrow`, на Канбане — `.kanban-snippet`.
  - В `Detail Drawer` и строках списка добавлены метаданные по типу контента: количество страниц (`meta.page_count`) для книг, домен и расчёт примерного времени чтения (`estimateReadingMinutes`) для статей и постов.
- **Swipe 2.0 в мобильном режиме «Список» (`app/tma/styles.css`, `app/tma/app.js`)**:
  - Внедрены двухступенчатые свайпы с фиксируемыми лотками (`.swipe-tray-left` / `.swipe-tray-right`, `±148px`): короткий свайп вправо (`>= 52px`) открывает 2 контекстные кнопки статусов (`getSwipeRightActions`), короткий свайп влево — кнопки «Оценка» (открывает `#ratingPopover`) и «Удалить».
  - Глубокий свайп (`>= max(175px, 48% ширины)`) плавно расширяет главную кнопку (`.full-armed`) с тактильным откликом `haptic("medium")` и при отпускании сразу меняет статус (вправо) или удаляет с Undo (влево). Добавлены `touch-action: pan-y`, авто-закрытие открытой панели и защита от ложного клика (`suppressSwipeClickUntil`).
- Версии кэша ассетов в `app/tma/index.html` подняты до `?v=27`, обновлён контрактный тест `test_tma_static_ui_contract` в `tests/test_stage6_tma.py`.

### 2026-11-19 (v26) — Этап 1 UI/UX: визуальная разгрузка, мобильный/TMA-комфорт и тактильные микро-взаимодействия (`app/tma/`, `tests/test_stage6_tma.py`)
- **Визуальная разгрузка карточек и списка (`app/tma/styles.css`)**:
  - Карточки во всех режимах переведены на чистый фон `--surface` с цветной акцентной полосой категории `3px` слева (`--cat-accent-color` для светлой и тёмной тем) вместо полной пастельной заливки 6 цветами.
  - Облегчены бейджи рейтингов и сервисов (убраны лишние тени и массивность шильдиков без скрытия самих источников).
  - На десктопе (`@media (hover: hover) and (pointer: fine)`) кнопка удаления в «Списке», «Карточках» и «Канбане» скрыта до наведения/фокуса (`opacity: 0` → `1` на `:hover` / `:focus-within`), не нарушая ровные столбцы кнопок статуса и оценки.
- **Удаление дубликатов и мобильный/TMA-комфорт (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - Убран дублирующийся десктопный `<select id="statusFilterSelect">` — единственным фильтром статуса остаётся полоса `#statusPillsBar` со счётчиками.
  - Добавлен `auto-hide` верхней панели `.topbar` (`.topbar-hidden`) при скролле вниз на мобильных устройствах и компактный режим внутри Telegram Mini App (`html.is-tma`, скрытие дубля бренда/эмблемы).
  - В мобильном режиме «Список» убран громоздкий `.list-mobile-footer` с корзиной: статус и оценка перенесены в компактную строку `.list-mobile-actions` внутри `.list-main`.
  - Под свайпами строк списка (`.swipe-row-wrap`) добавлены цветные action-подложки (`.swipe-track-left` — смена статуса, `.swipe-track-right` — удаление) и тактильный отклик `haptic("medium")` при достижении порога `75px`.
- **Тактильные микро-взаимодействия, Detail Drawer и Empty State (`app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)**:
  - Нативный `<select>` оценки на карточках и в списке заменён на 1-тап кнопку и поповер сетки `1–10` (`#ratingPopover`) по аналогии со статус-поповером.
  - В `Detail Drawer` нативные `<select>` заменены на кнопки-пилюли статуса (`.drawer-status-pill`) и 1-тап шкалу оценки `1–10` (`.drawer-rate-btn`), добавлено отображение даты добавления (`formatAddedDate`).
  - Реализовано автосохранение личной заметки (`#drawerNoteInput` с debounce 650ms, сохранением при уходе фокуса/листании/закрытии/`pagehide` и индикатором `#drawerNoteStatus`) и точечное обновление шторки (`syncDetailDrawerInPlace`) без сброса скролла и прерывания запущенного YouTube-плеера.
  - Обновлён `#emptyState` (`renderEmptyState`) с интерактивными CTA-кнопками «Сбросить фильтры» и «+ Добавить запись».
- Версии кэша ассетов в `app/tma/index.html` подняты до `?v=26`, добавлен тест контракта `test_tma_v26_static_ui_contract` в `tests/test_stage6_tma.py`.

### 2026-11-14 (v2) — Масштабное обновление UI/UX для Web и Mobile/TMA (`app/tma/`, `app/main.py`, `app/db/repo.py`, `app/bot/handlers.py`)
- **Быстродействие и безопасность (Уровень 1)**:
  - **Мгновенный старт из кэша и скелетоны**: в `app/tma/app.js` добавлено кэширование стартового каталога (`sb_cache_items_v1`) и тегов (`sb_cache_tags_v1`) в `localStorage` для мгновенного рендера при открытии + мерцающие `.skeleton-row` плейсхолдеры при первичной загрузке.
  - **Безопасное удаление с Undo-тостом (`#undoToast`)**: удаление карточек и оригиналов срабатывает мгновенно в UI и даёт 5 секунд на отмену («Отменить»), откладывая реальный `DELETE`-запрос (с флаш-сохранением через `keepalive` при `pagehide`).
  - **Быстрая панель статусов со счётчиками (`#statusPillsBar`) и Drag-and-Drop на Канбане**: над каталогом добавлена горизонтальная полоса статусов со счётчиками по текущей категории и кнопка `🎲 Мне повезёт`; на десктопе карточки на Канбане можно перетаскивать мышкой между колонками статусов.
  - **Мобильные жесты и листание карточек**: в `Detail Drawer`, шторке фильтров и шторке добавления реализован свайп вниз для закрытия за «ручку» (`.sheet-handle`); в режиме «Список» на телефоне поддерживается свайп строки вправо (переключение статуса) и влево (безопасное удаление с Undo), а в шапке шторки добавлены кнопки `‹` / `›` (и стрелки `←` / `→` на ПК) для листания записей.
- **Новые возможности прямо в интерфейсе (Уровень 2 + 3)**:
  - **Кнопка `+ Добавить` прямо на сайте (`POST /api/items`, `ingest_web_item`)**: добавлена кнопка в сайдбар и в мобильную шапку (плюс хоткей `N`) для создания и автообогащения фильмов, книг, ссылок YouTube/Threads/статей и заметок прямо из веба/TMA.
  - **Редактор карточки, личные заметки и теги в `Detail Drawer` (`PATCH /api/items/{id}`)**: `update_item_fields` расширен поддержкой `title_ru`, `summary`, `user_note` (в JSON `meta`) и `tags` (с пересборкой `items_fts`). В шторке доступны встроенный YouTube-плеер, разворачиваемый режим чтения полного текста (`extracted_text` из `original_messages` / `sources`) и полноэкранный просмотр постеров (Lightbox `#posterLightbox`).
  - **Command Palette (`Cmd+K` / `Ctrl+K`) и View Transitions**: добавлена палитра быстрых команд и мгновенного перехода к записям + плавное переключение видов на десктопе через `document.startViewTransition()`.
- **Мобильная и веб-полировка**:
  - В мобильной шапке (`.mobile-header-actions`) убраны дублирующая кнопка «Мне повезёт» (`#luckyBtnMobile`) и кнопка темы (`#themeToggleMobile`), 3-кнопочный переключатель видов объединён в одну циклическую кнопку `#viewModeSwitchMobile` (`Список → Карточки → Канбан`), а оставшиеся кнопки начиная с `+` прижаты к правому краю. Переключатель темы оформления (`☀️ Светлая` / `🌙 Тёмная` / `🌗 Авто (TG)`) перенесён в мобильную шторку «Фильтры и вид» (`#filtersSheetBody`).
  - На мобильных устройствах выставлен `font-size: 16px` на полях ввода во избежание авто-зума iOS, Undo Toast и нижние шторки адаптированы над `Bottom Bar` и `safe-area-inset-bottom`.
  - Версии кэша ассетов в `app/tma/index.html` подняты до `?v=25`, добавлены тесты в `tests/test_stage6_tma.py`.

### 2026-11-14 — Полные бейджи сервисов в списке, инлайн-ссылка после названия и мобильная навигация/теги (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`)
- **Бейджи сервисов и рейтингов во всех режимах (`app/tma/app.js`)**:
  - В `buildRatingsHtml` убраны ограничения `!compact`, скрывавшие `TMDB`, `Rotten Tomatoes` (когда есть ссылка `url_rt` без числового рейтинга) и «Вики» для книг, а также добавлен вывод иконок `FantLab`, `Goodreads` и `TMDB` при наличии ссылки/ID даже без числовой оценки.
  - В `renderListRow` и `renderKanbanCard` передаётся `compact: false`, чтобы режим «Список» и «Канбан» отображали тот же набор сервисов и рейтингов, что «Карточки» и «Detail Drawer».
- **Кнопка оригинальной ссылки сразу после названия (`app/tma/app.js`, `app/tma/styles.css`)**:
  - `.corner-source-pill` перенесена из правой стенки карточки внутрь заголовка (`.list-title-line`, `.card-title`, заголовок в канбане) с `display: inline-flex; vertical-align: middle`, чтобы иконка первоисточника шла сразу после названия.
- **Мобильная версия (`<= 820px`, `app/tma/index.html`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - В верхней панели вместо кнопки «Фильтры» размещён компактный селект сортировки (`#mobileSortWrap` / `#mobileSortSelect`), синхронизированный с `#sortSelect` и шторкой фильтров.
  - Верхняя строка тегов (`#tagBar`) скрыта на мобильном экране, а в нижнюю шторку кнопки «Фильтры» (`renderFiltersSheet`) добавлены разделы **«Категория»** и **«Теги»**; индикатор активных фильтров (`#mobileFilterDot`) перенесён на кнопку «Фильтры» в нижней панели.
  - Теги на карточках в мобильной версии (в режимах «Список» и «Карточки») собираются без обрезки до 4 штук (`collectItemTags`), автоматически укладываются в 1 строку, при переполнении показывают пилюлю `...` и по клику разворачиваются в 2+ строки (`applyMobileSingleLineTags`).
  - Версии кэша ассетов в `app/tma/index.html` подняты до `?v=23`.

### 2026-11-13 (v4) — Исправление распознавания многострочных шаринг-ссылок с Кинопоиска (`app/pipeline/movies.py`, `app/bot/handlers.py`, `tests/test_stage2_movies.py`)
- **Многострочный шаринг и SEO-заголовки (`app/pipeline/movies.py`, `app/bot/handlers.py`)**:
  - В `app/bot/handlers.py` (`_handle_movie_text`) в `search_movie_candidates` теперь передаётся полный `raw_text=text` (а не только первая строка `query`), чтобы `parse_direct_media_ids` видел ссылку на Кинопоиск/IMDb/TMDB на второй строке сообщения при шаринге из браузера.
  - В ветке прямых ссылок топика `movies` в `_handle_movie_text` теперь пробрасываются `source_url=url` и `source_type=source_type`, благодаря чему ссылка на Кинопоиск сохраняется в `item_sources` карточки.
  - В `app/pipeline/movies.py` (`parse_title_and_year`) добавлена очистка SEO-хвостов Кинопоиска/IMDb/TMDB (`(сериал, 1 сезон, все серии), 2026 — описание, интересные факты — Кинопоиск`, `фильм, 2020, дата выхода трейлеры актеры отзывы описание на Кинопоиске`) с извлечением чистого названия и года, а в `search_movie_candidates` — сохранение `kp_id` на кандидатах текстового фолбэка (когда нового сериала ещё нет в Wikidata).
- **Восстановление записей в Turso БД и тесты**:
  - В production БД дообогащены записи `63` («Дом на другой стороне»), `64` («Случай в Кеттеринге»), `65` («Харри Холе») и `66` («К востоку от Эдема») и восстановлены `source_url` в `item_sources` для записей `63–67`.
  - В `tests/test_stage2_movies.py` добавлены юнит-тесты `test_parse_kinopoisk_share_seo_titles` и `test_multiline_kinopoisk_link_preserves_kp_id_and_source_url` (все 16 тестов пройдены).

### 2026-11-13 (v3) — Выравнивание столбцов кнопок и отступ перед корзиной в режиме «Список» (`app/tma/styles.css`, `app/tma/index.html`)
- **Ровные столбцы кнопок (`app/tma/styles.css`)**:
  - В `.card-actions.list-actions` (десктопный список) и `.list-mobile-footer` (мобильный список) заданы фиксированные размеры пилюлям статуса (`128px` на ПК / `118px` на телефоне) и оценки (`96px` на ПК / `88px` на телефоне) с выравниванием шеврона вправо (`margin-left: auto`). Теперь кнопки разных статусов («Входящие», «Готово», «В процессе» и др.) и оценок идут строго одна под другой во всех строках.
- **Отступ перед корзиной в режиме «Список»**:
  - Для `.card-actions.list-actions .card-actions-right` добавлен `margin-left: 10px` (в дополнение к базовому `gap: 6px`), отделяющий кнопку удаления от остальных контролов.
  - Версии кэша ассетов в `app/tma/index.html` подняты до `?v=22`.

### 2026-11-13 (v2) — Перенос ссылки на пост в Telegram из Каталога в Оригиналы (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`, `app/main.py`)
- **Каталог (`app/tma/app.js`)**:
  - Убрана кнопка-ссылка на сообщение в Telegram (`buildTelegramMessageLink`) со всех карточек/строк Каталога (`buildCardActionsHtml` в режимах «Список», «Карточки», «Канбан») и из детальной шторки (`renderDetailDrawer`), так как для записей, извлечённых из подборок, `tg_message_id` не всегда привязывался и кнопка была лишней в каталоге.
- **Оригиналы (`app/tma/app.js`, `app/tma/styles.css`, `app/main.py`)**:
  - В `/api/originals` добавлено поле `tg_chat_id` (и сохраняется в `state.tgChatId` в `loadOriginals`), чтобы ссылка на сообщение работала и при прямом открытии раздела «Оригиналы».
  - В `renderOriginals` в правый нижний угол (`.orig-footer` / `.orig-tg-link`) добавлена кнопка с иконкой Telegram, ведущая напрямую на исходный пост в чате Telegram (`https://t.me/c/...`).
  - Версии кэша ассетов в `app/tma/index.html` подняты до `?v=21`.

### 2026-11-13 — Отображение тегов в режиме «Список» и повышение надёжности ИИ-тегирования (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`, `app/clients/groq_llm.py`, `app/bot/handlers.py`)
- **Витрина Notes (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`)**:
  - В компактном режиме по умолчанию «Список» (`renderListRow`) добавлен вывод тегов и жанров (`.list-tags` / `.list-tag-pill`, до 4 кликабельных `#тегов` в строке). Ранее теги отображались только в режиме «Карточки» и в детальной шторке (`Detail Drawer`), из-за чего у новых статей и постов (включая свитера UNIQLO) в списке не было видно присвоенных ИИ тегов.
  - Версии кэша ассетов в `app/tma/index.html` подняты до `?v=20`.
- **Надёжность генерации тегов через Groq LLM (`app/clients/groq_llm.py`, `app/bot/handlers.py`, `tests/test_stage4_links.py`)**:
  - В `GroqLLMClient.summarize_and_tag` добавлен `accept`-фильтр на непустые `tags`: если основная модель вернула пустой массив или пропустила поле `tags`, автоматически задействуются fallback-модели.
  - Добавлена нормализация тегов (`normalize_llm_tags`: поддержка списка и строки через запятую, очистка `#`, дедупликация) и фолбэк-извлечение `#хештегов` из текста (`extract_hashtags`).
  - В `app/bot/handlers.py` исправлена обработка коротких заметок/идей (`<= 80` символов): LLM теперь вызывается для подбора тегов при длине от 5 символов (не раздувая при этом сам заголовок/текст короткой заметки).
  - При обработке ссылок в LLM теперь передаётся и пользовательский комментарий рядом со ссылкой, а русскоязычные ИИ-теги приоритетно объединяются с тегами YouTube и хештегами.

### 2026-11-12 — Редизайн витрины Notes в стиле «Warm Editorial Paper» и оптимизация скорости (`app/db/client.py`, `app/db/repo.py`, `app/tma/index.html`, `app/tma/styles.css`, `app/tma/app.js`)
- **Ускорение загрузки каталога и поиска (`app/db/client.py`, `app/db/repo.py`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - В `TursoHttpConnection` добавлено переиспользование thread-local `httpx.Client` с keep-alive пулом соединений (вместо открытия и закрытия нового TLS-соединения к Turso на каждый запрос).
  - В `repo.list_items_catalog` устранён N+1 запрос: вместо цикла `get_item()` на каждую запись все `item_tags` и `item_sources` догружаются двумя батч-запросами `WHERE item_id IN (...)` (суммарно ~3 HTTP-запроса вместо ~241); в `get_item()` объединено чтение `genres` и `tags`.
  - В `app/tma/app.js` добавлена отмена устаревших параллельных fetch-запросов через `AbortController` при быстром поиске/переключении вкладок, а в `app/tma/styles.css` убран тяжёлый `backdrop-filter: blur(...)` с `.topbar` и `.bottom-bar`.
- **Визуальный стиль «Warm Editorial Paper» + цвета категорий + Светлая/Тёмная тема + TG-тема**:
  - Внедрена тёплая бумажная палитра (`#FBF8F3` / `#1C1917`) с тёмным режимом «Чернила» (`#171513` / `#F4EFE6`), антиквенными заголовками и сохранены фирменные пастельные цвета карточек/строк по категориям (`.cat-movie`, `.cat-series`, `.cat-book`, `.cat-video`, `.cat-article`, `.cat-idea`/`.cat-post`) + их тёмные оттенки для ночной темы.
  - Переключатель тем (`Бумага` / `Чернила`) в веб-версии и автоматическая синхронизация с темой Telegram Mini App (`tg.colorScheme`, `themeChanged`, `setHeaderColor`, `setBackgroundColor`) с возможностью ручного переключения.
- **Вид по умолчанию `list` и 3 режима отображения (исправлен Канбан)**:
  - Переключатель режимов: **«Список»** (по умолчанию), **«Карточки»** и **«Канбан»** (с сохранением выбора в `localStorage`).
  - Исправлен Канбан на десктопе: расширен `.catalog-container.kanban-wide`, колонки переведены на отзывчивую сетку (4 колонки, 5-я колонка `Брошено` показывается только при наличии таких записей) и добавлены `min-width: 0; max-width: 100%; overflow: hidden; overflow-wrap: anywhere` на `.kanban-col` / `.kanban-card`, чтобы карточки не разъезжались вбок.
- **Умная навигация (Сайдбар + Bottom Bar) и Детальная шторка (Detail Drawer)**:
  - На десктопе категории и разделы вынесены в левый сайдбар (`248px`), на мобильных устройствах / в TMA добавлена нижняя панель навигации (`Bottom Bar`) и выдвижная шторка фильтров (`Filters Sheet`).
  - По клику на любую строку или карточку открывается **Detail Drawer** с полным описанием, тегами, рейтингами, ссылкой на чат Telegram, редактированием и подтверждением удаления (`tg.BackButton` поддержан).
- **Кнопки в стиле «Apple Liquid Glass» + векторные шильдики рейтингов и Telegram (Вариант 5)**:
  - Кнопки действий на карточках, строках списка, канбане и в Detail Drawer оформлены как полупрозрачные «стеклянные» пилюли (`.liquid-pill` со спекулярным верхним бликом, лёгкой тенью и тактильным нажатием без тяжёлого blur при скролле).
  - Системные эмодзи на элементах управления и бейджах заменены на чёткие векторные SVG: кнопка статуса открывает кастомное выпадающее меню (`.liquid-menu` / `#statusPopover`) с векторными пиктограммами перед каждым названием статуса, оценки в выпадающем списке отображаются одной цифрой (`10`–`1` без `/10`), а на рейтингах и кнопках чата используются фирменные шильдики (`.brand-imdb`, `.brand-kp`, `.brand-tmdb`, `.brand-rt`, `.brand-fl`, `.brand-gr`, `.brand-wiki`) и иконка Telegram (на карточках — компактная круглая кнопка без текста).
- **Мобильная вёрстка списка (макс. 2 ряда), скрытие авторов соцпостов и кнопка оригинала в углу (`app/tma/styles.css`, `app/tma/app.js`)**:
  - На мобильных (`<= 820px`) панель кнопок `.list-mobile-footer` вынесена на всю ширину карточки под основным блоком, чтобы `[Статус ▾] [Оценка ▾] [✈] [🗑]` всегда помещались в один нижний ряд без «лесенки».
  - У постов из соцсетей (`post`, `idea`, а также авторов-хэндлов `@...`) скрыт автор поста (`shouldShowCreator`), при этом у фильмов/сериалов и книг режиссёр/автор сохраняется.
  - Ссылка на первоисточник (`Threads`, `YouTube` и т. д.) перенесена из строки рейтингов/бейджей в компактную Liquid Glass мини-кнопку `.corner-source-pill` в правом верхнем углу на уровне заголовка (во всех трёх режимах — Список, Карточки, Канбан), убирая лишний ряд бейджей у постов; полные бейджи источников сохранены в Detail Drawer (`includeSources: true`).
- Версия кэша ассетов в `app/tma/index.html` поднята до `?v=19`. Изменения проверены и отправлены в репозиторий/Render.

### 2026-11-11 — Исправление распознавания кинопостов, переименование витрины в Notes, адаптивный список тегов (`app/pipeline/movies.py`, `app/clients/groq_llm.py`, `app/bot/handlers.py`, `app/tma/`)
- **Пайплайн кино и сериалов (`app/pipeline/movies.py`, `app/clients/groq_llm.py`, `app/bot/handlers.py`)**:
  - Исправлена проблема распознавания постов с украинскими/русскими названиями и латинскими оригинальными именами в скобках или подзаголовках.
  - В `GroqLLMClient.extract_media_list` prompt доработан: модель извлекает как `title` (название из поста без дословного машинного перевода на несуществующий английский), так и `title_orig` (оригинальное название на латинице, если оно указано в скобках вроде `(Hollow Trees)` или известно по актерам/режиссеру, e.g. `DreamQuil`, `The Magic Faraway Tree`).
  - В `movies_pipeline.search_movie_candidates` добавлен многоуровневый умный поиск в TMDB:
    1. Поиск `clean_query` с годом;
    2. Поиск по `title_orig` с годом;
    3. Авто-извлечение оригинального названия из круглых скобок `(Original Title)`;
    4. Отсечение подзаголовков после знаков препинания (`.`, `:`, `-`);
    5. Фолбэк-поиск без года (компенсирует сдвиги релизов на 1-2 года);
    6. Фолбэк-поиск в Wikidata.
  - В `is_unambiguous_match` добавлена авто-идентификация кандидата при точном совпадении `title_orig`.
  - В продакшн-базе данных Turso успешно отремонтированы и обогащены 3 последних проблемных поста:
    - **ID 45**: `ДримКвил. Корпорация грез` (`DreamQuil`, 2026, реж. Alex Prager, постер TMDB, жанры, статус `ok`);
    - **ID 49**: `Hollow Trees` (`Hollow Trees`, 2026, реж. Cathal Fitzpatrick, постер TMDB, жанры, статус `ok`);
    - **ID 60**: `Вверх по волшебному дереву` (`The Magic Faraway Tree`, 2026, реж. Бен Грегор, постер TMDB, жанры, статус `ok`).
- **Ребрендинг сайта в «Notes» (`app/tma/index.html`, `app/main.py`)**:
  - Заголовок страницы изменён на `<title>Notes</title>`, логотип в шапке `<h1>Notes</h1>` с иконкой `📝` (соответствует названию Telegram-форума `Notes📎`).
  - FastAPI документация/приложение обновлено: `Personal DB — Notes`.
- **Адаптивный список тегов и жанров (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`)**:
  - Ограничено количество видимых инлайн-тегов: 7 на мобильных устройствах (`<= 640px`) и 12 на десктопе.
  - Все остальные теги сворачиваются в аккуратный селект `Ещё (N)...`.
  - Если выбран тег из выпадающего списка, он автоматически выносится в видимый инлайн-ряд как активный чип.
  - Повторный клик по активному чипу теперь снимает фильтрацию.
  - Версии кэша ассетов подняты до `?v=13`.

### 2026-11-10 — Сообщения пользователя в Telegram не удаляются/не редактируются, подтверждение через реакцию 👍 (`app/bot/handlers.py`, `app/bot/telegram_api.py`, `app/main.py`)
- **Поведение в Telegram (`app/bot/handlers.py`, `app/bot/telegram_api.py`)**:
  - Бот больше **не удаляет** и **не подменяет** сообщения пользователя в Telegram (`tg.delete_message` полностью убран из обработчиков входящих сообщений).
  - Бот больше **не отправляет** свои громоздкие карточки сообщений в чат Telegram (`_publish_and_replace`).
  - Вместо отправки сообщений бот ставит на сообщение пользователя быструю и незаметную реакцию `👍` через Telegram API `setMessageReaction` (`TelegramClient.set_message_reaction`), подтверждая, что запись успешно принята, обогащена и сохранена.
  - Поле `tg_message_id` в таблице `items` теперь сохраняет ID оригинального сообщения пользователя, благодаря чему кнопка `💬 В чате` на сайте открывает исходное сообщение пользователя в Telegram.
- **Изоляция веб-операций (`app/main.py`)**:
  - При смене статуса или пользовательской оценки на сайте (`PATCH /api/items/{id}`) бот больше не пытается редактировать сообщения в Telegram.
  - При удалении карточки из каталога или оригинала (`DELETE /api/items/{id}`, `DELETE /api/originals/{id}`) сообщения пользователя в Telegram не удаляются (вся работа с карточками и каталогом происходит строго на сайте).

### 2026-11-08 — Ограничение высоты карточек и устранение растягивания сетки (`app/tma/styles.css`, `app/tma/index.html`)
- **Сетка карточек (`.catalog-grid`)**:
  - Добавлено свойство `align-items: start;`: карточки в одном ряду больше не растягиваются на всю высоту соседних длинных карточек, каждый элемент сохраняет свою естественную компактную форму.
- **Ограничение размера длинных карточек («📥 Оригиналы» и «🗂 Каталог»)**:
  - Карточки оригиналов (`.orig-card`) ограничены максимальной высотой `max-height: 440px`.
  - Длинный исходный текст (`.orig-raw-text`) ограничен высотой `max-height: 130px` (или `280px` при отсутствии извлечённого текста) с внутренней плавной прокруткой.
  - Блок извлечённого текста из источника (`.orig-extracted-box` / `.orig-extracted-text`) ограничен `max-height: 230px` с тонкой кастомной полосой прокрутки, предотвращая превращение карточки в километровый столбец.
  - Развёрнутый текст описания в каталоге (`.summary-text.expanded`) также ограничен `max-height: 180px` с вертикальным скроллом.
  - Добавлены тонкие адаптивные скроллбары (`::-webkit-scrollbar`), гармонично вписывающиеся в светлый дизайн.

### 2026-11-08 — Пиктограммы сервисов вместо кнопки «Источник» на сайте и в Telegram (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`, `app/bot/keyboards.py`)
- **Сайт каталога и архив оригиналов (`app/tma/app.js`, `app/tma/styles.css`, `app/tma/index.html`)**:
  - Убрано безликое слово «Источник» / «Открыть ссылку»: вместо него генерируется аккуратная пиктограмма сервиса с векторным SVG-логотипом и названием источника (`buildSourceBadgeHtml`).
  - Поддерживаются аутентичные пиктограммы для платформ: **Threads** (официальный swirl `@`), **YouTube** (красный знак воспроизведения), **Instagram** (камера), **Telegram** (самолётик), **X / Twitter** (логотип 𝕏), **Reddit** (Snoo), **GitHub** (Octocat), **TikTok**, **Medium**, **Википедия**. Для остальных сайтов и статей отображается аккуратная иконка глобуса и домен (например, `forbes.com`, `theguardian.com`). Исключены любые российские сервисы.
  - Класс `.source-badge` стилизован с мягким ховером, плавной подсветкой и идеальным выравниванием SVG-иконок.
- **Telegram Inline-кнопки (`app/bot/keyboards.py`)**:
  - Вместо текста `🔗 Источник` кнопки под карточками в Telegram теперь также выводят название и пиктограмму конкретного сервиса (например, `🧵 Threads`, `▶️ YouTube`, `📸 Instagram`, `🌐 {domain}`).

### 2026-11-08 — Смена пароля администратора и отзыв старого ключа (`app/main.py`, `.env`, `app/tma/app.js`, `tests/test_stage6_tma.py`)
- **Ротация пароля веб-доступа (`.env`, `app/main.py`)**:
  - Установлен новый независимый пароль администратора `WEB_ADMIN_PASSWORD=sb_624a089197b933a0`.
  - Старый ключ вебхука больше не принимается для входа на сайт (он остаётся только для защиты входящих запросов Telegram Bot API).
  - При обнаружении 401 Unauthorized клиентская витрина `app.js` автоматически очищает устаревший ключ из `localStorage` браузера и отображает окно ввода нового пароля.

### 2026-11-08 — Форма логина и пароля с автосохранением в менеджеры паролей (`app/main.py`, `app/config.py`, `app/tma/`, `scripts/push_and_deploy.py`, `tests/test_stage6_tma.py`)
- **Форма входа для менеджеров паролей (Google Passwords, Apple Keychain, Bitwarden) (`app/tma/index.html`, `app/tma/app.js`)**:
  - В модальное окно авторизации добавлена стандартная семантическая HTML-форма (`method="post" action="/api/login"`) с полями логина (`autocomplete="username"`, значение по умолчанию `admin`) и пароля (`autocomplete="current-password"`).
  - При отправке формы браузер и системные менеджеры паролей (Google Chrome, Safari, Edge) перехватывают успешный ответ и предлагают сохранить связку `Логин + Пароль` в одно нажатие.
- **Эндпоинт `/api/login` и cookie-авторизация (`app/main.py`, `app/config.py`)**:
  - Добавлен роут `POST /api/login` (`LoginPayload`), сверяющий логин и пароль через `hmac.compare_digest`.
  - При успешном входе сервер устанавливает защищённую cookie `sb_access_key` на 1 год (`SameSite=Lax`, `Secure=True`), благодаря чему на телефоне и компьютере вход сохраняется автоматически.
  - В `app/config.py` добавлены настройки `web_admin_username` (по умолчанию `admin`) и `web_admin_password` (с автоматическим фолбэком на мастер-ключ `telegram_webhook_secret`).
- **Синхронизация деплоя и тесты (`scripts/push_and_deploy.py`, `tests/test_stage6_tma.py`)**:
  - В `push_and_deploy.py` добавлены переменные `WEB_ADMIN_USERNAME` и `WEB_ADMIN_PASSWORD`.
  - Добавлены модульные тесты для `/api/login`: успешная авторизация с генерацией cookie (200), неверный пароль (401), неверный логин (401).

### 2026-11-08 — Устранение уязвимостей безопасности: закрытие публичного доступа к витрине и защита Webhook (`app/main.py`, `app/config.py`, `app/tma/`, `scripts/push_and_deploy.py`, `tests/test_stage6_tma.py`)
- **Закрытие публичного доступа в `app/main.py` (`require_tma_auth`)**:
  - Убран анонимный обход авторизации для браузера на всех роутах каталога и оригиналов (`GET /api/items`, `GET /api/tags`, `GET /api/originals`, `PATCH /api/items/{id}`, `DELETE ...`).
  - Все неавторизованные запросы извне теперь строго отклоняются с кодом `401 Unauthorized`.
  - Вход через браузер защищён секретным ключом: проверяются заголовки `X-Access-Key`, `Authorization: Bearer <key>`, query-параметр `?key=<key>` или cookie `sb_access_key`. Сравнение выполняется в константном времени (`hmac.compare_digest`) для защиты от timing attacks.
  - Вход внутри Telegram (Telegram Mini App) по-прежнему работает бесшовно через HMAC-SHA256 подпись `initData` с проверкой вайтлиста `ALLOWED_TG_USER_ID`. Посторонние Telegram-пользователи получают `403 Forbidden`.
- **Защита веб-интерфейса витрины (`app/tma/index.html`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - Добавлено модальное окно авторизации с полем ввода ключа доступа (`#authModal`), если пользователь открывает сайт в обычном браузере без ключа.
  - Поддержка быстрого входа по ссылке: при открытии `https://.../tma/?key=ВАШ_КЛЮЧ` ключ автоматически сохраняется в `localStorage`, а параметр `?key=` удаляется из адресной строки браузера через `history.replaceState`.
- **Защита Telegram Webhook (`app/main.py`)**:
  - Проверка заголовка `X-Telegram-Bot-Api-Secret-Token` переведена на `hmac.compare_digest` с обязательным наличием сконфигурированного секрета. Поддельные запросы отбрасываются с `403 Forbidden`.
- **Скрытие документации Swagger / OpenAPI (`app/main.py`)**:
  - В FastAPI отключены публичные эндпоинты `/docs`, `/redoc` и `/openapi.json` (`docs_url=None`, `redoc_url=None`, `openapi_url=None`), чтобы сетевые сканеры не могли исследовать структуру API сервиса.
- **Интеграционные тесты безопасности (`tests/test_stage6_tma.py`)**:
  - Добавлены 7 юнит-тестов безопасности: отклонение анонимного запроса (401), отклонение неверного ключа (401), успешный вход по X-Access-Key и ?key= (200), проверка валидного/чужого Telegram initData (200/403) и проверка секретного токена вебхука (403).

### 2026-11-08 — Комментарии автора в Threads, каскадное удаление из Оригиналов, скрытие автора в Telegram и число сезонов сериалов (`app/clients/scraper.py`, `app/clients/groq_llm.py`, `app/db/repo.py`, `app/main.py`, `app/bot/cards.py`, `app/tma/`)
- **Разбор постов Threads с названием в 1-м/закреплённом комментарии + фолбэк LLM (`app/clients/scraper.py`, `app/clients/groq_llm.py`)**:
  - В `app/clients/scraper.py` добавлена функция `fetch_threads_author_replies()`, которая запрашивает пост Threads с User-Agent `Googlebot/2.1`, извлекает ветку ответов автора поста из SSR JSON и дописывает блок `Комментарии автора поста:` к тексту поста (например, когда название сериала указано только в первом комментарии автора).
  - В `GroqLLMClient._call_json` (`app/clients/groq_llm.py`) добавлен предикат проверки непустого ответа `accept`: если первая модель (`openai/gpt-oss-120b`) возвращает пустой список `{"items": []}` на анонс/трейлер, клиент автоматически опрашивает фолбэк-модели (`openai/gpt-oss-20b`, `qwen/qwen3.8-27b`). Промпт `extract_media_list` расширен для извлечения тайтлов из трейлеров, новостей, комментариев автора и по узнаваемым персонажам/сюжету.
- **Удаление из «📥 Оригиналы» vs «🗂 Каталог» (`app/db/repo.py`, `app/main.py`, `app/tma/app.js`)**:
  - Удаление записи в разделе «📥 Оригиналы» (`DELETE /api/originals/{orig_id}`) является полным/каскадным: находит и удаляет все связанные карточки в таблице `items` (по `source_url`, `raw_text`, `tg_message_id`), удаляет сообщения бота в чате Telegram и саму запись оригинала.
  - Удаление карточки из раздела «🗂 Каталог» (`DELETE /api/items/{item_id}`): удаляет карточку **только** из витрины/каталога (`items` и `items_fts`) и удаляет сообщение в Telegram, но **не удаляет** оригинальное сообщение из `original_messages`. Исходный текст/ссылка остаётся в архиве оригиналов.
- **Скрытие автора в карточках Telegram (`app/bot/cards.py`)**:
  - Строка `👤 Автор` убрана из сообщений в Telegram (`render_card_html`), но сохранена в БД и на сайте каталога.
- **Количество сезонов у сериалов на сайте (`app/clients/tmdb.py`, `app/pipeline/movies.py`, `app/tma/app.js`)**:
  - Из TMDB API (`/tv/{id}`) извлекается `number_of_seasons` → сохраняется в `meta.seasons_count` и отображается на карточках сериалов на сайте (`📺 Сезонов: N`).

### 2026-11-08 — Компактный дизайн карточек в Telegram, кнопка удаления на сайте и мобильная карусель (`app/bot/cards.py`, `app/tma/`)
- **Telegram (`app/bot/cards.py`)**:
  - Убрана строка `Тип: ... · Статус: ... · Автор: ...` во всех категориях карточек: тип обозначается пиктограммой в заголовке (`🎬`, `📺`, `📚`, `▶️`, `📰`, `💬`, `💡`), а автор выводится лаконично (`👤 Имя`) только при его наличии.
  - Жанры оформлены мягкими плашками с разделителем: `🎭 <code>боевик</code> · <code>ужасы</code> · <code>фантастика</code>`.
- **Сайт каталога (`app/tma/app.js`, `app/tma/styles.css`, `app/main.py`, `app/db/repo.py`)**:
  - На каждую карточку в «🗂 Каталог» и «📥 Оригиналы» добавлена кнопка корзины `🗑` для удаления записей прямо с сайта (с синхронным удалением карточки в чате Telegram).
  - Исправлена горизонтальная прокрутка (тач-карусель) для вкладок категорий (`#categoryTabs`) и строки жанров/тегов (`#tagBar`) на мобильных экранах и в Telegram WebView (`overflow-x: auto`, `touch-action: pan-x`, перехват `touchmove`).

### 2026-11-08 — Активация Google Books API + YouTube Data API v3 (`app/clients/books.py`, `.env`)
- В Google Cloud проекте пользователя активирован официальный **Google Books API** (ключ `GOOGLE_BOOKS_API_KEY` и `YOUTUBE_API_KEY` синхронизированы в Render).
- В `BooksClient.search_google_books` (`app/clients/books.py`) добавлен приоритет русскоязычных изданий (`langRestrict="ru"`) с автоматическим фолбэком на все языки, если русское издание не найдено.

### 2026-11-08 — Защита Render от засыпания (Keep-Alive 24/7) и единый деплой из любого чата (`scripts/push_and_deploy.py`)
- **Автодеплой для всех чатов (`scripts/push_and_deploy.py`, `.env`)**:
  - В `.env` сохранены `GITHUB_TOKEN`, `RENDER_API_KEY`, `RENDER_SERVICE_ID`, чтобы из любого чата проекта можно было одной командой `python scripts/push_and_deploy.py` отправить коммиты в GitHub, синхронизировать переменные окружения и запустить деплой на Render без повторного запроса токенов у пользователя.
- **Встроенный само-пинг (`app/main.py`)**:
  - В `lifespan` добавлен фоновый цикл `_keep_alive_loop()`, который каждые 4 минуты (240 сек) пингует внешний URL `https://second-brain-bot-4wcq.onrender.com/healthz` через публичный роутер Render, предотвращая 15-минутный idle sleep на тарифе Render Free.
- **Внешний крон и демон (`scripts/keepalive.py`, `.github/workflows/keepalive.yml`, `scripts/deploy_render.py`)**:
  - Добавлен GitHub Actions workflow `.github/workflows/keepalive.yml` (пинг каждые 5 минут снаружи) и скрипт `scripts/keepalive.py` для фонового поддержания инстанса в горячем состоянии.

### 2026-11-07 — Архив «Оригиналы» и улучшенный разбор Threads/Instagram + КП ссылки
- **База данных (`app/db/migrations/002_originals.sql`, `app/db/repo.py`)**:
  - Добавлена таблица `original_messages` для сохранения всех исходных сообщений пользователя (`raw_text`, `topic_slug`, `source_url`, `source_type`, `author`, `extracted_text`, `created_at`) с автоматическим бэкфиллом из существующих `items`.
  - В `repo.py` добавлены `create_original_message` и `list_original_messages` (с фильтрацией по топику и поиском по тексту/автору/ссылке).
- **Скрапер и обработчики (`app/clients/scraper.py`, `app/bot/handlers.py`, `app/clients/groq_llm.py`, `app/utils/urls.py`)**:
  - Улучшено извлечение текста и автора из постов Threads/Instagram (разбор JSON-LD, очистка заголовков `Threads`/`Instagram`, фолбэк для закрытых страниц).
  - Очистка трекинговых параметров `xmt` и `slof` в `app/utils/urls.py`.
  - Каждое входящее сообщение теперь автоматически логируется в `original_messages` через `_record_original_message`.
  - Карточки статей/постов/видео не выводят кино-рейтинг КП (`app/bot/cards.py`, `app/tma/app.js`), а для фильмов/сериалов без `kp_id` формируется поисковая ссылка на Кинопоиск (`kp_query=...`).
- **Витрина TMA (`app/main.py`, `app/tma/index.html`, `app/tma/app.js`, `app/tma/styles.css`)**:
  - Добавлен эндпоинт `GET /api/originals` и переключатель **«🗂 Каталог» / «📝 Оригиналы»** в шапке витрины.
  - Открыт доступ к чтению и управлению витриной как внутри Telegram Mini App (`initData`), так и напрямую по ссылке в браузере.

### 2026-11-07 — Переезд в облако Turso + Render и кнопка «Каталог»
- **Turso Cloud DB (`app/db/client.py`, `scripts/sync_local_to_turso.py`)**:
  - Реализован `TursoHttpConnection` поверх HTTP API Turso (`/v2/pipeline`).
  - Локальная база синхронизирована с кластером `libsql://second-brain-vlad2582.aws-eu-central-1.turso.io`.
- **Render Cloud Deployment (`Dockerfile`, `scripts/deploy_render.py`, `scripts/set_webhook.py`)**:
  - Код опубликован в `https://github.com/bot011235/second-brain-bot` и развёрнут в Render (`https://second-brain-bot-4wcq.onrender.com`).
  - Настроен Telegram Webhook и кнопка меню бота «Каталог», а также закреплена кнопка «🗂 Открыть Каталог» в топике `General` группы `Notes📎`.
