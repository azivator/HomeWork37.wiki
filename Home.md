# Recommendation Service

Recommendation Service — Spring Boot приложение для формирования банковских рекомендаций пользователям.

Сервис анализирует историю транзакций пользователя и формирует рекомендации на основе статических и динамических правил.

## Основные возможности

- получение рекомендаций через REST API;
- статические правила рекомендаций;
- динамические правила рекомендаций;
- управление динамическими правилами;
- статистика срабатывания динамических правил;
- кеширование запросов;
- очистка кеша через Management API;
- получение информации о приложении;
- получение рекомендаций через Telegram-бота.

## Technology Stack

- Java 17
- Spring Boot
- Spring Web
- Spring JDBC
- H2 Database
- PostgreSQL
- Liquibase
- Caffeine Cache
- Telegram Bot API
- Maven
- JUnit
- Mockito

## Databases

### H2

Используется для хранения исходных данных:

- пользователей;
- продуктов;
- транзакций.

### PostgreSQL

Используется для хранения:

- динамических правил;
- условий динамических правил;
- статистики срабатывания правил.

## Documentation

- [Requirements](Requirements)
- [Architecture](Architecture)
- [REST API](REST-API)
- [Deployment](Deployment)
- [Requirements Traceability](Requirements-Traceability)

## Repository

Исходный код проекта находится в репозитории `HomeWork37`.