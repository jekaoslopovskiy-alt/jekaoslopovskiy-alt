# ApapopeStudio

**Full-Stack / Python Backend Developer · OSINT & AI Systems · Automation**

Проектирую и довожу до продакшена серьёзные аналитические и автоматизированные системы: от ведомственных OSINT-платформ с LLM-пайплайнами и веб-витринами до отказоустойчивых ботов с локальным ML/OCR и многоуровневым антиспамом.

---

### Стек технологий

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16%20App%20Router-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase%20%2F%20RLS-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FSM%20%26%20Cache-DC382D?style=flat-square&logo=redis&logoColor=white)
![Aiogram](https://img.shields.io/badge/Telegram-Aiogram%203%20%7C%20Telethon-2CA5E0?style=flat-square&logo=telegram&logoColor=white)
![ML](https://img.shields.io/badge/ML-TF--IDF%20%7C%20ONNX%20%7C%20OpenCV-FF6F00?style=flat-square)
![LLM](https://img.shields.io/badge/LLM-DeepSeek%20%7C%20Gemini%20%7C%20OpenAI-412991?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Compose%20%7C%20CI%2FCD-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### Флагманский проект

#### OSINT Radar Platform (МИБ ОСИНТ — разработка для МИД РФ)
> **Приватный монорепозиторий · Ведомственный / B2B-проект «под ключ» (White-Label)**

Автоматизированная платформа OSINT-мониторинга по тематике международной информационной безопасности (МИБ): сбор, дедупликация, 5-стадийный LLM-анализ, веб-витрина, База Знаний и редакционный контур в Telegram.

- **Монорепозиторий и архитектура (`apps/web` + `services/engine` + `database`):**
  - Веб-витрина и База Знаний на **Next.js 16 (App Router) + Tailwind v4 + `shadcn/ui` + `Origin UI`**.
  - Высоконагруженный Python 3.12 движок (`parser.py`, `digest_v2.py`, `hybrid_polling.py`) в **Docker / PM2** под жёсткий бюджет `4 vCPU / 3 GB RAM`.
  - Единая схема данных на **PostgreSQL / Supabase** со строгими миграциями, **RLS** и защищёнными представлениями (`security_invoker = true`).
- **Сбор данных, дедупликация и устойчивость:**
  - Асинхронный парсинг RSS и веб-источников с нормализацией URL (сохранение значимых параметров `?p=`, `?id=`), дедупликацией и IPv4-патчем сокетов.
  - Ограничение потоков локального CPU-эмбеддера для стабильной работы 24/7 без утечек памяти.
- **5-стадийный LLM-пайплайн и сквозная синхронизация «Сайт + Telegram»:**
  - **Graduated Depth Contract** по шкале важности (`importance 1–5`): от компактной заголовка-ссылки до структурированной аналитической сводки.
  - Изоляция от **Prompt Injection** (внешний текст статей строго в роли `user`, никогда в `system`), версионируемый SQLite-кэш автоперевода (`TRANSLATION_PROMPT_VERSION`), генерация обложек дайджестов и строгий контроль UTF-16 лимитов Telegram.
  - Сбор обратной связи для ML строго от редакторов в закрытом Telegram-боте, разделение ролей и командный workflow **Private Fork → Pull Request** с CI-проверками (`pytest` на дедуп, временные окна, кластеризацию, каскад бота и безопасность).
- **Безопасность:** жёсткая изоляция ключей — `SERVICE_ROLE_KEY` исключительно в бэкенд-движке, фронтенд работает только через `ANON_KEY` и read-only `public_digest*` VIEWs.

*Детали архитектуры и фрагменты кода обсуждаются на собеседовании (без раскрытия приватной инфраструктуры и данных).*

---

### Другие проекты

#### [AI News Aggregation, Rewriting & Cross-Posting Bot](https://github.com/jekaoslopovskiy-alt/irk-auto-rewrite-bot)
Продакшн-пайплайн на **Python / Aiogram 3 / Telethon / PostgreSQL / Redis / Docker**.
- Сбор новостей из Telegram-каналов, RSS и предложки (UGC FSM) с дедупликацией (`TF-IDF` + `Image dHash`).
- **Экономия LLM-токенов (`LAZY_AI_REWRITE`):** локальная фильтрация при парсинге, отложенный рерайт и водяные знаки только перед публикацией.
- Кросс-постинг в **Telegram** и **MAX**, региональный приоритет, дайджесты по расписанию, VPN-watchdog и устойчивый polling supervisor.

#### [MAX Anti-Spam & News Routing Bot](https://github.com/jekaoslopovskiy-alt/max-antispam-bot)
Асинхронный бот-модератор для мессенджера **MAX** с 5-уровневой защитой от спама и рекламы.
- Поведенческий анализ и анти-рейд (`SimHash`, песочница новичков, Local CAS), нормализация обходов (`Unicode NFKC`, `Zalgo`, транслит) и проверка URL (SSRF-защита, Spamhaus DBL, Safe Browsing).
- Локальный анализ медиа (`dHash`/`pHash`, QR-декодер, кириллический **PP-OCRv5** на ONNX Runtime) и самообучаемый ML (`TF-IDF + LogisticRegression`).
- RAG по истории разметки редакции + Vision LLM с кэшированием вердиктов в SQLite, городская маршрутизация новостей и тесты (`pytest` + `hypothesis`).

#### [Rubio & Milei Content Analysis](https://github.com/jekaoslopovskiy-alt/rubio-milei-content-analysis)
Публичный проект с контент-анализом отношения Марко Рубио и Хавьера Милея к России (2024–2026).
