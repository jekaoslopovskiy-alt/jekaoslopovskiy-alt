<div align="center">

# ApapopeStudio

**Full-Stack & AI Engineer · AI Product & Automation Engineer**  
`Python` · `TypeScript / Next.js` · `Rust` · `FinTech` · `GovTech` · `OSINT`

[![Telegram](https://img.shields.io/badge/Telegram-@apapore-2CA5E0?style=flat-square&logo=telegram&logoColor=white)](https://t.me/apapore)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5%2B-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Systems-000000?style=flat-square&logo=rust&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

Инженер полного цикла (**Full-Stack + AI Product & Automation**): проектирую и довожу до продакшна сложные системы под ключ — от расчётных FinTech-платформ (**QR СБП → USDT TRC-20**) и ведомственных OSINT-агрегаторов до музыкального HLS-стриминга, нативного системного софта на **Rust** (Bluetooth Classic RFCOMM) и мульти-чатовых антиспам-ботов с локальным ML/OCR. Параллельно учусь на 4 курсе **ИГУ** (политология) и имею практический опыт в политической и электоральной сфере (партия **«Новые люди»**, член **ТИК**).

---

## Ключевые проекты

### PayQR — платформа расчётов QR СБП → USDT (TRC-20) · [Live →](https://pay3qr-p2ro123.vercel.app/)
*Приватный продакшн-репозиторий* · Закрытая FinTech-платформа для мгновенных расчётов между мерчантами и проверенными трейдерами без upfront-залога: мерчант присылает рублёвый QR-заказ по API, трейдер оплачивает его за **30 секунд** в рабочем терминале и получает **USDT (TRC-20)** на внутренний холд-кошелёк (`1 / 3 / 6 ч`) с двусторонней комиссией.

- **Финансовое ядро и безопасность:** двойная бухгалтерия (`double-entry ledger`) в **Supabase PostgreSQL**, жёсткий `RLS`, приватные атомарные SQL-процедуры (`SECURITY DEFINER`, защита от гонок и двойного списания), неизменяемая **SHA-256 хеш-цепочка аудита**, вход строго по инвайтам, **2FA (TOTP)**, настройка сессии («Запомнить меня») и политика **«четырёх глаз»** для крупных выводов.
- **Merchant API, вебхуки и курс:** входящий **Merchant API** с подписью `HMAC-SHA256`, эндпоинтами автозакрытия и отмены заказов (`confirm` / `cancel`), полной **OpenAPI-спецификацией** и PDF-документацией; исходящие подписанные вебхуки с очередью повторов, DNS-pinning и защитой от **SSRF (включая IPv6)**; живой курс `USDT/RUB` с **Rapira** с защитой от скачков; суточный cron на Vercel.
- **Терминал трейдера и роли:** полностью переработанный адаптивный интерфейс без лишнего лендинга, плавающая ставка (`2.0%–99.0%`) с приоритетом в очереди, автоприём, передача заявки другому трейдеру, споры (`24 ч`) с загрузкой PDF/фото-чеков в приватный **Supabase Storage**, админка (`2% / 1%`, лимиты `10–150 000 ₽`), read-only кабинет инвестора и **Telegram-бот** для одобрения выводов TRC-20.

`Next.js 16` `React 19` `TypeScript` `Tailwind v4` `Supabase` `PostgreSQL (RLS)` `HMAC-SHA256` `OpenAPI` `Telegram Bot API` `Vercel`

---

### [EfirMusic](https://github.com/jekaoslopovskiy-alt/EfirMusic) — музыкальный стриминг Telegram Mini App + Bot
Личный стриминг-сервис в формате **Telegram Mini App + Bot**, оптимизированный под iPhone / iOS `WKWebView`: мгновенное переключение треков, адаптивный HLS, персональные рекомендации и резервное облако в Telegram.

- **Стриминг и аудиодвижок:** двухдековый `<audio>`-движок с плавной подменой дек для обхода ограничений iOS Safari; нарезка через `FFmpeg` на 2-секундные **HLS ABR**-сегменты (`96k AAC` / `256k AAC`), прогрев первых сегментов на **5 треков вперёд**, `gapless pre-roll` за ~100 мс до конца трека и `-movflags +faststart`.
- **Рекомендации, UI и облако:** алгоритм **«Моя волна»** на `Thompson Sampling` (баланс знакомого и открытий); 2-проходный **WebGL-фон** (шум Перлина + дизеринг `8×8 Bayer`); фоновый импорт из **Яндекс Музыки / Spotify / Apple Music / SoundCloud**; автотегирование `.m4a` (`mutagen`), LRU-кэш (50 ГБ), резервное Telegram-облако и совместимость с **Navidrome** (Subsonic API).
- **Безопасность и QA:** проверка HMAC-подписи Telegram `initData`, короткоживущие подписанные токены `STREAM_SECRET` для HLS-потоков, защита от path-traversal, тесты на `pytest` и `node --test`.

`Python 3.13` `FastAPI` `React 19` `TypeScript` `SQLite (WAL)` `FFmpeg HLS ABR` `WebGL` `yt-dlp` `Navidrome` `pytest`

---

### OSINT Radar Platform (МИБ ОСИНТ — Дипломатическая академия МИД РФ) · [Live →](https://mib-osint.vercel.app/)
*Приватный White-Label монорепозиторий* · Платформа автоматизированного мониторинга **Международной информационной безопасности**: сбор из **221 источника**, многоуровневая дедупликация, 5-стадийный LLM-анализ, веб-витрина, База Знаний и редакционный контур в Telegram.

- **Таксономия и витрина:** сквозная категоризация всей базы (`topic` + `tags JSONB`, backfill на **24 864** статьях), редизайн витрины на **Next.js 16** (`LazyMotion`, Lead Story + сетка 2×2, плотность архива, **Playwright E2E**).
- **Движок и поиск:** каскад скрапинга **Scrapling**, абстракция под **Qwen3-Embedding-0.6B** (ONNX INT8 / GGUF), SQL-миграция `halfvec(1024)` + `tsvector` + TTL 60 дней.
- **Telegram-контур:** карточки модерации и дайджесты с защитой от **Prompt Injection** и сквозной синхронизацией «Сайт + Telegram».

`Python 3.12` `Next.js 16` `Tailwind v4` `shadcn/ui` `Supabase` `PostgreSQL (halfvec / RLS)` `Scrapling` `Docker` `Playwright` `pytest`

> **221 источник** (132 WEB + 89 RSS) · **24 864 статьи** в БД · **4 041** опубликованный материал · **133 passed** (`pytest`)

---

### [RustMelody](https://github.com/jekaoslopovskiy-alt/RustMelody) — нативное Windows-приложение на Rust (Bluetooth RFCOMM)
Аналог мобильного HeyMelody для ПК: нативная программа на **Rust** для настройки беспроводных наушников **OnePlus / OPPO / realme** по бинарному протоколу **OPOv1** поверх **Bluetooth Classic RFCOMM**.

- **Низкоуровневый протокол:** прямой разбор и отправка кадров **OPOv1** через Win32 API (`windows-sys`: Bluetooth / WinSock / Shell / GDI), инспектор кадров протокола, телеметрия заряда и состояния ношения в реальном времени.
- **Функции и архитектура:** управление шумоподавлением (**ANC** / прозрачность), **6-полосный** пользовательский эквалайзер с профилями, переназначение жестов, тест прилегания амбушюров, поиск наушников звуковым сигналом. Двухпроцессная архитектура в одном `.exe`: фоновый значок в системном трее потребляет всего **5–15 МБ ОЗУ без GPU**.

`Rust` `eframe / egui` `Win32 API` `Bluetooth Classic RFCOMM` `OPOv1` `IPC` `Serde`

---

### [irkutsk-pain-radar](https://github.com/jekaoslopovskiy-alt/irkutsk-pain-radar) — аналитическая GovTech ГИС-платформа «Радар болей округа»
Система для депутатов и партийных штабов: собирает обращения жителей из городских Telegram-чатов, фильтрует бытовой флуд с помощью **LLM**, геокодирует адреса, привязывает жалобы к одному из **35 избирательных округов Иркутска** (`Shapely Point-in-Polygon`), кластеризует дубли (`500 м / 48 ч`) и в один клик генерирует проекты **депутатских запросов**.

`Python` `FastAPI` `SQLAlchemy (Async)` `React` `TypeScript` `LLM (DeepSeek / OpenAI)` `Nominatim` `Shapely` `GeoJSON` `Telethon`

---

### [irk-auto-rewrite-bot](https://github.com/jekaoslopovskiy-alt/irk-auto-rewrite-bot) — продакшн-пайплайн новостей и мульти-чатовая модерация
Система сбора, дедупликации, отложенного ИИ-рерайтинга (**Lazy AI Rewrite** — LLM и водяные знаки запускаются только перед реальной публикацией) и кросс-постинга новостей в **Telegram** и **MAX**.

- **Боевая мульти-чатовая модерация:** одновременная фильтрация рекламы, спама и флуда сразу в **3 городских авточатах** (Иркутск, Шелехов, Ангарск) с общим белым списком партнёров, отчётами редакции и авто-уведомлениями.
- **Надёжность и безопасность:** дедупликация `TF-IDF + Image dHash`, безопасный парсинг XML (`defusedxml`), отказоустойчивый `VPN Watchdog` на сервере и **`103/103` тестов** в GitHub Actions CI.

`Python` `Aiogram 3` `Telethon` `PostgreSQL` `SQLAlchemy` `Alembic` `Redis` `OpenCV` `FFmpeg` `defusedxml` `Docker`

---

### [max-antispam-bot](https://github.com/jekaoslopovskiy-alt/max-antispam-bot) — 5-уровневый антиспам-бот для MAX
Асинхронный бот-модератор с **5 уровнями фильтрации** рекламы, спама и рейдов (включая баннеры без текста и QR-коды): локальный `TF-IDF + RAG` по разметке редакции, кириллический **PP-OCRv5 (ONNX)** на CPU, `DeepSeek Vision`, `SimHash` / анти-рейд, защита от **SSRF**, Spamhaus DBL и Safe Browsing. При удалении рекламы автоматически отправляет нарушителю ЛС с тарифами размещения. **`60/60` тестов** в CI.

`Python` `asyncio` `SQLite` `scikit-learn` `RapidOCR (PP-OCRv5)` `ONNX Runtime` `OpenCV` `DeepSeek Vision` `pytest` `hypothesis`

---

### [novaskill-dashboard](https://github.com/jekaoslopovskiy-alt/novaskill-dashboard) — аналитический дашборд и бессерверный Telegram-бот
Связка из интерактивного отчёта (динамика спроса, сравнительные воронки, нагрузка команды и калькулятор штата `6/1 ↔ 5/2`, адаптация до `360 px`) и **Telegram-бота интеграции с Google Sheets** с защитой от дублей через **Cloudflare Worker → Google Apps Script**. **`26 passed` (`pytest`)**.

`React 19` `TypeScript` `Tailwind v4` `Recharts` `Python` `Aiogram 3` `Cloudflare Workers` `Google Apps Script` `Docker` `pytest`

---

## Стек технологий

```text
Systems / Native │ Rust · Win32 API (windows-sys) · Bluetooth Classic RFCOMM · Binary Protocols · eframe/egui
FinTech / Sec    │ Double-entry ledger · HMAC-SHA256 · TOTP 2FA · SHA-256 audit chain · SSRF/DNS-pinning · RLS · defusedxml
AI / ML          │ LLM pipelines · Prompt engineering · RAG · Embeddings (E5 / Qwen3) · TF-IDF · Thompson Sampling · PP-OCRv5 (ONNX)
Backend          │ Python 3.12+ · FastAPI · Next.js API Routes · asyncio · Aiogram 3 · Telethon · SQLAlchemy · Alembic
Databases        │ PostgreSQL · Supabase (RLS / Storage / SECURITY DEFINER / halfvec) · Redis · SQLite (WAL)
Media / Scraping │ FFmpeg (HLS ABR) · WebGL Shaders · OpenCV · yt-dlp · mutagen · Scrapling · Playwright · ImageHash
GIS & Data       │ Shapely (Point-in-Polygon) · GeoJSON · Nominatim · Leaflet · Recharts
Frontend         │ Next.js 16 (App Router) · React 19 · TypeScript · Tailwind v4 · shadcn/ui · Vite · Vercel
Infra & QA       │ Docker · Docker Compose · Cloudflare Workers · NSSM · Tailscale Funnel · GitHub Actions CI · pytest · Playwright E2E
```

---

## Опыт и образование

- **Full-Stack & AI Engineer (независимая разработка и заказные системы)** — проектирование и вывод в продакшн систем под ключ: FinTech (**PayQR**), GovTech/OSINT (**МИБ ОСИНТ**, **Радар болей округа**), стриминг-сервисы (**EfirMusic**), системный софт (**RustMelody**), медиа-автоматизация и антиспам-боты (**Telegram / MAX**).
- **Территориальная избирательная комиссия (ТИК)** — член комиссии (избирательный процесс, документооборот, процедурный контроль).
- **Политическая партия «Новые люди»** — практический опыт в партийной структуре и общественно-политических проектах.
- **Иркутский государственный университет (ИГУ)** — исторический факультет, «Политология», 4 курс (бакалавриат).

---

<div align="center">
<sub>Open to Full-Stack / AI Product & Automation / Backend / FinTech & GovTech roles · Remote · Irkutsk · <a href="https://t.me/apapore">@apapore</a></sub>
</div>
