# Deployment Guide

## 1. Требования

Для запуска Recommendation Service необходимы:

- Java 17
- PostgreSQL
- Maven Wrapper, входящий в состав проекта
- доступ к Telegram Bot API для работы Telegram-бота

Отдельно устанавливать Maven не требуется, так как проект содержит Maven Wrapper:

```text
mvnw
mvnw.cmd
```

---

## 2. Базы данных

Приложение использует две базы данных:

- H2 — данные пользователей, продуктов и транзакций;
- PostgreSQL — динамические правила и статистика их срабатывания.

### H2

Файл H2 находится в проекте:

```text
src/main/resources/transaction.mv.db
```

Дополнительно создавать H2 базу данных не требуется.

### PostgreSQL

Перед первым запуском необходимо создать пустую PostgreSQL базу данных:

```text
recommendation_rules
```

Например, через pgAdmin:

```text
Servers
→ PostgreSQL
→ Databases
→ Create
→ Database
```

Название:

```text
recommendation_rules
```

Таблицы вручную создавать не требуется.

После запуска приложения Liquibase автоматически создаст и обновит необходимую структуру базы данных.

Основные таблицы приложения:

```text
dynamic_rule
rule_query
rule_stats
```

Liquibase также создает собственные служебные таблицы.

---

## 3. Конфигурация PostgreSQL

Пример конфигурации подключения:

```properties
rules.datasource.url=jdbc:postgresql://localhost:5432/recommendation_rules
rules.datasource.username=postgres
rules.datasource.password=${RULES_DB_PASSWORD}
rules.datasource.driver-class-name=org.postgresql.Driver
```

Значения могут отличаться в зависимости от установленного PostgreSQL.

Пароль базы данных не рекомендуется хранить непосредственно в Git-репозитории.

---

## 4. Конфигурация Telegram

Для работы Telegram-бота необходим токен.

Рекомендуемая конфигурация:

```properties
telegram.bot.token=${TELEGRAM_BOT_TOKEN}
```

Токен Telegram-бота не должен храниться в Git-репозитории.

---

## 5. Environment Variables

Перед запуском приложения необходимо определить следующие переменные среды:

```text
RULES_DB_PASSWORD
TELEGRAM_BOT_TOKEN
```

### Windows / PowerShell

Переменные можно временно установить для текущей PowerShell-сессии:

```powershell
$env:RULES_DB_PASSWORD="your_postgresql_password"
$env:TELEGRAM_BOT_TOKEN="your_telegram_bot_token"
```

После этого приложение необходимо запускать из той же PowerShell-сессии.

Также переменные можно добавить через IntelliJ IDEA:

```text
Run
→ Edit Configurations
→ Environment variables
```

---

## 6. Сборка проекта

Перед сборкой необходимо убедиться, что PostgreSQL запущен и база:

```text
recommendation_rules
```

существует.

### Windows

В корневой директории проекта выполнить:

```powershell
.\mvnw.cmd clean package
```

### Linux / macOS

```bash
./mvnw clean package
```

Во время сборки Maven:

1. компилирует приложение;
2. запускает автоматические тесты;
3. создает JAR-файл.

При успешной сборке будет отображено:

```text
BUILD SUCCESS
```

---

## 7. Запуск приложения

После успешной сборки JAR-файл находится в директории:

```text
target/
```

Пример запуска:

```bash
java -jar target/recommendation-service-0.0.1-SNAPSHOT.jar
```

После успешного запуска приложение доступно по адресу:

```text
http://localhost:8080
```

---

## 8. Первый запуск на новом компьютере

Последовательность развертывания:

1. Установить Java 17.
2. Установить PostgreSQL.
3. Клонировать Git-репозиторий проекта.
4. Создать PostgreSQL базу `recommendation_rules`.
5. Настроить пароль PostgreSQL.
6. Настроить Telegram Bot Token.
7. Запустить PostgreSQL.
8. Выполнить Maven-сборку.
9. Запустить приложение.

При первом запуске Liquibase автоматически создаст необходимые таблицы PostgreSQL.

---

## 9. Проверка работы приложения

После запуска можно проверить служебную информацию:

```http
GET /management/info
```

Проверить получение рекомендаций:

```http
GET /recommendation/{userId}
```

Проверить список динамических правил:

```http
GET /rule
```

Проверить статистику:

```http
GET /rule/stats
```

Очистить кеш:

```http
POST /management/clear-caches
```

Telegram-бот можно проверить командами:

```text
/start
/recommend username
```

---

## 10. Возможные проблемы

### Database does not exist

Ошибка:

```text
FATAL: database "recommendation_rules" does not exist
```

означает, что PostgreSQL работает, но база данных еще не создана.

Необходимо создать пустую базу:

```text
recommendation_rules
```

После этого Liquibase самостоятельно создаст таблицы.

### Password authentication failed

Ошибка:

```text
password authentication failed for user "postgres"
```

означает, что указан неправильный пароль PostgreSQL.

Необходимо проверить значение:

```text
RULES_DB_PASSWORD
```

### Telegram-бот не запускается

Необходимо проверить:

- значение `TELEGRAM_BOT_TOKEN`;
- доступ компьютера к интернету;
- что одновременно не запущен другой экземпляр приложения с тем же Telegram Bot Token.

---

## 11. Безопасность

В Git-репозиторий не должны попадать:

- пароль PostgreSQL;
- Telegram Bot Token;
- другие секретные данные.

Для секретных значений рекомендуется использовать environment variables.