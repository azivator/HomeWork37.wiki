# Recommendation Service REST API

Базовый адрес при локальном запуске:

```text
http://localhost:8080
```

Основные endpoints:

| Method | Endpoint | Назначение |
|---|---|---|
| GET | `/recommendation/{userId}` | Получение рекомендаций |
| POST | `/rule` | Создание динамического правила |
| GET | `/rule` | Получение динамических правил |
| DELETE | `/rule/{productId}` | Удаление динамического правила |
| GET | `/rule/stats` | Получение статистики |
| POST | `/management/clear-caches` | Очистка кеша |
| GET | `/management/info` | Информация о приложении |

## OpenAPI specification

```yaml
openapi: 3.0.3

info:
  title: Recommendation Service API
  version: 0.0.1-SNAPSHOT
  description: REST API сервиса рекомендаций.

servers:
  - url: http://localhost:8080
    description: Local server

paths:

  /recommendation/{userId}:
    get:
      summary: Получить рекомендации пользователя
      tags:
        - Recommendations
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Список рекомендаций пользователя
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecommendationResponse'

  /rule:
    get:
      summary: Получить все динамические правила
      tags:
        - Dynamic Rules
      responses:
        '200':
          description: Список динамических правил
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RuleListResponse'

    post:
      summary: Создать динамическое правило
      tags:
        - Dynamic Rules
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DynamicRuleRequest'
      responses:
        '200':
          description: Правило создано
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DynamicRule'

  /rule/{productId}:
    delete:
      summary: Удалить динамическое правило
      tags:
        - Dynamic Rules
      parameters:
        - name: productId
          in: path
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Правило удалено

  /rule/stats:
    get:
      summary: Получить статистику динамических правил
      tags:
        - Rule Statistics
      responses:
        '200':
          description: Статистика правил
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RuleStatsResponse'

  /management/clear-caches:
    post:
      summary: Очистить кеш приложения
      tags:
        - Management
      responses:
        '204':
          description: Кеш очищен

  /management/info:
    get:
      summary: Получить информацию о приложении
      tags:
        - Management
      responses:
        '200':
          description: Информация о приложении
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ServiceInfoResponse'

components:
  schemas:

    Recommendation:
      type: object
      properties:
        name:
          type: string
          example: Top Saving
        id:
          type: string
          example: 59efc529-2fff-41af-baff-90ccd7402925
        text:
          type: string
          example: Описание рекомендации

    RecommendationResponse:
      type: object
      properties:
        user_id:
          type: string
        recommendations:
          type: array
          items:
            $ref: '#/components/schemas/Recommendation'

    RuleQuery:
      type: object
      properties:
        query:
          type: string
          example: USER_OF
        arguments:
          type: array
          items:
            type: string
        negate:
          type: boolean
          example: false

    DynamicRuleRequest:
      type: object
      required:
        - product_name
        - product_id
        - product_text
        - rule
      properties:
        product_name:
          type: string
        product_id:
          type: string
        product_text:
          type: string
        rule:
          type: array
          items:
            $ref: '#/components/schemas/RuleQuery'

    DynamicRule:
      allOf:
        - $ref: '#/components/schemas/DynamicRuleRequest'
        - type: object
          properties:
            id:
              type: integer
              format: int64

    RuleListResponse:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/DynamicRule'

    RuleStat:
      type: object
      properties:
        rule_id:
          type: integer
          format: int64
        count:
          type: integer
          format: int64

    RuleStatsResponse:
      type: object
      properties:
        stats:
          type: array
          items:
            $ref: '#/components/schemas/RuleStat'

    ServiceInfoResponse:
      type: object
      properties:
        name:
          type: string
          example: recommendation-service
        version:
          type: string
          example: 0.0.1-SNAPSHOT
```