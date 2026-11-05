# Mini Helpdesk API

Небольшой REST API для обработки пользовательских обращений.

## Стек
- Java 21
- Spring Boot 3.5
- Spring Web, Spring Data JPA, Hibernate
- PostgreSQL
- Maven
- Jakarta Bean Validation

## Запуск

Нужны JDK 21+, Maven и Docker.

1. Запустить PostgreSQL:

```bash
docker compose up -d
```

2. Запустить приложение:

```bash
mvn spring-boot:run
```

API будет доступно на `http://localhost:8080`.

Настройки подключения можно переопределить переменными `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`.

> Для учебного проекта используется `ddl-auto: update`. Для production лучше подключить Flyway или Liquibase и использовать `ddl-auto: validate`.

## API

### Создать заявку

`POST /api/tickets`

```json
{
  "title": "Не работает авторизация",
  "description": "При входе получаю ошибку 500",
  "priority": "HIGH",
  "createdBy": "alex"
}
```

### Получить список заявок

`GET /api/tickets?page=0&size=10&status=OPEN&priority=HIGH&query=авторизация&sort=createdAt,desc`

Фильтры `status`, `priority`, `query` необязательны. Размер страницы — от 1 до 100.

Допустимые статусы: `OPEN`, `IN_PROGRESS`, `CLOSED`.

Допустимые приоритеты: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.

### Получить заявку

`GET /api/tickets/{id}`

### Изменить статус

`PATCH /api/tickets/{id}/status`

```json
{
  "status": "IN_PROGRESS"
}
```

Бизнес-правила:
- Нельзя перевести `OPEN` сразу в `CLOSED`.
- Нельзя повторно открыть `CLOSED`.

### Добавить комментарий

`POST /api/tickets/{ticketId}/comments`

```json
{
  "message": "Проверяем проблему",
  "author": "support-agent"
}
```

### Получить комментарии

`GET /api/tickets/{ticketId}/comments`

### Удалить заявку

`DELETE /api/tickets/{id}`

## Примеры cURL

```bash
curl -X POST http://localhost:8080/api/tickets \
  -H "Content-Type: application/json" \
  -d '{"title":"Не работает вход","description":"Ошибка 500","priority":"HIGH","createdBy":"alex"}'

curl "http://localhost:8080/api/tickets?page=0&size=10&status=OPEN"
```

## Структура

- `controller` — HTTP endpoints
- `service` — бизнес-логика
- `repository` — доступ к БД
- `entity` — JPA-сущности
- `dto` — входные и выходные модели
- `mapper` — преобразование Entity в DTO
- `exception` — обработка ошибок

## Ограничения MVP

Авторизация и роли не реализованы: `createdBy` и `author` пока передаются в запросе. Для следующей версии стоит добавить Spring Security, пользователей и миграции Flyway.
