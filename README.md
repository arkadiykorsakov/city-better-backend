# City Better Backend

Backend на Laravel 13. Для локальной разработки используется Docker Compose.

## Требования

- Docker с работающим Docker Engine (например, Docker Desktop).
- Docker Compose v2.

Устанавливать PHP, Composer и PostgreSQL на компьютер не требуется.

## Первый запуск

Выполните команды из каталога `backend`:

```bash
cp .env.example .env

docker compose build
docker compose run --rm app composer install
docker compose run --rm app php artisan key:generate
docker compose up -d
docker compose exec app php artisan migrate
```

После запуска доступны следующие сервисы.

| Сервис | Адрес |
| --- | --- |
| Laravel (PHP 8.4) | http://localhost:8000 |
| PostgreSQL 17 | `localhost:5432` |
| pgAdmin 4 | http://localhost:5050 |

## Подключение к PostgreSQL в pgAdmin

Откройте http://localhost:5050 и войдите с учётными данными из `.env`. По умолчанию используются `admin@example.com` и `admin123`.

Затем выберите **Register → Server** и заполните поля:

| Поле | Значение по умолчанию |
| --- | --- |
| General / Name | City Better |
| Connection / Host name/address | `postgres` |
| Connection / Port | `5432` |
| Connection / Maintenance database | `city_better` |
| Connection / Username | `laravel` |
| Connection / Password | `laravel` |

Нажмите **Save**. Внутри Docker сеть использует имя сервиса `postgres`, а с компьютера к базе можно подключиться через `localhost` и порт `POSTGRES_PORT`.

Порты и учётные данные можно изменить в `.env` перед первым запуском. Если меняете `APP_PORT`, обновите также `APP_URL`. Пароли по умолчанию предназначены для локальной разработки.

## Работа с проектом

Запустить уже настроенный проект:

```bash
docker compose up -d
```

Выполнить миграции, запустить тесты или посмотреть логи:

```bash
docker compose exec app php artisan migrate
docker compose exec app php artisan test
docker compose logs -f app
```

Установить обновлённые Composer-зависимости после изменения `composer.lock`:

```bash
docker compose exec app composer install
```

Остановить контейнеры:

```bash
docker compose down
```

Данные PostgreSQL и настройки pgAdmin сохраняются в Docker-томах `postgres_data` и `pgadmin_data` при остановке контейнеров.
