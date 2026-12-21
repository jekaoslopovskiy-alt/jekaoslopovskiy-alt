<div align="center">

# ApapopeStudio

**AI Engineer · OSINT & GovTech Systems · Political Science**

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

Студент 4-го курса политологии, работающий на пересечении **AI-инжиниринга, OSINT-систем и политических/общественных процессов**. Строю production-ready системы под реальные задачи — от ведомственных агрегаторов для **МИД РФ** до антиспам-платформ с локальным ML/OCR и автоматизированных медиа-пайплайнов. Имею практический опыт в политической и электоральной сфере (работа в партии **«Новые люди»**, член **территориальной избирательной комиссии — ТИК**).

---

## Проекты

### OSINT Radar Platform (МИБ ОСИНТ — Дипломатическая академия МИД РФ)
Приватный White-Label монорепозиторий для автоматизированного мониторинга **Международной информационной безопасности (МИБ)**: сбор из внешних источников, многоуровневая дедупликация, 5-стадийный LLM-анализ, веб-витрина, База Знаний и редакционный контур в Telegram.

`Python 3.12` `Next.js 16` `Tailwind v4` `shadcn/ui` `Supabase` `PostgreSQL (RLS)` `Docker` `PM2` `pytest`

> White-Label «под ключ» · Graduated Depth Contract (importance 1–5) · Защита от Prompt Injection · Сквозная синхронизация «Сайт + Telegram» · Оптимизация под VPS `4 vCPU / 3 GB RAM` · Строгая изоляция `SERVICE_ROLE_KEY` / `ANON_KEY`

---

### [irk-auto-rewrite-bot](https://github.com/jekaoslopovskiy-alt/irk-auto-rewrite-bot)
Production-ready пайплайн агрегации, дедупликации, отложенного ИИ-рерайтинга и кросс-постинга новостей в **Telegram** и **MAX**. Реализован **Lazy AI Rewrite** (парсинг и дедуп бесплатны, LLM и водяные знаки запускаются только перед реальной публикацией), региональный приоритет, дайджесты по расписанию и устойчивый polling supervisor с VPN-watchdog.

`Python` `Aiogram 3` `Telethon` `PostgreSQL` `SQLAlchemy` `Alembic` `Redis` `OpenCV` `FFmpeg` `Docker`

> `LAZY_AI_REWRITE` экономия токенов LLM · Дедупликация `TF-IDF + Image dHash` · Кросс-постинг Telegram + MAX · Автоочистка и нанесение водяных знаков · GitHub Actions CI

---

### [max-antispam-bot](https://github.com/jekaoslopovskiy-alt/max-antispam-bot)
Асинхронный бот-модератор для мессенджера **MAX** с **5-уровневой защитой** от коммерческой рекламы, спама и рейдов (включая баннеры без текста и QR-коды) и автоматической маршрутизацией новостей по городским чатам.

`Python` `asyncio` `SQLite` `scikit-learn` `RapidOCR (PP-OCRv5)` `ONNX Runtime` `OpenCV` `DeepSeek Vision` `pytest` `hypothesis`

> 5 уровней фильтрации · Локальный TF-IDF + RAG по разметке редакции · Кириллический PP-OCRv5 на CPU · Анти-рейд, `SimHash`, Local CAS · SSRF-защита, Spamhaus DBL и Safe Browsing

---

### [rubio-milei-content-analysis](https://github.com/jekaoslopovskiy-alt/rubio-milei-content-analysis)
Исследовательский проект: контент-анализ отношения Марко Рубио и Хавьера Милея к России (2024–2026) на стыке политологии и анализа текстовых данных.

`HTML` `Content Analysis` `Political Research`

---

## Стек

```text
AI / ML     │ LLM pipelines · Prompt engineering · RAG · Embeddings · TF-IDF · PP-OCRv5 (ONNX)
Backend     │ Python 3.12+ · asyncio · Aiogram 3 · Telethon · SQLAlchemy (async) · Alembic · APScheduler
Databases   │ PostgreSQL · Supabase (RLS / security_invoker VIEWs) · Redis · SQLite
Media       │ OpenCV · FFmpeg · Pillow · ImageHash (dHash / pHash) · QR decoding
Frontend    │ Next.js 16 (App Router) · React · Tailwind v4 · shadcn/ui · Origin UI
Infra & QA  │ Docker · Docker Compose · PM2 · VPS · GitHub Actions CI · pytest · hypothesis · ruff
```

---

## Опыт и образование

**Проекты и разработка**

- **OSINT Radar Platform (МИБ ОСИНТ, Дипломатическая академия МИД РФ)** — разработка и развитие White-Label платформы мониторинга (веб-витрина Next.js + Python-движок + Supabase + Telegram-контур).
- **Медиа- и GovTech-автоматизация** — создание систем сбора/анализа новостей, кросс-постинга и антиспам-модерации для сетки региональных каналов и чатов (Telegram / MAX).

**Политический и общественный опыт**

- **Территориальная избирательная комиссия (ТИК)** — член комиссии (практический опыт работы с избирательным процессом, документооборотом и процедурным контролем).
- **Политическая партия «Новые люди»** — опыт работы в партийной структуре и общественно-политических проектах.

**Образование**

- **Политология**, 4 курс (бакалавриат)

---

<div align="center">
<sub>Open to Backend / AI-Engineering / GovTech & OSINT roles · Remote · Irkutsk</sub>
</div>
