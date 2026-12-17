🤖 AI Job Hunter

<p align="center">   <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>   <img src="https://img.shields.io/badge/AI-Groq-orange?style=for-the-badge"/>   <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>   <img src="https://img.shields.io/badge/Telegram-Automation-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/>   <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/> </p>

<p align="center">   <b>Find your next job opportunity with the power of AI.</b>   <br/>   Автоматизированный AI-помощник для поиска и фильтрации IT-вакансий. </p>

✨ About

AI Job Hunter — это инструмент для автоматизации поиска работы, который помогает находить подходящие IT-вакансии среди множества публикаций в Telegram.

Вместо того чтобы вручную просматривать десятки каналов, проект самостоятельно собирает новые вакансии, анализирует их с помощью искусственного интеллекта и отправляет уведомления только о подходящих предложениях.

Главная идея проекта — тратить меньше времени на поиск работы и больше времени на развитие своих навыков.

🚀 Features

🔍 Automatic Job Parsing — сбор вакансий из выбранных Telegram-каналов.

🧠 AI-Powered Analysis — анализ вакансий с помощью Groq и LLM.

🎯 Personalized Matching — оценка соответствия вакансии навыкам и желаемой позиции кандидата.

🚫 Smart Filtering — исключение неподходящих предложений с помощью blacklist.

📩 Telegram Notifications — мгновенные уведомления о найденных вакансиях.

🗄️ PostgreSQL Storage — сохранение обработанных публикаций и предотвращение повторной обработки.

⚡ Async Architecture — асинхронная работа с API, Telegram и базой данных.

🌐 FastAPI — API для получения сохранённых данных о вакансиях.

🐳 Docker Support — возможность запуска через Docker Compose.

🧠 How It Works

flowchart TD
    A["📱 Telegram Channels"] --> B["🔍 Telethon Parser"]
    B --> C{"Already Processed?"}
    C -->|Yes| D["⏭️ Skip"]
    C -->|No| E["🚫 Blacklist Filter"]
    E --> F["🤖 Groq AI Analysis"]
    F --> G{"Job Matches Profile?"}
    G -->|No| H["❌ Ignore"]
    G -->|Yes| I["💾 Save to PostgreSQL"]
    I --> J["📩 Telegram Notification"]
    J --> K["🎉 New Job Opportunity"]

Analysis Pipeline

Каждая новая публикация проходит несколько этапов:

Collection — получение последних публикаций из Telegram-каналов.

Deduplication — проверка, обрабатывалась ли публикация ранее.

Filtering — предварительная проверка по blacklist.

AI Analysis — отправка текста вакансии в LLM.

Matching — определение соответствия вакансии профилю кандидата.

Notification — отправка подходящей вакансии в Telegram.

AI возвращает структурированный JSON с результатом анализа:

{
  "is_match": true,
  "reason": "Подходящий стек технологий и уровень позиции",
  "score": 85
}

🛠️ Tech Stack

Technology

Purpose

Python

Core application

Telethon

Telegram channel parsing

aiogram

Telegram bot notifications

Groq API

AI-powered job analysis

LLM

Vacancy matching and evaluation

PostgreSQL

Data persistence

asyncpg

Asynchronous database access

FastAPI

REST API

aiohttp

Asynchronous HTTP requests

Docker

Containerization

📂 Project Structure

AI_Job_Hunter/
│
├── database/
│   └── db.py              # PostgreSQL operations
│
├── analyzer.py            # AI vacancy analysis
├── api.py                 # FastAPI application
├── client.py              # Telegram parser and bot
├── config.py               # Telegram channels configuration
├── hh_parser.py            # HeadHunter API parser (experimental)
├── main.py                 # Application entry point
├── user_profile.py         # Candidate profile and filters
│
├── Dockerfile
├── docker-compose.yaml
├── requirements.txt
└── .gitignore

⚙️ Installation & Setup

1. Clone the repository

git clone https://github.com/Vladimir2524/AI_Job_Hunter.git

cd AI_Job_Hunter

2. Create a virtual environment

python -m venv venv

Activate it:

Windows:

venv\Scripts\activate

Linux / macOS:

source venv/bin/activate

3. Install dependencies

pip install -r requirements.txt

4. Configure environment variables

Create a .env file in the project root:

# Groq API
GROQ_API_KEY=your_groq_api_key

# Telegram Bot
BOT_TOKEN=your_telegram_bot_token
MY_TELEGRAM_ID=your_telegram_user_id

# Telegram API (Telethon)
API_ID=your_telegram_api_id
API_HASH=your_telegram_api_hash

# PostgreSQL
DATABASE_URL=postgresql://user:password@localhost:5432/job_hunter

Important: Never commit your .env file or expose your API keys publicly.

5. Configure your job preferences

Edit user_profile.py:

TARGET_ROLES = [
    "Python Junior",
    "Backend Developer",
    "AI intern",
    "Стажер Python"
]

SKILLS = [
    "Python",
    "FastAPI",
    "PostgreSQL",
    "Git",
    "asyncpg",
    "Telethon",
    "aiogram",
    "aiohttp",
    "Docker",
    "OOP"
]

BLACKLIST = [
    "1C",
    "PHP",
    "C++",
    "C#",
    "Salesforce",
    "Teacher",
    "Менеджер по продажам",
    "Курьер"
]

Добавь собственные технологии, желаемые позиции и ключевые слова для фильтрации.

6. Configure Telegram channels

В config.py укажи каналы, из которых необходимо собирать вакансии:

CHANNELS = [
    "python_jobs",
    "backend_jobs_feed",
    "tproger_itjobs"
]

7. Run the application

python client.py

🐳 Docker Deployment

Проект поддерживает запуск через Docker Compose.

Собери и запусти контейнер:

docker compose up --build -d

Посмотреть логи:

docker compose logs -f

Остановить приложение:

docker compose down

Не забудь настроить .env и доступность PostgreSQL перед запуском.

🌐 API

Проект содержит FastAPI-приложение для получения сохранённых данных.

Get processed jobs

Endpoint:

GET /jobs

Пример запуска API:

uvicorn api:app --reload

После запуска документация API доступна по адресу:

http://127.0.0.1:8000/docs

🔮 Future Improvements

В планах развития проекта:

Интеграция с HeadHunter API.

Поддержка дополнительных источников вакансий.

Более гибкая настройка AI-промптов.

Улучшенная система оценки релевантности вакансий.

Веб-интерфейс для управления поиском.

Расширенная аналитика рынка вакансий.

Возможность редактирования профиля через Telegram-бота.

Улучшенная система хранения и категоризации вакансий.

🎯 Project Goals

Проект создаётся с целью объединить несколько технологий в одном практическом инструменте:

Асинхронное программирование на Python.

Интеграция внешних API.

Работа с LLM и prompt engineering.

Автоматизация процессов.

Проектирование взаимодействия с PostgreSQL.

Разработка REST API.

Контейнеризация приложений.

👨‍💻 Author

Vladimir2524

GitHub: @Vladimir2524

Project: AI Job Hunter

<p align="center">
  <b>Built with Python, AI and a passion for automation. 🚀</b>
  <br/>
  <i>Let AI find opportunities while you focus on growing.</i>
</p>
