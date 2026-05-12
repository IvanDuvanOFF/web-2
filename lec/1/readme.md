# [Ссылка на презентацию](https://docs.google.com/presentation/d/1Z22OFngGCxDS1XyTL-TEibT-fxc0lmSSfr9vmkLiIko/edit?usp=sharing)

---

# Лекция 1. Kotlin, Spring Boot, SOLID и Clean Architecture

## Параметры занятия
- Длительность: `90 минут`
- Формат: `70 минут теория + 10 минут трансляция кода + 10 минут Q&A`
- Связанные лабораторные: `ЛР-1`, `ЛР-2`
- Примечание: live-demo показывается трансляцией экрана, отдельного слайда под demo нет.

## Послайдовый план (34 слайда)

### Слайд 1. Тема и цель лекции
`На слайде`
- Лекция 1: старт backend-разработки
- Стек курса: Kotlin + Spring Boot
- Цель: заложить правильный инженерный фундамент

`Текст спикера`
Сегодня формируем базу, на которой будет строиться весь семестр: от первого контроллера до production-практик.

---

### Слайд 2. Результаты обучения после лекции
`На слайде`
- Понимать цикл обработки HTTP-запроса
- Объяснять роли слоев приложения
- Аргументировать выбор Kotlin + Spring Boot
- Понимать основы SOLID и Clean Architecture

`Текст спикера`
Если после занятия вы можете объяснить, где должна жить бизнес-логика и почему зависимости направлены внутрь домена, цель достигнута.

---

### Слайд 3. План занятия
`На слайде`
- Backend и API-основы
- Kotlin и Spring Boot в практике
- Архитектурные принципы: SOLID
- Clean Architecture на старте проекта

`Текст спикера`
Идем от базовых понятий к архитектурным решениям, чтобы вы сразу писали код, который можно развивать.

---

### Слайд 4. Роль backend в продукте
`На слайде`
- Бизнес-правила
- Интеграции и данные
- Безопасность и надежность
- Контракт с клиентами

`Текст спикера`
Backend это не "прокси до базы", а центр принятия инженерных решений по качеству и устойчивости.

---

### Слайд 5. Жизненный цикл запроса
`На слайде`
- Client -> Controller -> Service -> Repository -> DB
- DB -> Service -> Controller -> Response
- Ошибки обрабатываются на каждом шаге

`Текст спикера`
Эта цепочка будет повторяться почти во всех лабораторных. Важно сразу видеть ее как систему, а не как набор случайных классов.

---

### Слайд 6. HTTP-методы и смысл
`На слайде`
- `GET`: чтение
- `POST`: создание
- `PUT`: полная замена
- `DELETE`: удаление

`Текст спикера`
Семантика метода это часть контракта API. Неправильный метод почти всегда приводит к путанице и проблемам интеграции.

---

### Слайд 7. Коды ответа и поведение API
`На слайде`
- `200 OK`, `201 Created`
- `400 Bad Request`, `404 Not Found`
- `409 Conflict`, `500 Internal Server Error`

`Текст спикера`
Код ответа это сигнал клиенту. Если возвращать "всегда 200", клиент теряет возможность правильно обрабатывать ошибки.

---

### Слайд 8. JSON как API-контракт
`На слайде`
- Явные поля и типы
- Стабильность структуры
- Совместимость изменений

`Текст спикера`
Контракт должен быть предсказуемым. Клиентская команда не должна угадывать, какие поля вернутся сегодня.

---

### Слайд 9. Почему выбран стек Kotlin + Spring Boot
`На слайде`
- Быстрый запуск сервиса
- Богатая экосистема JVM
- Kotlin уменьшает шаблонный код
- Spring Boot дает производственный baseline

`Текст спикера`
Мы выбрали стек не по тренду, а по практичности: он позволяет дойти до качества production в рамках учебного курса.

---

### Слайд 10. Востребованность backend-разработки
`На слайде`
- Backend остается массовой ролью в индустрии
- JVM-стек стабильно востребован в enterprise
- Рост вакансий в software-направлениях сохраняется
- Ежегодно обновляйте цифры по открытым отчетам

`Текст спикера`
Рынок меняется, но backend и JVM уже много лет остаются надежной профессиональной траекторией.

---

### Слайд 11. Kotlin: минимум, который нужен backend-разработчику
`На слайде`
- `val` и `var`
- Функции
- Data classes
- Null safety

`Текст спикера`
На старте нам важнее надежность и читаемость кода, чем редкие языковые фичи.

`Пример кода`
```kotlin
data class User(val id: Long, val name: String)

fun greet(user: User): String = "Hello, ${user.name}"
```

---

### Слайд 12. Null safety на практике
`На слайде`
- Nullable и non-nullable типы
- Безопасный вызов `?.`
- Значение по умолчанию `?:`

`Текст спикера`
Большая часть ошибок на старте проекта связана с `null`. Kotlin помогает ловить это на этапе компиляции.

`Пример кода`
```kotlin
fun displayName(name: String?): String {
    return name?.trim()?.ifBlank { "Anonymous" } ?: "Anonymous"
}
```

---

### Слайд 13. Data class и неизменяемость
`На слайде`
- DTO и domain-модели удобнее делать неизменяемыми
- `copy()` для безопасного изменения
- Меньше случайных побочных эффектов

`Текст спикера`
Предпочитайте неизменяемые объекты там, где это возможно. Это упрощает отладку и тестирование.

`Пример кода`
```kotlin
data class Order(val id: Long, val status: String)

val created = Order(1, "CREATED")
val cooking = created.copy(status = "COOKING")
```

---

### Слайд 14. Extension functions для читаемости
`На слайде`
- Локально расширяем типы
- Не ломаем исходный класс
- Держим код выразительным

`Текст спикера`
Extension функции полезны для "тонких" утилит, но не должны заменять сервисный слой.

`Пример кода`
```kotlin
fun String.toSlug(): String = lowercase().replace(" ", "-")
```

---

### Слайд 15. Spring Boot: что получаем из коробки
`На слайде`
- Автоконфигурация
- Встроенный сервер
- Управление зависимостями
- Production-ready компоненты

`Текст спикера`
Spring Boot ускоряет старт, но архитектурные решения все равно остаются вашей ответственностью.

---

### Слайд 16. Первый контроллер
`На слайде`
- `@RestController`
- `@GetMapping`
- JSON-ответ

`Текст спикера`
Контроллер это HTTP-граница. Он принимает запрос, делегирует в сервис и формирует ответ.

`Пример кода`
```kotlin
@RestController
class HealthController {
    @GetMapping("/health")
    fun health(): Map<String, String> = mapOf("status" to "ok")
}
```

---

### Слайд 17. DI и IoC
`На слайде`
- Зависимости внедряет контейнер Spring
- Конструкторная инъекция по умолчанию
- Классы проще тестировать

`Текст спикера`
Не создавайте зависимости вручную через `new`. Контейнер решает жизненный цикл и связывание компонентов.

`Пример кода`
```kotlin
@Service
class UserService(private val userRepository: UserRepository)
```

---

### Слайд 18. Базовые слои приложения
`На слайде`
- Controller: протокол и валидация
- Service: бизнес-правила
- Repository: доступ к данным

`Текст спикера`
Каждый слой должен иметь четкую ответственность. Это основа поддерживаемости проекта.

---

### Слайд 19. Антипаттерн: fat controller
`На слайде`
- Бизнес-логика в контроллере
- Прямой доступ к БД из HTTP-слоя
- Плохая тестируемость

`Текст спикера`
Когда контроллер делает все сразу, проект быстро становится хрупким.

`Пример кода`
```kotlin
@PostMapping("/orders")
fun create(@RequestBody req: OrderRequest): OrderEntity {
    // Валидация, бизнес-логика и сохранение в одном месте (плохо)
    if (req.items.isEmpty()) throw IllegalArgumentException("Empty order")
    val entity = OrderEntity(status = "CREATED")
    return orderRepository.save(entity)
}
```

---

### Слайд 20. Исправление: разделение по слоям
`На слайде`
- Controller делегирует
- Service оркестрирует use-case
- Repository только про хранение

`Текст спикера`
Разделение ответственности уменьшает связность и облегчает развитие функционала.

`Пример кода`
```kotlin
@PostMapping("/orders")
fun create(@RequestBody req: CreateOrderRequest): OrderDto =
    orderService.create(req)
```

---

### Слайд 21. SOLID: зачем это backend-проекту
`На слайде`
- Управление сложностью
- Повышение тестируемости
- Снижение стоимости изменений
- Ясные границы ответственности

`Текст спикера`
SOLID это не академия. Это практические правила, которые защищают проект от хаоса по мере роста.

---

### Слайд 22. S: Single Responsibility Principle
`На слайде`
- Один класс -> одна причина для изменения
- Бизнес-правила отдельно от инфраструктуры

`Текст спикера`
Если класс одновременно валидирует, считает стоимость и отправляет email, он нарушает SRP.

`Пример кода`
```kotlin
class OrderCalculator {
    fun total(items: List<OrderItem>): BigDecimal = items.sumOf { it.price }
}

class NotificationService {
    fun sendOrderCreated(userEmail: String) { /* ... */ }
}
```

---

### Слайд 23. O: Open/Closed Principle
`На слайде`
- Расширяем поведение без изменения старого кода
- Используем полиморфизм и стратегии

`Текст спикера`
Добавление нового способа оплаты не должно ломать существующие классы.

`Пример кода`
```kotlin
interface PaymentStrategy {
    fun pay(amount: BigDecimal)
}

class CardPayment : PaymentStrategy {
    override fun pay(amount: BigDecimal) {}
}

class PaymentService(private val strategy: PaymentStrategy) {
    fun process(amount: BigDecimal) = strategy.pay(amount)
}
```

---

### Слайд 24. L: Liskov Substitution Principle
`На слайде`
- Наследник должен корректно подставляться вместо базового типа
- Контракт базового типа нельзя ломать

`Текст спикера`
Если одна реализация "интерфейса" выбрасывает `UnsupportedOperationException`, это сигнал о нарушении контракта.

`Пример кода`
```kotlin
interface PricePolicy {
    fun apply(base: BigDecimal): BigDecimal
}

class NoDiscountPolicy : PricePolicy {
    override fun apply(base: BigDecimal): BigDecimal = base
}
```

---

### Слайд 25. I: Interface Segregation Principle
`На слайде`
- Лучше несколько узких интерфейсов, чем один "толстый"
- Клиент зависит только от нужных методов

`Текст спикера`
Разделяйте интерфейсы по сценариям. Так проще писать реализации и тесты.

`Пример кода`
```kotlin
interface OrderReader {
    fun findById(id: Long): Order
}

interface OrderWriter {
    fun save(order: Order): Order
}
```

---

### Слайд 26. D: Dependency Inversion Principle
`На слайде`
- Высокоуровневая логика зависит от абстракций
- Инфраструктура подключается через интерфейсы
- Легче менять БД и внешние сервисы

`Текст спикера`
Use-case должен зависеть от `OrderRepository`, а не от конкретного JPA-класса.

`Пример кода`
```kotlin
interface OrderRepository {
    fun save(order: Order): Order
}

class CreateOrderUseCase(private val repository: OrderRepository) {
    fun execute(order: Order): Order = repository.save(order)
}
```

---

### Слайд 27. Переход от layered к Clean Architecture
`На слайде`
- Layered удобно на старте
- Clean Architecture нужна при росте проекта
- Домен и use-cases становятся центром

`Текст спикера`
Наша цель не усложнить проект, а защитить бизнес-логику от влияния фреймворков и инфраструктуры.

---

### Слайд 28. Чистая архитектура: слои
`На слайде`
- Entities (домен)
- Use Cases (сценарии)
- Interface Adapters (контроллеры, мапперы)
- Frameworks/Drivers (Spring, DB, messaging)

`Текст спикера`
Ключевое правило: зависимости направлены внутрь, к бизнес-правилам.

---

### Слайд 29. Dependency Rule
`На слайде`
- Внешние слои знают о внутренних
- Внутренние слои не знают о внешних
- Домен не зависит от Spring annotations

`Текст спикера`
Если в доменной сущности появились `@Entity` и `@Table`, значит границы нарушены.

---

### Слайд 30. Use-case как отдельный класс
`На слайде`
- Один use-case -> один класс
- Явный вход и выход
- Без HTTP и SQL деталей

`Текст спикера`
Use-case удобно тестировать изолированно, без поднятия Spring-контекста.

`Пример кода`
```kotlin
class CreateOrderUseCase(
    private val repository: OrderRepository
) {
    fun execute(cmd: CreateOrderCommand): Order {
        require(cmd.items.isNotEmpty()) { "Order is empty" }
        return repository.save(Order.new(cmd.userId, cmd.items))
    }
}
```

---

### Слайд 31. Ports and Adapters
`На слайде`
- Port: интерфейс, нужный use-case
- Adapter: конкретная реализация (JPA, HTTP, broker)
- Адаптеры можно заменять без переписывания домена

`Текст спикера`
Port это контракт для бизнес-логики, adapter это техническая деталь.

`Пример кода`
```kotlin
class JpaOrderRepositoryAdapter(
    private val springDataRepo: SpringDataOrderRepository
) : OrderRepository {
    override fun save(order: Order): Order = springDataRepo.save(order.toEntity()).toDomain()
}
```

---

### Слайд 32. Граница DTO и доменной модели
`На слайде`
- DTO для API
- Domain для бизнес-логики
- Явные mapper-ы между слоями

`Текст спикера`
Не отдавайте доменные объекты наружу напрямую. Контракт API должен жить отдельно.

`Пример кода`
```kotlin
data class CreateOrderRequest(val userId: Long, val items: List<Long>)
data class OrderResponse(val id: Long, val status: String)

fun CreateOrderRequest.toCommand() = CreateOrderCommand(userId, items)
```

---

### Слайд 33. Как тестировать архитектуру на раннем этапе
`На слайде`
- Unit: use-case и домен
- Integration: контроллер + БД
- Контрактные проверки API

`Текст спикера`
Чем чище границы, тем быстрее и дешевле тесты. Это критично для скорости разработки.

`Пример кода`
```kotlin
@Test
fun `should create order`() {
    val repo = InMemoryOrderRepository()
    val useCase = CreateOrderUseCase(repo)
    val result = useCase.execute(CreateOrderCommand(1, listOf(10, 20)))
    assertEquals("CREATED", result.status)
}
```

---

### Слайд 34. Итоги и связь с лабораторными
`На слайде`
- `ЛР-1`: повтор Kotlin
- `ЛР-2`: первое Spring Boot API
- Ключевая цель: слойность + SOLID + чистые границы

`Текст спикера`
На лабораторных вы закрепляете фундамент: Kotlin, HTTP, Spring-слои и архитектурную дисциплину. Это база для всех следующих тем курса.

## Блок трансляции кода (без отдельного слайда)
1. Создать минимальный проект на Kotlin + Spring Boot.
2. Показать разбиение на `controller/service/repository`.
3. Добавить простой endpoint `GET /health`.
4. Показать use-case класс и интерфейс репозитория.
5. Запустить проект и проверить запросом.

## Материалы к лекции
- Spring Initializr: `https://start.spring.io`
- Kotlin Documentation: `https://kotlinlang.org/docs/home.html`
- Spring Boot Reference: `https://docs.spring.io/spring-boot/reference/`
- Clean Architecture (Robert C. Martin): `https://blog.cleancoder.com/`

## Источники для слайда о рынке
- Stack Overflow Developer Survey: `https://survey.stackoverflow.co/`
- U.S. Bureau of Labor Statistics: `https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm`
