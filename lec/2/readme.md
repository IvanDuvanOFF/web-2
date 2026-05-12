# [Ссылка на презентацию](https://docs.google.com/presentation/d/1UUXAY2y0PzI0INCxxdjWVtElME-z1XCwG3o7ApZ4fZU/edit?usp=sharing)

---

# Лекция 2. Работа с БД: JPA/Hibernate, связи и миграции

## Параметры занятия
- Длительность: `90 минут`
- Формат: `70 минут теория + 10 минут трансляция кода + 10 минут Q&A`
- Связанные лабораторные: `ЛР-3`, `ЛР-4`
- Примечание: live-demo показывается трансляцией экрана, отдельного слайда под demo нет.

## Послайдовый план (36 слайдов)

### Слайд 1. Тема и цель лекции
`На слайде`
- Лекция 2: от объектов к таблицам и обратно
- JPA/Hibernate, связи, миграции
- Цель: научиться строить корректную модель данных

`Текст спикера`
На прошлой лекции мы построили каркас приложения: контроллеры, сервисы, архитектура. Сегодня подключаем базу данных и учимся работать с ней правильно — через ORM, связи и миграции.

---

### Слайд 2. Результаты обучения после лекции
`На слайде`
- Объяснять, зачем нужен ORM и как работает JPA
- Писать derived query methods и JPQL-запросы
- Проектировать связи @OneToMany и @ManyToMany
- Диагностировать и решать проблему N+1
- Управлять схемой БД через Flyway

`Текст спикера`
Если после занятия вы можете объяснить, почему `ddl-auto=update` не годится для production и как EntityGraph решает N+1, цель достигнута.

---

### Слайд 3. План занятия
`На слайде`
- ORM и JPA/Hibernate
- Spring Data JPA и derived methods
- Связи: @OneToMany, @ManyToMany
- Проблема N+1 и @EntityGraph
- Миграции через Flyway

`Текст спикера`
Идём от основ ORM к практическим паттернам работы с данными, которые вы будете использовать в ЛР-3 и ЛР-4.

---

### Слайд 4. Зачем ORM: проблема impedance mismatch
`На слайде`
- Объекты: граф, наследование, поведение
- Таблицы: строки, столбцы, FK
- Ручной маппинг — рутина и источник ошибок

`Картинка`
Слева — граф объектов (Restaurant содержит список Dish), справа — две плоские таблицы с FK. Стрелка между ними с подписью "impedance mismatch".

`Текст спикера`
Объектная модель и реляционная модель устроены по-разному. ORM берёт на себя перевод между ними, чтобы вы думали объектами, а не SQL-строками.

---

### Слайд 5. JPA — спецификация, Hibernate — реализация
`На слайде`
- JPA (Jakarta Persistence API) — набор интерфейсов и аннотаций
- Hibernate — самая распространённая реализация
- Spring Data JPA — удобная обёртка поверх JPA

`Текст спикера`
JPA описывает правила игры, Hibernate их выполняет. Spring Data JPA добавляет сверху генерацию репозиториев и упрощает конфигурацию. Мы работаем с JPA-аннотациями, а Spring подставляет Hibernate под капотом.

---

### Слайд 6. Entity-класс: минимальный пример
`На слайде`
- `@Entity` — класс маппится на таблицу
- `@Id` + `@GeneratedValue` — первичный ключ
- `@Column` — настройки столбца (nullable, unique, length)

`Текст спикера`
Entity это обычный Kotlin-класс с аннотациями. Главное правило: у Entity должен быть конструктор без аргументов. В Kotlin это решается через значения по умолчанию или плагин `jpa`.

`Пример кода`
```kotlin
@Entity
@Table(name = "dishes")
class DishEntity(
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,

    @Column(nullable = false)
    var name: String = "",

    @Column(nullable = false)
    var price: BigDecimal = BigDecimal.ZERO,

    @Column(name = "is_available", nullable = false)
    var isAvailable: Boolean = true
)
```

---

### Слайд 7. Плагины Kotlin для JPA
`На слайде`
- `kotlin-jpa` — генерирует no-arg конструктор для @Entity
- `kotlin-allopen` — открывает Entity-классы (Hibernate требует не-final)
- Без них — ошибки в runtime

`Текст спикера`
Kotlin по умолчанию делает классы `final` и требует все параметры в конструкторе. JPA это не устраивает. Два плагина решают обе проблемы на этапе компиляции.

`Пример кода`
```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.jetbrains.kotlin</groupId>
    <artifactId>kotlin-maven-plugin</artifactId>
    <configuration>
        <compilerPlugins>
            <plugin>jpa</plugin>
            <plugin>all-open</plugin>
        </compilerPlugins>
    </configuration>
</plugin>
```

---

### Слайд 8. Жизненный цикл Entity
`На слайде`
- `New` — создан, но не управляется JPA
- `Managed` — привязан к Persistence Context, изменения отслеживаются
- `Detached` — был managed, но контекст закрыт
- `Removed` — помечен на удаление

`Картинка`
Диаграмма состояний: New --persist()--> Managed --remove()--> Removed. Managed --detach()/close()--> Detached. Detached --merge()--> Managed. Стрелки подписаны методами EntityManager.

`Текст спикера`
Самое важное состояние — Managed. Пока Entity в нём, Hibernate автоматически отслеживает изменения полей и синхронизирует их с БД при flush. Это называется dirty checking.

---

### Слайд 9. Persistence Context и first-level cache
`На слайде`
- Persistence Context живёт в рамках транзакции
- Гарантия: один id → один объект в памяти
- Dirty checking: изменения Managed-сущности записываются в БД автоматически
- `flush()` — синхронизация с БД

`Текст спикера`
Persistence Context — это кэш первого уровня. Если вы дважды загрузите сущность с одним id в одной транзакции, Hibernate вернёт тот же объект. Это и оптимизация, и гарантия консистентности.

---

### Слайд 10. Маппинг типов Kotlin ↔ SQL
`На слайде`
- `String` → `VARCHAR`
- `BigDecimal` → `NUMERIC/DECIMAL`
- `Boolean` → `BOOLEAN`
- `LocalDateTime` → `TIMESTAMP`
- `Enum` → `@Enumerated(EnumType.STRING)` (не ORDINAL!)
- Nullable-типы → nullable столбцы

`Текст спикера`
Используйте `BigDecimal` для денег, никогда `Double`. Enum маппите как STRING, не как ORDINAL — иначе добавление нового значения сломает все существующие записи.

`Пример кода`
```kotlin
@Enumerated(EnumType.STRING)
@Column(nullable = false)
var status: OrderStatus = OrderStatus.CREATED
```

---

### Слайд 11. JpaRepository: что даёт из коробки
`На слайде`
- `save(entity)` — вставка или обновление
- `findById(id)` → `Optional<T>`
- `findAll()` → `List<T>`
- `deleteById(id)`
- `count()`, `existsById(id)`

`Текст спикера`
Вы объявляете интерфейс, наследуетесь от `JpaRepository`, и Spring в runtime создаёт реализацию. Писать SQL для базовых операций не нужно.

`Пример кода`
```kotlin
interface DishJpaRepository : JpaRepository<DishEntity, Long>
```

---

### Слайд 12. Подключение: H2 для разработки, PostgreSQL для прода
`На слайде`
- H2: быстрый старт, файловый или in-memory режим
- PostgreSQL: production-ready
- Переключение через профили Spring

`Текст спикера`
В ЛР-3 вы используете H2. Начиная с ЛР-4, переходите на PostgreSQL. Разница — только в настройках datasource и драйвере. Код репозиториев не меняется, в этом сила абстракции JPA.

`Пример кода`
```yaml
# application-dev.yml (H2)
spring:
  datasource:
    url: jdbc:h2:file:./data/lab3db

# application-prod.yml (PostgreSQL)
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/delivery
```

---

### Слайд 13. Entity ≠ DTO: зачем разделять
`На слайде`
- Entity — маппинг на таблицу, управляется Hibernate
- DTO — контракт API, отдаётся клиенту
- Смешивание → утечка внутренних деталей в API

`Текст спикера`
Если вернуть Entity напрямую из контроллера, клиент увидит технические поля, lazy-прокси упадут с ошибкой вне транзакции, а изменение схемы БД сломает API. Всегда маппите Entity → DTO явно.

`Пример кода`
```kotlin
// Entity
@Entity
class DishEntity(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,
    var name: String = "",
    var price: BigDecimal = BigDecimal.ZERO
)

// DTO
data class DishResponse(val id: Long, val name: String, val price: BigDecimal)

// Маппинг
fun DishEntity.toResponse() = DishResponse(id, name, price)
```

---

### Слайд 14. Derived Query Methods: принцип работы
`На слайде`
- Spring парсит имя метода по ключевым словам
- Генерирует SQL/JPQL автоматически
- Ошибка в имени → ошибка при старте приложения (fail-fast)

`Картинка`
Имя метода `findByNameContainingIgnoreCase` разбирается на токены: `find` (действие) → `By` (разделитель) → `Name` (поле) → `Containing` (оператор LIKE %...%) → `IgnoreCase` (модификатор). Снизу — сгенерированный SQL: `SELECT ... WHERE LOWER(name) LIKE LOWER(?)`.

`Текст спикера`
Это один из самых удобных механизмов Spring Data. Вы просто правильно называете метод, и фреймворк делает всё остальное. При этом если вы допустите опечатку в имени поля, приложение не запустится — это хорошо, ошибка не дойдёт до production.

---

### Слайд 15. Derived methods: действия
`На слайде`
- `findBy...` → `SELECT` (возвращает `List<T>`, `T?`, `Optional<T>`)
- `existsBy...` → `SELECT COUNT(*) > 0` (возвращает `Boolean`)
- `countBy...` → `SELECT COUNT(*)` (возвращает `Long`)
- `deleteBy...` → `DELETE` (возвращает `Unit` или `Long`)

`Текст спикера`
Префикс определяет тип операции. Самый частый — `findBy`. Обратите внимание на возвращаемый тип: если результат может быть один — возвращайте `T?`, если несколько — `List<T>`.

`Пример кода`
```kotlin
interface UserJpaRepository : JpaRepository<UserEntity, Long> {
    fun findByEmail(email: String): UserEntity?
    fun existsByEmail(email: String): Boolean
    fun countByIsActiveTrue(): Long
}
```

---

### Слайд 16. Derived methods: операторы сравнения
`На слайде`
- `Is` / `Equals` — точное совпадение (по умолчанию)
- `Not` — отрицание
- `LessThan`, `GreaterThanEqual` — сравнение
- `Between` — диапазон
- `IsNull`, `IsNotNull` — проверка null
- `True`, `False` — для Boolean-полей

`Текст спикера`
Операторы можно комбинировать. `findByPriceLessThanAndIsAvailableTrue` — найти доступные блюда дешевле указанной цены. Spring разберёт каждое слово и построит правильный WHERE.

`Пример кода`
```kotlin
fun findByPriceBetween(min: BigDecimal, max: BigDecimal): List<DishEntity>
fun findByIsAvailableTrue(): List<DishEntity>
fun findByPriceLessThanEqual(maxPrice: BigDecimal): List<DishEntity>
```

---

### Слайд 17. Derived methods: строковые операторы и сортировка
`На слайде`
- `Containing` → `LIKE %value%`
- `StartingWith` → `LIKE value%`
- `EndingWith` → `LIKE %value`
- `IgnoreCase` — регистронезависимый поиск
- `OrderBy...Asc/Desc` — сортировка

`Текст спикера`
Строковые операторы особенно полезны для поиска. В ЛР-3 у вас есть фильтр `namePart` для блюд — это идеальный кейс для `Containing` + `IgnoreCase`.

`Пример кода`
```kotlin
fun findByNameContainingIgnoreCase(namePart: String): List<DishEntity>
fun findByNameStartingWithOrderByPriceAsc(prefix: String): List<DishEntity>
```

---

### Слайд 18. Derived methods: комбинирование через And / Or
`На слайде`
- `And` — логическое И
- `Or` — логическое ИЛИ
- Можно комбинировать несколько условий
- Длинные имена — сигнал перехода на @Query

`Текст спикера`
Два-три условия через `And` — нормально. Но если имя метода занимает три строки, это сигнал: перейдите на JPQL. Читаемость важнее магии.

`Пример кода`
```kotlin
// Нормально
fun findByIsAvailableTrueAndPriceLessThan(max: BigDecimal): List<DishEntity>

// Уже перебор — лучше @Query
fun findByIsAvailableTrueAndPriceBetweenAndNameContainingIgnoreCaseOrderByPriceAsc(
    min: BigDecimal, max: BigDecimal, name: String
): List<DishEntity>
```

---

### Слайд 19. Когда derived methods не подходят
`На слайде`
- Сложные условия с вложенной логикой
- JOIN между сущностями
- Агрегатные функции (SUM, AVG, COUNT с GROUP BY)
- Подзапросы

`Текст спикера`
Derived methods — инструмент для простых запросов. Для всего остального есть JPQL и аннотация `@Query`.

---

### Слайд 20. JPQL: синтаксис и отличия от SQL
`На слайде`
- JPQL оперирует сущностями и полями, не таблицами и столбцами
- `SELECT d FROM DishEntity d` вместо `SELECT * FROM dishes`
- Параметры через `:name` или `?1`
- Поддержка JOIN, WHERE, ORDER BY, GROUP BY

`Текст спикера`
Ключевое отличие от SQL: в JPQL вы обращаетесь к Java/Kotlin-классам и их полям, а не к таблицам и столбцам. Hibernate сам транслирует JPQL в SQL для конкретной СУБД.

`Пример кода`
```kotlin
interface DishJpaRepository : JpaRepository<DishEntity, Long> {

    @Query("""
        SELECT d FROM DishEntity d
        WHERE d.isAvailable = true
          AND (:namePart IS NULL OR LOWER(d.name) LIKE LOWER(CONCAT('%', :namePart, '%')))
        ORDER BY d.price ASC
    """)
    fun findAvailableByNamePart(@Param("namePart") namePart: String?): List<DishEntity>
}
```

---

### Слайд 21. Типы связей: обзор
`На слайде`
- `@ManyToOne` — много к одному (Dish → Restaurant)
- `@OneToMany` — один ко многим (Restaurant → Dishes)
- `@ManyToMany` — много ко многим (Order ↔ Dish)
- `@OneToOne` — один к одному (редко нужен)

`Картинка`
ER-диаграмма Food Delivery: Restaurant (1) ---< Dish (N), Order (N) >---< Dish (N). Подписаны типы аннотаций на каждой связи.

`Текст спикера`
Связи — центральная тема ЛР-4. Сейчас разберём каждую по отдельности: как она маппится на таблицы, какие аннотации использовать и какие подводные камни ждут.

---

### Слайд 22. @ManyToOne: базовый случай
`На слайде`
- FK всегда на стороне "many"
- `@JoinColumn` — имя FK-столбца
- Самая простая и частая связь
- В БД: столбец `restaurant_id` в таблице `dishes`

`Текст спикера`
`@ManyToOne` — рабочая лошадка JPA. Dish принадлежит одному Restaurant, FK лежит в таблице dishes. Это повторяет обычный SQL.

`Пример кода`
```kotlin
@Entity
@Table(name = "dishes")
class DishEntity(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,

    var name: String = "",

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "restaurant_id", nullable = false)
    var restaurant: RestaurantEntity? = null
)
```

---

### Слайд 23. @OneToMany: обратная сторона связи
`На слайде`
- `mappedBy` указывает на поле-владельца (ManyToOne)
- Не создаёт дополнительных столбцов
- Без `mappedBy` Hibernate создаст промежуточную таблицу (обычно не то, что нужно)

`Текст спикера`
`@OneToMany` — это зеркало `@ManyToOne`. Она не владеет FK, а ссылается на другую сторону через `mappedBy`. Если забыть `mappedBy`, Hibernate создаст лишнюю join-таблицу — частая ошибка на старте.

`Пример кода`
```kotlin
@Entity
@Table(name = "restaurants")
class RestaurantEntity(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,

    var name: String = "",

    @OneToMany(mappedBy = "restaurant", cascade = [CascadeType.ALL], orphanRemoval = true)
    var dishes: MutableList<DishEntity> = mutableListOf()
)
```

---

### Слайд 24. Cascade: каскадные операции
`На слайде`
- `CascadeType.PERSIST` — сохранить родитель → сохраняются дети
- `CascadeType.MERGE` — обновить родитель → обновляются дети
- `CascadeType.REMOVE` — удалить родитель → удаляются дети
- `CascadeType.ALL` — все каскады разом
- `orphanRemoval = true` — удалить ребёнка, если убрали из коллекции

`Текст спикера`
Каскады удобны, но опасны. `CascadeType.REMOVE` на большой коллекции — это N отдельных DELETE-запросов. Для массового удаления лучше использовать JPQL `DELETE`.

---

### Слайд 25. Добавление и удаление в двунаправленной связи
`На слайде`
- Нужно обновлять обе стороны связи
- Помогают convenience-методы в Entity
- Если обновить только одну сторону — состояние рассинхронизируется

`Текст спикера`
Это частый источник багов. Hibernate отслеживает owning side (`@ManyToOne`), но для консистентности объектного графа в памяти обновляйте обе стороны.

`Пример кода`
```kotlin
// В RestaurantEntity
fun addDish(dish: DishEntity) {
    dishes.add(dish)
    dish.restaurant = this
}

fun removeDish(dish: DishEntity) {
    dishes.remove(dish)
    dish.restaurant = null
}
```

---

### Слайд 26. @ManyToMany: промежуточная таблица
`На слайде`
- Связь через join-таблицу (например, `order_dishes`)
- `@JoinTable` определяет имя таблицы и FK
- Одна сторона — владелец, вторая — `mappedBy`

`Текст спикера`
`@ManyToMany` — типичная связь для Order и Dish: в одном заказе несколько блюд, одно блюдо может быть в разных заказах. Hibernate генерирует промежуточную таблицу автоматически.

`Пример кода`
```kotlin
@Entity
@Table(name = "orders")
class OrderEntity(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,

    @ManyToMany
    @JoinTable(
        name = "order_dishes",
        joinColumns = [JoinColumn(name = "order_id")],
        inverseJoinColumns = [JoinColumn(name = "dish_id")]
    )
    var dishes: MutableSet<DishEntity> = mutableSetOf()
)
```

---

### Слайд 27. @ManyToMany через промежуточную Entity
`На слайде`
- Когда в связи есть дополнительные данные (количество, цена на момент заказа)
- `@ManyToMany` заменяется на два `@OneToMany` + `@ManyToOne`
- Промежуточная Entity: `OrderItem(order, dish, quantity, priceAtOrder)`

`Текст спикера`
Чистый `@ManyToMany` подходит, когда связь — просто связь. Но если нужно хранить количество или цену на момент заказа, вам нужна промежуточная сущность. В Food Delivery это более реалистичный вариант.

`Пример кода`
```kotlin
@Entity
@Table(name = "order_items")
class OrderItemEntity(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    var order: OrderEntity? = null,

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "dish_id")
    var dish: DishEntity? = null,

    var quantity: Int = 1,
    var priceAtOrder: BigDecimal = BigDecimal.ZERO
)
```

---

### Слайд 28. FetchType: LAZY vs EAGER
`На слайде`
- `LAZY` — данные загружаются при первом обращении к коллекции
- `EAGER` — данные загружаются сразу вместе с родителем
- Дефолты: `@ManyToOne` → EAGER, `@OneToMany` / `@ManyToMany` → LAZY
- Правило: ставьте LAZY везде, загружайте явно когда нужно

`Текст спикера`
EAGER — ловушка. Кажется удобным, но при загрузке списка ресторанов вы получите все блюда всех ресторанов, даже если они не нужны. Всегда используйте LAZY и подгружайте связи явно, когда они действительно нужны.

---

### Слайд 29. Проблема N+1
`На слайде`
- 1 запрос: загрузить список ресторанов
- N запросов: для каждого ресторана отдельный запрос за блюдами
- Итого: 1 + N запросов вместо 1-2

`Картинка`
Лог SQL-запросов: первый `SELECT * FROM restaurants` (1 запрос), затем N одинаковых `SELECT * FROM dishes WHERE restaurant_id = ?` — по одному на каждый ресторан. Рядом — счётчик: "10 ресторанов = 11 запросов".

`Текст спикера`
N+1 — самая частая проблема производительности в JPA. Вы её не заметите на 5 записях, но на 1000 — получите 1001 запрос. Включайте `show-sql=true` при разработке и считайте запросы.

---

### Слайд 30. Решение N+1: JOIN FETCH в JPQL
`На слайде`
- `JOIN FETCH` загружает связь одним запросом
- Hibernate генерирует SQL с JOIN
- Подходит для конкретных use-case

`Текст спикера`
`JOIN FETCH` — прямое указание Hibernate: загрузи связанные данные в одном запросе. Это самый явный и контролируемый способ.

`Пример кода`
```kotlin
@Query("""
    SELECT r FROM RestaurantEntity r
    JOIN FETCH r.dishes
    WHERE r.id = :id
""")
fun findByIdWithDishes(@Param("id") id: Long): RestaurantEntity?
```

---

### Слайд 31. Решение N+1: @EntityGraph
`На слайде`
- Декларативный подход: указываем какие связи загрузить
- Не нужно писать JPQL
- Работает с derived methods и стандартными методами
- `attributePaths` — список полей для подгрузки

`Текст спикера`
`@EntityGraph` — более чистый подход. Вы аннотируете метод репозитория, и Spring Data подставляет JOIN автоматически. Хорошо сочетается с derived methods.

`Пример кода`
```kotlin
interface RestaurantJpaRepository : JpaRepository<RestaurantEntity, Long> {

    @EntityGraph(attributePaths = ["dishes"])
    fun findWithDishesById(id: Long): RestaurantEntity?

    @EntityGraph(attributePaths = ["dishes"])
    override fun findAll(): List<RestaurantEntity>
}
```

---

### Слайд 32. JOIN FETCH vs @EntityGraph: когда что
`На слайде`
- `@EntityGraph`: простые случаи, derived methods, переиспользуемые графы
- `JOIN FETCH`: сложные запросы с фильтрами, WHERE по связанной сущности
- Можно комбинировать в одном проекте

`Текст спикера`
Нет единственного правильного ответа. Для простого "загрузить ресторан с блюдами" — `@EntityGraph`. Для "найти рестораны, у которых есть блюда дешевле 500 рублей" — `JOIN FETCH` в JPQL, потому что нужен WHERE по связанной сущности.

---

### Слайд 33. Зачем миграции: проблема ddl-auto
`На слайде`
- `ddl-auto=update` — Hibernate меняет схему автоматически
- Не удаляет столбцы, не переименовывает, не добавляет индексы
- На проде: непредсказуемые изменения без отката
- Миграции: версионированные SQL-скрипты

`Картинка`
Два сценария. Сверху: `ddl-auto=update`, стрелка к БД с надписью "что-то изменилось, надеемся на лучшее". Снизу: Flyway, пронумерованные SQL-файлы (V1, V2, V3), стрелка к БД с надписью "точно знаем что и когда".

`Текст спикера`
`ddl-auto=update` подходит для быстрого прототипирования. Но в команде и на production схема должна быть воспроизводимой. Миграции — это git для схемы базы данных.

---

### Слайд 34. Flyway: как работает
`На слайде`
- SQL-файлы в `resources/db/migration/`
- Именование: `V1__create_users.sql`, `V2__create_dishes.sql`
- Flyway ведёт таблицу `flyway_schema_history`
- При старте приложения: применяются только новые миграции

`Текст спикера`
Flyway при каждом запуске смотрит в свою служебную таблицу, какие миграции уже применены, и выполняет только новые. Это безопасно и идемпотентно.

`Пример кода`
```
resources/
  db/
    migration/
      V1__create_restaurants.sql
      V2__create_dishes.sql
      V3__create_orders.sql
      V4__add_order_items.sql
```

---

### Слайд 35. Пример миграции
`На слайде`
- SQL-скрипт создаёт таблицы и FK
- Каждая миграция — атомарная операция
- После применения — файл нельзя изменять

`Текст спикера`
Обратите внимание: `ddl-auto` нужно переключить на `validate` или `none`, когда подключаете Flyway. Иначе Hibernate и Flyway будут конфликтовать за схему.

`Пример кода`
```sql
-- V2__create_dishes.sql
CREATE TABLE dishes (
    id            BIGSERIAL PRIMARY KEY,
    name          VARCHAR(255) NOT NULL,
    price         NUMERIC(10, 2) NOT NULL,
    is_available  BOOLEAN NOT NULL DEFAULT TRUE,
    restaurant_id BIGINT NOT NULL,
    CONSTRAINT fk_dish_restaurant
        FOREIGN KEY (restaurant_id) REFERENCES restaurants(id)
);
```

---

### Слайд 36. Типичные ошибки с миграциями
`На слайде`
- Изменение уже применённой миграции → checksum mismatch
- Пропуск номера версии → Flyway не подхватит файл
- Деструктивные миграции без бэкапа (DROP TABLE)
- Забытый `ddl-auto=validate` при включённом Flyway

`Текст спикера`
Если вам нужно исправить ошибку в уже применённой миграции, не правьте старый файл. Создайте новую миграцию с исправлением. Flyway проверяет контрольную сумму каждого файла и не запустится, если обнаружит расхождение.

---

### Слайд 37. Обзорно: Liquibase как альтернатива
`На слайде`
- Формат: XML, YAML, JSON или SQL
- Встроенный diff и rollback
- Changeset вместо версий
- Выбор Flyway vs Liquibase — вопрос предпочтений команды

`Текст спикера`
Liquibase популярен в enterprise. Его формат changeSet позволяет описывать миграции декларативно и автоматически генерировать rollback. В нашем курсе мы используем Flyway за его простоту, но знать о Liquibase полезно.

---

### Слайд 38. Чеклист: хорошая модель данных в проекте
`На слайде`
- Entity отделены от DTO
- `FetchType.LAZY` везде, подгрузка через @EntityGraph / JOIN FETCH
- Derived methods для простых запросов, JPQL для сложных
- Схема управляется миграциями, `ddl-auto=validate`
- `show-sql=true` в dev, проверка количества запросов

`Текст спикера`
Этот чеклист — минимум, который должен быть в каждом проекте на JPA. Если любой из пунктов не выполнен, в production вас ждут проблемы.

---

### Слайд 39. Итоги и связь с лабораторными
`На слайде`
- `ЛР-3`: derived methods + JPQL, mock vs JPA, два источника данных
- `ЛР-4`: @OneToMany, @ManyToMany, @EntityGraph, Flyway
- Ключевая цель: корректная модель данных + управляемая схема

`Текст спикера`
В ЛР-3 вы подключаете базу данных и пишете свои первые derived methods и JPQL-запросы. В ЛР-4 добавляете связи между сущностями и переходите на Flyway. Всё, о чём мы говорили сегодня, вы закрепите руками.

## Блок трансляции кода (без отдельного слайда)
1. Создать Entity `RestaurantEntity` и `DishEntity` с `@OneToMany` / `@ManyToOne`.
2. Показать derived method `findByNameContainingIgnoreCase` и JPQL-запрос с `@Query`.
3. Загрузить список ресторанов, обратиться к `dishes` — продемонстрировать N+1 в логах (`show-sql=true`).
4. Добавить `@EntityGraph` — показать что теперь один запрос с JOIN.
5. Создать Flyway-миграцию `V1__create_restaurants_and_dishes.sql`, переключить `ddl-auto` на `validate`.

## Материалы к лекции
- Spring Data JPA Reference: `https://docs.spring.io/spring-data/jpa/reference/`
- Hibernate ORM Documentation: `https://hibernate.org/orm/documentation/`
- Flyway Documentation: `https://documentation.red-gate.com/flyway`
- Spring Data JPA — Query Methods: `https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html`
- Baeldung — JPA Entity Graph: `https://www.baeldung.com/jpa-entity-graph`
- Baeldung — Spring Data Derived Queries: `https://www.baeldung.com/spring-data-derived-queries`
- Baeldung — JPA One-to-Many: `https://www.baeldung.com/hibernate-one-to-many`
