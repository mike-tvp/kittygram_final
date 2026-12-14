# Kittygram

Kittygram — социальная сеть для любителей котиков. Пользователи регистрируются,
добавляют своих котов с фотографией, цветом, годом рождения и достижениями,
смотрят котиков других пользователей.

Проект упакован в Docker-контейнеры, а по пушу в ветку `main` GitHub Actions
проверяет код, запускает тесты и публикует образы на Docker Hub.

## Технологии

- Python 3.9, Django 3.2, Django REST Framework, Djoser
- PostgreSQL 13
- Gunicorn
- React 17
- Nginx 1.22
- Docker, Docker Compose
- GitHub Actions, Ruff

## Структура

| Сервис     | Образ                          | Назначение                                        |
|------------|--------------------------------|---------------------------------------------------|
| `db`       | `postgres:13`                  | база данных                                       |
| `backend`  | `anikin34/kittygram_backend`   | Django API (gunicorn, порт 8000)                  |
| `frontend` | `anikin34/kittygram_frontend`  | собирает React-приложение и копирует его в volume |
| `gateway`  | `anikin34/kittygram_gateway`   | nginx: статика, медиа, проксирование `/api/` и `/admin/` |

Volumes: `pg_data` — данные PostgreSQL, `static` — статика фронтенда и
Django-админки, `media` — загруженные изображения котиков.

## Как запустить локально

Нужен установленный Docker с Docker Compose.

1. Клонировать репозиторий:

   ```bash
   git clone https://github.com/mike-tvp/kittygram_final.git
   cd kittygram_final
   ```

2. Создать в корне проекта файл `.env` по образцу `.env.example`
   (см. пример ниже).

3. Собрать и запустить контейнеры:

   ```bash
   docker compose up -d --build
   ```

4. Применить миграции и собрать статику бэкенда:

   ```bash
   docker compose exec backend python manage.py migrate
   docker compose exec backend python manage.py collectstatic --noinput
   docker compose exec backend cp -r /app/collected_static/. /backend_static/static/
   ```

5. (Необязательно) создать суперпользователя для админки:

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

Проект будет доступен по адресу <http://localhost:9000>,
админка — <http://localhost:9000/admin/>.

Остановить контейнеры: `docker compose down`
(добавьте `-v`, чтобы удалить и volumes с данными).

## Пример `.env`

```dotenv
# PostgreSQL
POSTGRES_DB=kittygram
POSTGRES_USER=kittygram_user
POSTGRES_PASSWORD=<придумайте_пароль>
DB_HOST=db
DB_PORT=5432

# Django
SECRET_KEY=<случайная_строка>
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1
```

Сгенерировать `SECRET_KEY` можно так:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(50))"
```

Файл `.env` добавлен в `.gitignore` и не должен попадать в репозиторий.

## CI/CD

Workflow описан в `.github/workflows/main.yml` (копия — `kittygram_workflow.yml`)
и запускается при пуше в `main`:

1. **backend_tests** — проверка кода бэкенда через `ruff` и запуск тестов
   Django на PostgreSQL (поднимается как service).
2. **frontend_tests** — установка зависимостей и запуск тестов React.
3. **build_and_push_\*** — сборка и публикация образов `kittygram_backend`,
   `kittygram_frontend`, `kittygram_gateway` на Docker Hub.
4. **send_message** — уведомление в Telegram об успешном завершении.

Для работы workflow в настройках репозитория
(Settings → Secrets and variables → Actions) должны быть заданы секреты:

| Секрет            | Значение                                 |
|-------------------|------------------------------------------|
| `DOCKER_USERNAME` | логин на Docker Hub                      |
| `DOCKER_PASSWORD` | пароль или access token Docker Hub       |
| `TELEGRAM_TOKEN`  | токен Telegram-бота                      |
| `TELEGRAM_TO`     | ID чата, куда бот отправит сообщение     |

## Автор

[mike-tvp](https://github.com/mike-tvp)
