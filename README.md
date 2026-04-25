# TaskUP AI

MVP for the contest case: teacher creates a text task, task is structured and shown in web dashboard, student progress is visible, overdue state triggers parent reminder, and the student receives task updates in Telegram.

## Run

1. Install deps:
   `pip install -r requirements.txt`
2. Apply DB migrations:
   `alembic upgrade head`
3. Seed demo data:
   `python -m scripts.seed_demo`
4. Run app:
   `uvicorn app.main:app --reload`

### Local OCR for photo tasks

For reliable photo recognition with `AI_PROVIDER=ollama`, install local OCR fallback:

`pip install rapidocr-onnxruntime opencv-python-headless Pillow pytesseract`

Recommended: `rapidocr-onnxruntime` (works locally without external service).
Optional: `pytesseract` also works, but requires system Tesseract OCR installed and added to `PATH`.
Image preprocessing is now done via OpenCV (contrast normalization + adaptive thresholding) before OCR.
OCR pipeline now includes Russian-focused preprocessing, retry modes (`auto/board/math`), burst-photo support (up to 3 photos), and post-correction.

## Demo URLs

- Home: `http://127.0.0.1:8000/`
- Register: `http://127.0.0.1:8000/register`
- Login: `http://127.0.0.1:8000/login`
- Security profile: `http://127.0.0.1:8000/profile/security`
- Teacher form: `http://127.0.0.1:8000/teacher`
- Student: `http://127.0.0.1:8000/student/2`
- Parent: `http://127.0.0.1:8000/parent/3`
- Health: `http://127.0.0.1:8000/api/health`
- API me: `http://127.0.0.1:8000/api/auth/me`
- AI parse draft: `POST http://127.0.0.1:8000/api/ai/parse-draft?source_type=text&raw_input=...`
- AI ingest preview (OCR/STT showcase): `POST http://127.0.0.1:8000/api/ai/ingest-preview?source_type=photo&raw_input=...`
- AI decompose task: `POST http://127.0.0.1:8000/api/ai/decompose-task?subject=...&description=...`
- AI progress insight: `POST http://127.0.0.1:8000/api/ai/progress-insight?task_id=...`
- AI progress summary: `POST http://127.0.0.1:8000/api/ai/progress-summary?user_id=...&period=day|week|month`
- AI smart plan (для ученика на вечер): `POST http://127.0.0.1:8000/api/ai/smart-plan?user_id=...`
- AI focus support (Pomodoro коуч): `POST http://127.0.0.1:8000/api/ai/focus-support?task_id=...&stage=pre|in|post`
- AI teacher assist (улучшить формулировку): `POST http://127.0.0.1:8000/api/ai/teacher-assist?raw_text=...&due_at=...&class_name=...`
- AI parent insight: `GET http://127.0.0.1:8000/api/ai/parent-insight/{parent_id}`
- AI urgency (deadline layer): `GET http://127.0.0.1:8000/api/ai/urgency/{task_id}`
- AI voice transcription: `POST http://127.0.0.1:8000/api/ai/transcribe-voice` (multipart form-data with `file`)
- AI OCR фото → задача: `POST http://127.0.0.1:8000/api/ai/ocr-task` (multipart form-data with `file`, jpg/png)
- Demo acceptance checks: `http://127.0.0.1:8000/api/demo/acceptance`
- Demo preflight checks: `http://127.0.0.1:8000/api/demo/preflight`
- Demo board (jury evidence): `http://127.0.0.1:8000/api/demo/board`

## Telegram bot

Сайт и бот — **два отдельных процесса**. Запуск uvicorn **не** поднимает бота.

1. В `.env` в корне `hakaton/` задайте токен от [@BotFather](https://t.me/BotFather):
   `TELEGRAM_BOT_TOKEN=...`  
   Опционально: `TELEGRAM_BOT_USERNAME=ИмяБота` (без `@`) — для ссылки «Открыть бота» в профиле.

   **Прокси (если прямой доступ к `api.telegram.org` заблокирован):**  
   `TELEGRAM_PROXY_URL=http://127.0.0.1:7890` — тот же HTTP(S)- или SOCKS5-прокси, что в браузере для Telegram Web (Clash, v2rayN и т.д.).  
   Примеры: `socks5://127.0.0.1:1080`, `http://user:pass@host:port`.  
   **Другой хост Bot API** (редко): `TELEGRAM_API_BASE=https://api.telegram.org` — по умолчанию так и есть; укажите URL **зеркала** или [локального Bot API server](https://core.telegram.org/bots/api#using-a-local-bot-api-server), если используете его.
2. Во **втором** терминале из папки `hakaton`:
   `.\.venv\Scripts\python.exe -m app.telegram_bot`  
   (Linux/macOS: `python -m app.telegram_bot`)

3. **Нет VPN и не открывается api.telegram.org** — в `.env` поставьте:
   - `TELEGRAM_ENABLED=false` — сайт и задачи работают **без** обращения к Bot API (уведомления в TG не уйдут, процесс бота не нужен);
   - или `TELEGRAM_LOG_ONLY=true` — вместо отправки в Telegram сообщения **пишутся в консоль** сервера (удобно для отладки);
   - прокси без отдельного «VPN-клиента»: в том же `.env` задайте `TELEGRAM_PROXY_URL=...` **или** в Windows задайте переменные среды `HTTPS_PROXY` / `HTTP_PROXY` для консоли, если система уже ходит в сеть через прокси;
   - стабильный вариант **без VPN на ПК**: запустить только **сайт** дома, а `python -m app.telegram_bot` — на бесплатном/дешёвом **VPS или PaaS** (Railway, Render, Fly.io) в регионе, где Telegram не блокируют — тот же `TELEGRAM_BOT_TOKEN` и при необходимости `TELEGRAM_PROXY_URL`.

4. Если в консоли бота — **«не удаётся подключиться»** — нет маршрута к `api.telegram.org:443` (см. пункт 3).

- Commands: `/start`, `/help`, `/tasks`, `/link <code>`, `/newtask`
- Voice flow:
  - Web: in teacher/student pages you can record directly from microphone (no file upload required)
  - linked teacher sends voice -> AI analyzes fields; bot auto-accepts when enough data or asks missing fields, then creates tasks on site
  - linked student sends voice -> creates personal task (or asks deadline), with parent auto-link if confirmed
  - linked parent sends voice -> bot returns recognized text

## Email verification modes

- В текущей конфигурации регистрация требует **реальной отправки письма через SMTP**.
- Если письмо не отправилось, аккаунт не создается (чтобы не зависал в состоянии без подтверждения).

Example `.env`:

```env
EMAIL_VERIFICATION_MODE=smtp
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_login
SMTP_PASSWORD=your_password_or_app_password
SMTP_FROM_EMAIL=your@email.com
SMTP_USE_TLS=true
AI_PROVIDER=ollama
OLLAMA_BASE_URL=http://127.0.0.1:11434
OLLAMA_MODEL=gemma3:4b
STT_PROVIDER=local_whisper
LOCAL_WHISPER_MODEL=medium
LOCAL_WHISPER_DEVICE=cpu
LOCAL_WHISPER_COMPUTE_TYPE=int8
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=gpt-4o-mini
OPENAI_TRANSCRIBE_MODEL=whisper-1
OPENAI_TIMEOUT=12
OPENAI_TEMPERATURE=0.2
OPENAI_MAX_OUTPUT_TOKENS=500
OPENAI_RETRY_COUNT=2
# Telegram: при блокировке api.telegram.org без VPN — TELEGRAM_ENABLED=false (сайт без TG)
TELEGRAM_BOT_TOKEN=
TELEGRAM_ENABLED=true
# TELEGRAM_LOG_ONLY=false
# TELEGRAM_PROXY_URL=http://127.0.0.1:7890
# TELEGRAM_API_BASE=https://api.telegram.org
```

Быстрый старт:

1. Скопируйте `.env.example` в `.env`
2. Заполните SMTP данные (для Gmail нужен App Password)
3. Перезапустите приложение

## Demo users (from seed)

- `teacher` / `1234` / `teacher@example.com`
- `student` / `1234` / `student@example.com`
- `parent` / `1234` / `parent@example.com`

## AI Layer (архитектура)

Весь AI централизован в `app/services/`:

- `ai_providers/base.py` — абстрактный `BaseAIProvider` (transcribe, parse, decompose, reminder, insight, summary, plan, focus, teacher_assist, parent_insight, OCR).
- `ai_providers/openai_provider.py` — активный провайдер (ChatGPT + Whisper + Vision).
- `ai_providers/ollama_provider.py` — локальный LLM-провайдер (структурирование, напоминания, шаги, инсайты).
- `local_stt.py` — локальное распознавание голоса через Whisper (faster-whisper), независимо от AI_PROVIDER.
- `ai_providers/factory.py` — выбор провайдера по `AI_PROVIDER`.
- `ai_gateway.py` — единственный фасад, через который идут все AI-вызовы в проекте.
- `ai_prompts.py` — централизованные system/user-промпты (один источник правды).
- `ai_schemas.py` — нормализация и валидация JSON-ответов AI.
- `ai_urgency.py` — детерминированный слой срочности (`far | soon | critical | overdue`).
- `ai_logger.py` — JSONL-лог AI-вызовов в `logs/ai.log` (без секретов).


```bash
ollama pull gemma3:4b
ollama list
```

3. Запуск сервера API (обычно уже работает в фоне после установки). При необходимости:

```bash
ollama serve
```

4. В проекте в `.env` должно быть: `AI_PROVIDER=ollama`, `OLLAMA_MODEL=gemma3:4b`, `OLLAMA_BASE_URL=http://127.0.0.1:11434`.

5. Проверка: `curl http://127.0.0.1:11434/api/tags` — в ответе должна быть `gemma3:4b`.

### AI-функции в продукте

1. **Smart Task Parsing** (`parse_task_draft`) — subject, title, description, due_at, priority, estimated_time, complexity, tags, recommended_first_step, steps, confidence.
2. **Voice pipeline (STT)** — локальный Whisper (faster-whisper) по умолчанию + пост-очистка текста через Ollama (`gemma3:4b`). Voice → текст → AI draft → task.
3. **OCR pipeline (Vision)** — фото дневника/доски → текст → AI draft → task.
4. **Task decomposition** — крупные задачи в шаги.
5. **Anti-procrastination reminders** — мягкие/срочные/поддерживающие напоминания с учётом urgency, quiet_hours, тона, истории.
6. **Deadline urgency layer** — единый источник цветов/лейблов/приоритетов для UI.
7. **Progress insights** — по задаче и по периоду (день/неделя/месяц).
8. **Smart planning** — slot-план на свободное окно ученика.
9. **Focus session coach** — AI-поддержка до/во время/после Pomodoro.
10. **Teacher assist** — улучшение формулировки, оценка нагрузки, предупреждения, student preview.
11. **Parent insight** — мягкий инсайт без токсичного контроля.
12. **UI integration** — AI-бейджи, AI-карточки, urgency-цвета, «первый шаг» блок, шаги плана, smart-план.


### Настройки пользователя
`user_preferences` поддерживает: `anti_procrastination_mode`, `reminder_tone`, `ai_verbosity`, `planning_mode`, `ai_language`, `ai_enabled`. Поля добавляются автоматически при старте (SQLite auto-alter в `app/db/auto_migrate.py`).

## Product docs

- Master plan: `docs/master_plan.md`
- Notification policy: `docs/notification_policy.md`
- Role scenarios: `docs/role_scenarios.md`
- Demo acceptance: `docs/demo_acceptance.md`


<!-- Примеры запуска (Windows, из папки hakaton):
  .\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
  .\.venv\Scripts\python.exe -m app.telegram_bot
-->