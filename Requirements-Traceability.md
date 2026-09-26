# Requirements Traceability

Документ связывает требования Recommendation Service с реализацией проекта и GitHub Issues.

## User Stories

| Requirement | Описание                              | Реализация                                          | GitHub Issue |
|-------------|---------------------------------------|-----------------------------------------------------|--------------|
| US-01       | Получение рекомендаций через REST API | `RecommendationController`, `RecommendationService` | #4           |
| US-02       | Создание динамического правила        | `RuleController`, `DynamicRuleManagementService`    | #5           |
| US-03       | Просмотр динамических правил          | `RuleController`, `DynamicRuleRepository`           | #5           |
| US-04       | Удаление динамического правила        | `RuleController`, `DynamicRuleRepository`           | #5           |
| US-05       | Статистика динамических правил        | `RuleStatsService`, `RuleStatsRepository`           | #6           |
| US-06       | Рекомендации через Telegram           | `TelegramBot`, `TelegramRecommendationService`      | #7           |
| US-07       | Справка Telegram-бота                 | `TelegramBot`                                       | #7           |
| US-08       | Очистка кеша                          | `ManagementController`, `RecommendationRepository`  | #8           |
| US-09       | Информация о приложении               | `ManagementController`, `ServiceInfoResponse`       | #8           |

## Нефункциональные требования

| Requirement | Описание                                  | Реализация                                                  | GitHub Issue |
|-------------|-------------------------------------------|-------------------------------------------------------------|--------------|
| NFR-01      | Java 17 и Spring Boot                     | `pom.xml`                                                   | #4           |
| NFR-02      | Хранение транзакционных данных в H2       | H2 datasource, `RecommendationRepository`, `UserRepository` | #4           |
| NFR-03      | Хранение динамических правил в PostgreSQL | PostgreSQL datasource, repositories                         | #5           |
| NFR-04      | Управление схемой через Liquibase         | Liquibase changelog                                         | #5           |
| NFR-05      | Кеширование запросов                      | Caffeine, `RecommendationRepository`                        | #6           |
| NFR-06      | Автоматическое тестирование               | JUnit, Mockito, `src/test`                                  | #8           |
| NFR-07      | Maven-сборка в JAR                        | `pom.xml`, Maven Wrapper                                    | #8           |
| NFR-08      | Внешняя конфигурация секретов             | Spring Boot configuration / environment variables           | #8           |

## GitHub Issues

[#4](https://github.com/azivator/HomeWork37/issues/4)

Связанные требования:

- US-01
- NFR-01
- NFR-02

Реализованы REST API получения рекомендаций, H2 datasource и статические правила рекомендаций.

[#5](https://github.com/azivator/HomeWork37/issues/5)

Связанные требования:

- US-02
- US-03
- US-04
- NFR-03
- NFR-04

Реализованы PostgreSQL, Liquibase и управление динамическими правилами.

[#6](https://github.com/azivator/HomeWork37/issues/6)

Связанные требования:

- US-05
- NFR-05

Реализованы статистика срабатывания динамических правил и Caffeine cache.

[#7](https://github.com/azivator/HomeWork37/issues/7)

Связанные требования:

- US-06
- US-07

Реализован Telegram-бот с командами `/start` и `/recommend username`.

### [#8](https://github.com/azivator/HomeWork37/issues/8)

Связанные требования:

- US-08
- US-09
- NFR-06
- NFR-07
- NFR-08

Реализованы management endpoints, автоматические тесты, Maven/JAR build и внешняя конфигурация приложения.

## Traceability Summary

Все функциональные и нефункциональные требования связаны как минимум с одним GitHub Issue.

| Issue | Requirements                         |
|-------|--------------------------------------|
| #4    | US-01, NFR-01, NFR-02                |
| #5    | US-02, US-03, US-04, NFR-03, NFR-04  |
| #6    | US-05, NFR-05                        |
| #7    | US-06, US-07                         |
| #8    | US-08, US-09, NFR-06, NFR-07, NFR-08 |