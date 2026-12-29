# CV Match

## Описание

## Установка

Скопируйте файл `.env.example` и заполните все поля

```bash
cp .env.example .env
```

- `POSTGRES_DB` - название БД в postgres
- `POSTGRES_USER` - имя пользователя с root правами
- `POSTGRES_PASSWORD` - пароль пользователя с root правами
- `POSTGRES_PORT` - порт, через который будет доступна бд


После заполнения поднимите докер композ:
```bash
docker compose --env-file .env up
```

В результате при использовании команды ниже в отдельной консоли, база данных должна быть `(healthy)` спустя пару минут
```bash
docker compose ps
```

