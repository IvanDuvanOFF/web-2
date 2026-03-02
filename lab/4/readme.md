# Лабораторная работа №4
## Связи в модели данных. PostgreSQL и миграции с Flyway

---

## Цель работы
Расширить проект доставки еды из ЛР-3: добавить сущности `Restaurant` и `Order`, реализовать связи между сущностями (`@OneToMany`, `@ManyToMany`), перейти с H2 на PostgreSQL, внедрить Flyway для управления схемой БД и оптимизировать загрузку связанных данных через `@EntityGraph`.

---

## Что нужно сдать
Ссылку на PR в ваш репозиторий (шаблон у вас есть).

---

## Теоретический блок

### 1) PostgreSQL через docker-compose
В ЛР-3 использовалась H2. Теперь переходим на PostgreSQL, более подходящей для продакшена СУБД.

Ниже представлен примерный `docker-compose.yaml` для PostgreSQL.  
`Да`, для дальнейшей работы вам понадобится `Docker`. Поможет в установке [туториал](./docker-setup.md), ну или ресурсы ниже 😀.

**`docker-compose.yml`:**
```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

Далее необходимо в `application.yml` указать `url`, `username` и `password` для субд.

**`application.yml`:**
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/postgres
    username: postgres
    password: postgres
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true
```

Важно: `ddl-auto` теперь `validate`, а не `update` — схемой управляет Flyway.

**Зависимость в `pom.xml`:**
```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

---

### 2) Flyway: управление схемой БД
Flyway применяет SQL-миграции из `resources/db/migration/` при старте приложения.

**Именование файлов:** `V1__create_users.sql`, `V2__create_restaurants.sql` и т.д.

**Зависимость:**
```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

**Пример миграции:**
```sql
-- V1__create_users.sql
CREATE TABLE users (
    id         BIGSERIAL PRIMARY KEY,
    email      VARCHAR(255) NOT NULL UNIQUE,
    first_name VARCHAR(255) NOT NULL,
    last_name  VARCHAR(255) NOT NULL,
    is_active  BOOLEAN NOT NULL DEFAULT TRUE
);
```

Правила:
1. Не изменяйте уже применённые миграции (Flyway проверяет checksum).
2. Для исправлений создавайте новую миграцию.
3. Номера версий должны идти последовательно.

---

### 3) Связи в JPA

#### @ManyToOne + @OneToMany (Restaurant ↔ Dish)
```kotlin
// DishEntity
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "restaurant_id", nullable = false)
var restaurant: RestaurantEntity? = null

// RestaurantEntity
@OneToMany(mappedBy = "restaurant", cascade = [CascadeType.ALL], orphanRemoval = true)
var dishes: MutableList<DishEntity> = mutableListOf()
```

Ключевые моменты:
1. FK (`restaurant_id`) лежит на стороне `@ManyToOne` (в таблице `dishes`).
2. `mappedBy` указывает, что `@OneToMany` — зеркало, не создаёт дополнительный столбец.
3. `FetchType.LAZY` — обязательно, иначе каждая загрузка Dish потянет Restaurant.

#### @ManyToMany (Order ↔ Dish)
```kotlin
// OrderEntity
@ManyToMany
@JoinTable(
    name = "order_dishes",
    joinColumns = [JoinColumn(name = "order_id")],
    inverseJoinColumns = [JoinColumn(name = "dish_id")]
)
var dishes: MutableSet<DishEntity> = mutableSetOf()
```

`@JoinTable` создаёт промежуточную таблицу `order_dishes` с двумя FK.

---

### 4) @EntityGraph: решение проблемы N+1
Без `@EntityGraph` загрузка списка заказов приводит к N+1: один запрос за заказами + по одному запросу за блюдами каждого заказа.

```kotlin
interface OrderJpaRepository : JpaRepository<OrderEntity, Long> {

    @EntityGraph(attributePaths = ["dishes", "user"])
    fun findWithDetailsById(id: Long): OrderEntity?

    @EntityGraph(attributePaths = ["dishes"])
    override fun findAll(): List<OrderEntity>
}
```

`@EntityGraph` указывает Hibernate загрузить указанные связи одним JOIN-запросом.

---

## Практическое задание

### 1) Поднимите PostgreSQL
1. Создайте `docker-compose.yml` с PostgreSQL.
2. Настройте `application.yml` с подключением к PostgreSQL.
3. Убедитесь, что приложение запускается и подключается к БД.

### 2) Создайте Flyway-миграции
Создайте SQL-файлы в `resources/db/migration/`:
1. `V1__create_users.sql` — таблица `users`.
2. `V2__create_restaurants.sql` — таблица `restaurants`.
3. `V3__create_dishes.sql` — таблица `dishes` с FK `restaurant_id`.
4. `V4__create_orders.sql` — таблица `orders` с FK `user_id`.
5. `V5__create_order_dishes.sql` — промежуточная таблица `order_dishes`.

Установите `ddl-auto=validate`.

### 3) Добавьте новые сущности

#### `Restaurant`
1. `id: Long`
2. `name: String`
3. `address: String`
4. Связь `@OneToMany` → `Dish`

#### `Order`
1. `id: Long`
2. `status: OrderStatus` (enum: `PENDING`, `CONFIRMED`, `DELIVERED`, `CANCELLED`)
3. `createdAt: LocalDateTime`
4. Связь `@ManyToOne` → `User`
5. Связь `@ManyToMany` → `Dish`

#### Обновление `Dish`
1. Добавьте связь `@ManyToOne` → `Restaurant` (поле `restaurant_id`).

### 4) Реализуйте эндпоинты строго по `spec.yaml`

Реализуйте все эндпоинты, описанные в спецификации:
1. CRUD для `Restaurant`.
2. Получение меню ресторана (`GET /api/v1/restaurants/{id}/dishes`).
3. Добавление блюда в ресторан (`POST /api/v1/restaurants/{restaurantId}/dishes`).
4. Создание и чтение заказов (`POST /api/v1/orders`, `GET /api/v1/orders/{id}`).
5. Список заказов с фильтрами (`GET /api/v1/orders`).
6. Обновление статуса заказа (`PATCH /api/v1/orders/{id}/status`).

### 5) Используйте @EntityGraph
1. При загрузке заказа по id — подгружайте блюда и пользователя одним запросом.
2. При загрузке меню ресторана — подгружайте блюда без N+1.
3. Убедитесь через `show-sql=true`, что лишних запросов нет.

### 6) Архитектурные требования
1. Сохраните слоистую / Clean Architecture из ЛР-3.
2. Entity ≠ DTO: явный маппинг между слоями.
3. Mock-репозитории можно убрать — PostgreSQL теперь единственный источник данных.

---

## Критерии оценки (максимум 15 баллов)

| Категория                   | Критерий                                                          | Баллы  |
|:----------------------------|:------------------------------------------------------------------|:------:|
| Штраф                       | Не проходят автотесты                                             |   -7   |
| PostgreSQL + docker-compose | БД поднимается, приложение подключается                           |   2    |
| Flyway                      | Миграции создают полную схему, `ddl-auto=validate`                |   2    |
| Связи: OneToMany            | `Restaurant → Dish` реализован корректно                          |   2    |
| Связи: ManyToMany           | `Order ↔ Dish` через `@JoinTable` или промежуточную Entity        |   2    |
| CRUD: Restaurant            | Полный CRUD работает через API                                    |   2    |
| CRUD: Order                 | Создание и чтение заказов с блюдами                               |   2    |
| @EntityGraph / JOIN FETCH   | N+1 отсутствует при чтении связанных данных                       |   2    |
| Качество решения            | Архитектура, маппинг Entity↔DTO, чистота кода                    |   1    |
| **Итого**                   |                                                                   | **15** |

---

## Мини-чеклист перед сдачей
1. `docker-compose up` поднимает PostgreSQL, приложение подключается.
2. Миграции Flyway создают все таблицы при первом запуске.
3. CRUD для Restaurant и Dish работает через HTTP.
4. Создание заказа с указанием блюд работает.
5. `GET /api/v1/orders/{id}` возвращает заказ с блюдами и информацией о пользователе.
6. В логах (`show-sql=true`) нет лишних запросов при чтении связанных данных.
7. `ddl-auto=validate` — Hibernate не меняет схему, только проверяет.

---

## Что почитать
1. [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
2. [Flyway Documentation](https://documentation.red-gate.com/flyway)
3. [Baeldung — JPA One-to-Many](https://www.baeldung.com/hibernate-one-to-many)
4. [Baeldung — JPA Many-to-Many](https://www.baeldung.com/jpa-many-to-many)
5. [Baeldung — JPA Entity Graph](https://www.baeldung.com/jpa-entity-graph)
6. [PostgreSQL + Docker](https://hub.docker.com/_/postgres)
7. [Spring Boot Flyway Guide](https://www.baeldung.com/database-migrations-with-flyway)
