# ApapopeStudio

**Python Backend Developer · AI Automation · Telegram & MAX Bots**

Разрабатываю отказоустойчивые пайплайны на Python: агрегация и фильтрация контента, антиспам-системы с локальным ML/OCR и Vision LLM, интеграции с мессенджерами и автоматизация редакционных процессов.

---

### Стек

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Asyncio](https://img.shields.io/badge/Asyncio-Aiogram%203%20%7C%20Telethon-2CA5E0?style=flat-square&logo=telegram&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQLAlchemy%20%7C%20Alembic-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FSM%20%26%20Cache-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Embedded-003B57?style=flat-square&logo=sqlite&logoColor=white)
![ML](https://img.shields.io/badge/ML-scikit--learn%20%7C%20ONNX%20%7C%20OpenCV-FF6F00?style=flat-square)
![LLM](https://img.shields.io/badge/LLM-DeepSeek%20%7C%20Gemini%20%7C%20OpenAI-412991?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### Ключевые проекты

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

---

*Приватные коммерческие репозитории доступны по запросу или открываются для ревью на этапе собеседования.*
