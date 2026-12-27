<div align="center">

# ApapopeStudio

**AI & Full-Stack Engineer · FinTech, OSINT & GovTech Systems · Political Science**

[![Telegram](https://img.shields.io/badge/Telegram-@apapore-2CA5E0?style=flat-square&logo=telegram&logoColor=white)](https://t.me/apapore)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5%2B-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

Студент 4-го курса **ИГУ (исторический факультет, Иркутск)** по направлению «Политология», работающий на пересечении **Full-Stack / AI-инжиниринга, FinTech-платформ и OSINT-систем**. Строю production-ready системы под реальные задачи — от расчётных крипто-фиатных платформ (**QR СБП → USDT TRC-20**) и ведомственных агрегаторов для **МИД РФ** до антиспам-ботов с локальным ML/OCR и автоматизированных медиа-пайплайнов. Практический опыт в политической и электоральной сфере: работа в партии **«Новые люди»**, член **территориальной избирательной комиссии (ТИК)**.

---

## Проекты

### PayQR — платформа расчётов QR СБП → USDT (TRC-20) · [Live →](https://pay3qr-p2roto123.vercel.app/)
Закрытая production-платформа для мгновенных расчётов между мерчантами и проверенными трейдерами без upfront-залога: мерчант присылает рублёвый QR-заказ по API, трейдер оплачивает его за **30 секунд** в рабочем терминале и получает **USDT (TRC-20)** на внутренний холд-кошелёк (`1 / 3 / 6 ч`) с двусторонней комиссией.

Ключевые решения и архитектура:
- **Финансовое ядро и безопасность:** двойная бухгалтерия (`double-entry ledger`) в **Supabase PostgreSQL**, жёсткий `RLS`, приватные атомарные SQL-процедуры (`SECURITY DEFINER`, защита от гонок и двойного списания/зачисления), неизменяемая **SHA-256 хеш-цепочка аудита**, доступ строго по одноразовым инвайтам, опциональная **2FA (TOTP)**, настройка срока сессии («Запомнить меня»: `30 дней` / до закрытия браузера) и политика **«четырёх глаз»** для крупных выводов
- **Терминал трейдера и роли:** адаптивный кабинет без лишнего лендинга (`/` сразу открывает терминал после входа), плавающая ставка (`2.0%–99.0%`) с приоритетом в очереди, автоприём, кнопка «Передать другому» с перераспределением заявки и авто-паузой после просрочек; споры (**24 ч**) с загрузкой PDF/фото-чеков в приватный **Supabase Storage**; панель администратора (тарифы `2% / 1%`, лимиты `10–150 000 ₽`, управление мерчантами и вебхуками); строго **read-only кабинет инвестора**
- **API, живой курс и автоматизация:** входящий **Merchant API** с подписью `HMAC-SHA256`; исходящие **подписанные вебхуки мерчантам** с очередью повторов, DNS-pinning и полноценной защитой от **SSRF (включая IPv6)**; живой курс `USDT/RUB` с **Rapira** с защитой от скачков и устаревания; **Telegram-бот** для одобрения выводов TRC-20 в закрытой админ-группе, эскалации пропущенных заявок и опциональных уведомлений трейдерам

`Next.js 16` `React 19` `TypeScript` `Tailwind v4` `Supabase` `PostgreSQL (RLS)` `HMAC-SHA256` `Telegram Bot API` `Vercel`

> **30 с** на оплату QR · Холд **1 / 3 / 6 ч** вместо залога · Тарифы **2% / 1%** · Лимиты **10–150 000 ₽** · **Двойная запись** + `SHA-256` аудит · `RLS` + `2FA TOTP` + `SSRF-защита`

---

### OSINT Radar Platform (МИБ ОСИНТ — Дипломатическая академия МИД РФ) · [Live →](https://mib-osint.vercel.app/)
Приватный White-Label монорепозиторий для автоматизированного мониторинга **Международной информационной безопасности (МИБ)**: сбор из 221 источника, многоуровневая дедупликация, 5-стадийный LLM-анализ, веб-витрина, База Знаний и редакционный контур в Telegram.

Мой ключевой вклад в платформу:
- **Таксономия и категоризация базы:** сквозная категоризация всей базы (`topic` + `tags JSONB`, backfill на **24 864** статьях) и перевод витрины на новую таксономию
- **Редизайн веб-витрины на Next.js 16:** общий layout, `LazyMotion`, Lead Story + сетка 2×2, плотность ленты `/archive`, Playwright E2E
- **Оптимизация движка и поиска:** миграция скрапинга на каскад **Scrapling**, абстракция под **Qwen3-Embedding-0.6B** (ONNX INT8 / GGUF), SQL-миграция `halfvec(1024)` + `tsvector` + TTL 60 дней
- **Telegram-контур и модерация:** редизайн Telegram-дайджестов и карточек модерации с защитой от Prompt Injection и сквозной синхронизацией «Сайт + Telegram»

`Python 3.12` `Next.js 16` `Tailwind v4` `shadcn/ui` `Supabase` `PostgreSQL (RLS)` `Docker` `PM2` `Playwright` `pytest`

> **221 источник** (132 WEB + 89 RSS) · **24 864 статьи** в БД · **4 041** опубликованный материал · **198 выпусков** дайджестов · БД **134 MB** · **133 passed** unit-тестов (`pytest`) · VPS `4 vCPU / 3 GB RAM`

---

### [irk-auto-rewrite-bot](https://github.com/jekaoslopovskiy-alt/irk-auto-rewrite-bot)
Production-ready пайплайн агрегации, дедупликации, отложенного ИИ-рерайтинга и кросс-постинга новостей в **Telegram** и **MAX**. Реализован **Lazy AI Rewrite** (парсинг и дедуп бесплатны, LLM и водяные знаки запускаются только перед реальной публикацией), максимальный региональный приоритет, дайджесты по расписанию и устойчивый polling supervisor с VPN-watchdog.

`Python` `Aiogram 3` `Telethon` `PostgreSQL` `SQLAlchemy` `Alembic` `Redis` `OpenCV` `FFmpeg` `Docker`

> `LAZY_AI_REWRITE` экономия токенов LLM · **10** отслеживаемых каналов · Опрос раз в **60 мин** + лимит **5** постов/канал · Дедупликация `TF-IDF + Image dHash` · Кросс-постинг Telegram + MAX · GitHub Actions CI

---

### [max-antispam-bot](https://github.com/jekaoslopovskiy-alt/max-antispam-bot)
Асинхронный бот-модератор для мессенджера **MAX** с **5-уровневой защитой** от коммерческой рекламы, спама и рейдов (включая баннеры без текста и QR-коды) и автоматической маршрутизацией новостей по городским чатам.

`Python` `asyncio` `SQLite` `scikit-learn` `RapidOCR (PP-OCRv5)` `ONNX Runtime` `OpenCV` `DeepSeek Vision` `pytest` `hypothesis`

> **5 уровней** фильтрации · Локальный TF-IDF + RAG по разметке редакции · Кириллический PP-OCRv5 на CPU · Анти-рейд, `SimHash`, Local CAS · SSRF-защита, Spamhaus DBL и Safe Browsing

---

### [novaskill-dashboard](https://github.com/jekaoslopovskiy-alt/novaskill-dashboard)
Связка из **интерактивного аналитического отчёта** (динамика спроса, сравнительные воронки, нагрузка команды и калькулятор штата `6/1 ↔ 5/2`) и **Telegram-бота интеграции с Google Sheets** с защитой от дублей (`CacheService` + `LockService`) и бессерверным 24/7-контуром через **Cloudflare Worker → Google Apps Script**.

`React 19` `TypeScript` `Tailwind v4` `Recharts` `Python` `Aiogram 3` `Cloudflare Workers` `Google Apps Script` `Docker` `pytest`

> Адаптация до `360 px` · **6 интерактивных блоков** с калькулятором штата · Прокси webhook без `HTTP 302` · **26 passed** unit-тестов (`pytest`)

---

## Стек

```text
FinTech/Sec │ Double-entry ledger · HMAC-SHA256 · TOTP 2FA · SHA-256 audit chain · SSRF/DNS-pinning · RLS
AI / ML     │ LLM pipelines · Prompt engineering · RAG · Embeddings (E5 / Qwen3) · TF-IDF · PP-OCRv5 (ONNX)
Backend     │ Python 3.12+ · Next.js API Routes · asyncio · Aiogram 3 · Telethon · SQLAlchemy · Alembic
Databases   │ PostgreSQL · Supabase (RLS / Storage / SECURITY DEFINER / halfvec) · Redis · SQLite
Scraping    │ Scrapling · Playwright · httpx · BeautifulSoup4 · RSS
Media       │ OpenCV · FFmpeg · Pillow · ImageHash (dHash / pHash) · QR decoding
Frontend    │ Next.js 16 (App Router) · React 19 · TypeScript · Tailwind v4 · shadcn/ui · Recharts · Vercel
Infra & QA  │ Docker · Docker Compose · Cloudflare Workers · PM2 · VPS · GitHub Actions CI · pytest · Playwright E2E
```

---

## Опыт и образование

**Проекты и разработка**

- **PayQR** — проектирование и разработка закрытой FinTech-платформы расчётов **QR СБП → USDT (TRC-20)** (Next.js 16 + Supabase PostgreSQL с двойной записью + HMAC API + вебхуки + Telegram-бот одобрения выводов).
- **OSINT Radar Platform (МИБ ОСИНТ, Дипломатическая академия МИД РФ)** — разработка и развитие White-Label платформы мониторинга (`apps/web` на Next.js 16 + `services/engine` на Python + Supabase + Telegram-контур).
- **Медиа-, аналитическая и GovTech-автоматизация** — создание систем сбора/анализа новостей, кросс-постинга, антиспам-модерации (Telegram / MAX) и аналитических дашбордов с интеграцией в Google Sheets.

**Политический и общественный опыт**

- **Территориальная избирательная комиссия (ТИК)** — член комиссии (практический опыт работы с избирательным процессом, документооборотом и процедурным контролем).
- **Политическая партия «Новые люди»** — опыт работы в партийной структуре и общественно-политических проектах.

**Образование**

- **Иркутский государственный университет (ИГУ), исторический факультет** — Политология, 4 курс (бакалавриат)

---

<div align="center">
<sub>Open to Full-Stack / Backend / AI-Engineering / FinTech & GovTech roles · Remote · Irkutsk · <a href="https://t.me/apapore">@apapore</a></sub>
</div>
