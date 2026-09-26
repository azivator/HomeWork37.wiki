```mermaid
flowchart LR

# Архитектура Recommendation Service

## 1. Общее описание

Recommendation Service — Spring Boot приложение, которое формирует банковские рекомендации для пользователей.

Сервис использует два типа правил:

- статические правила, реализованные в Java-коде;
- динамические правила, которые хранятся в PostgreSQL и могут изменяться без изменения исходного кода.

Приложение также предоставляет REST API, Telegram-бота, management endpoints, кеширование запросов и статистику
срабатывания динамических правил.

---

## 2. Основные компоненты

### RecommendationController

REST-контроллер для получения рекомендаций пользователя.

Endpoint:

```text
GET /recommendation/{userId}
```

Контроллер передает запрос в `RecommendationService`.

---

### RecommendationService

Основной сервис формирования рекомендаций.

Он:

- получает список статических правил;
- проверяет каждое правило для пользователя;
- получает динамические правила;
- проверяет их условия;
- собирает все подходящие рекомендации;
- возвращает итоговый список.

---

### Static Recommendation Rules

Статические правила реализуют интерфейс:

```text
RecommendationRuleSet
```

В проекте используются:

- `SimpleCreditRule`
- `TopSavingRule`
- `Invest500Rule`

Каждое правило самостоятельно проверяет условия для пользователя и возвращает рекомендацию, если условия выполнены.

---

### DynamicRuleService

Сервис отвечает за проверку динамических правил.

Для каждого динамического правила:

1. Получает список условий.
2. Передает каждое условие в `RuleQueryService`.
3. Если все условия выполнены, правило считается сработавшим.
4. Статистика срабатывания увеличивается.

---

### RuleQueryService

Интерпретирует условия динамических правил.

Поддерживает запросы, связанные с:

- использованием определенного типа продукта;
- сравнением суммы транзакций;
- сравнением депозитов и снятий;
- отрицанием результата условия.

---

### DynamicRuleRepository

Работает с PostgreSQL и хранит:

- динамические правила;
- условия динамических правил.

---

### RuleStatsRepository

Хранит и изменяет статистику срабатывания динамических правил.

При каждом успешном срабатывании динамического правила счетчик увеличивается на 1.

---

### RecommendationRepository

Работает с H2 базой транзакций.

Используется для:

- проверки наличия операций по типу продукта;
- подсчета суммы транзакций;
- получения данных, необходимых статическим и динамическим правилам.

Часть запросов кешируется с помощью Caffeine.

---

### UserRepository

Используется Telegram-ботом для поиска пользователя по username.

Источник данных — таблица `USERS` в H2.

---

### TelegramBot

Получает сообщения от Telegram через long polling.

Основные команды:

```text
/start
/recommend username
```

Команда `/recommend` передает username в `TelegramRecommendationService`.

---

### TelegramRecommendationService

Связывает Telegram-бота с основной системой рекомендаций.

Последовательность:

1. Находит пользователя по username.
2. Получает его ID.
3. Передает ID в `RecommendationService`.
4. Формирует текст ответа для Telegram.

---

### ManagementController

Предоставляет служебные endpoints приложения:

```text
POST /management/clear-caches
GET /management/info
```

Используется внешними системами для:

- очистки кешей;
- получения версии и имени приложения.

---

## 3. Хранилища данных

### H2 Database

Используется как источник данных пользователей, продуктов и транзакций.

Основные таблицы:

```text
USERS
PRODUCTS
TRANSACTIONS
```

H2 база используется только для чтения.

---

### PostgreSQL

Используется для хранения динамических данных.

Основные таблицы:

```text
dynamic_rule
rule_query
rule_stats
```

Структурой PostgreSQL управляет Liquibase.

---

## 4. Component Diagram

```mermaid
flowchart LR

    User[User]
    Manager[Manager]
    External[External System]
    Telegram[Telegram API]

    RC[RecommendationController]
    RuleC[RuleController]
    MC[ManagementController]
    Bot[TelegramBot]

    RS[RecommendationService]
    DRS[DynamicRuleService]
    DMS[DynamicRuleManagementService]
    RQS[RuleQueryService]
    TRS[TelegramRecommendationService]
    StatsS[RuleStatsService]

    RR[RecommendationRepository]
    DRR[DynamicRuleRepository]
    SR[RuleStatsRepository]
    UR[UserRepository]

    H2[(H2 Database)]
    PG[(PostgreSQL)]

    User --> RC
    User --> Telegram
    Telegram --> Bot

    Manager --> RuleC
    External --> MC

    RC --> RS
    Bot --> TRS
    TRS --> UR
    TRS --> RS

    RuleC --> DMS
    RuleC --> StatsS

    RS --> RR
    RS --> DRS

    DRS --> RQS
    DRS --> SR

    RQS --> RR

    DMS --> DRR
    StatsS --> SR

    RR --> H2
    UR --> H2

    DRR --> PG
    SR --> PG
```

---

## 5. Алгоритм выдачи рекомендаций

Основной алгоритм включает два независимых источника рекомендаций:

1. Статические правила.
2. Динамические правила.

После проверки обоих типов правил результаты объединяются.

---

## 6. Activity Diagram

```mermaid
flowchart TD

    A([Начало])
    B[Получить userId]
    C[Создать пустой список рекомендаций]

    D[Получить список статических правил]
    E{Есть следующее статическое правило?}
    F[Проверить статическое правило]
    G{Правило выполнено?}
    H[Добавить рекомендацию]

    I[Получить динамические правила]
    J{Есть следующее динамическое правило?}
    K[Получить условия правила]
    L{Есть следующее условие?}
    M[Проверить условие через RuleQueryService]
    N{Условие выполнено?}
    O[Правило не подходит]
    P[Увеличить статистику]
    Q[Добавить динамическую рекомендацию]

    R[Вернуть список рекомендаций]
    S([Конец])

    A --> B
    B --> C
    C --> D

    D --> E
    E -- Да --> F
    F --> G
    G -- Да --> H
    G -- Нет --> E
    H --> E

    E -- Нет --> I

    I --> J
    J -- Да --> K
    K --> L

    L -- Да --> M
    M --> N

    N -- Нет --> O
    O --> J

    N -- Да --> L

    L -- Нет --> P
    P --> Q
    Q --> J

    J -- Нет --> R
    R --> S
```

---

## 7. Взаимодействие компонентов

При запросе рекомендаций:

```text
Client
  ↓
RecommendationController
  ↓
RecommendationService
  ↓
Static Rules + Dynamic Rules
  ↓
RecommendationRepository / DynamicRuleRepository
  ↓
H2 / PostgreSQL
  ↓
RecommendationService
  ↓
Client
```

При запросе через Telegram:

```text
Telegram User
  ↓
Telegram API
  ↓
TelegramBot
  ↓
TelegramRecommendationService
  ↓
UserRepository
  ↓
RecommendationService
  ↓
TelegramBot
  ↓
Telegram API
  ↓
Telegram User
```

---

## 8. Управление схемой базы данных

PostgreSQL схема создается и обновляется автоматически через Liquibase.

При запуске приложения Liquibase:

1. подключается к `recommendation_rules`;
2. проверяет таблицу `databasechangelog`;
3. выполняет еще не примененные changeset;
4. приводит структуру базы данных к актуальному состоянию.

Это позволяет развернуть приложение на новом окружении без ручного создания таблиц.