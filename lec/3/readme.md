# [Ссылка на презентацию](https://docs.google.com/presentation/d/1WJyUfSp0ur4K3Bn2qLw7TKqSAHBgREWdljfl8DQGTpg/edit?usp=sharing)

---

# Лекция 3. Надёжность API: ошибки, валидация, логирование и тестирование

## Параметры занятия
- Длительность: `90 минут`
- Формат: `70 минут теория + 10 минут трансляция кода + 10 минут Q&A`
- Связанные лабораторные: `ЛР-5`, `ЛР-6`
- Примечание: live-demo показывается трансляцией экрана, отдельного слайда под demo нет.

## Послайдовый план (47 слайдов)

### Слайд 1. Тема и цель лекции
`На слайде`
- Лекция 3: надёжность API
- Ошибки, валидация, логирование, тестирование
- Цель: сформировать привычку «делать правильно с первого раза»

`Текст спикера`
На прошлых лекциях мы построили каркас и подключили базу данных. Сегодня учимся делать API надёжным: обрабатывать ошибки, валидировать входные данные, вести журнал событий и покрывать код тестами. Всё, что отличает учебный проект от production-ready сервиса.

---

### Слайд 2. Результаты обучения после лекции
`На слайде`
- Объяснять, зачем нужен единый формат ошибок
- Строить иерархию кастомных исключений через sealed class
- Настраивать валидацию с @Valid и @Validated
- Конфигурировать логирование через logback-spring.xml
- Выбирать стратегию тестирования: unit, mock, integration
- Подключать Testcontainers для тестов с реальной БД

`Текст спикера`
Если после занятия вы можете объяснить, почему нельзя возвращать stack trace клиенту, чем @Valid отличается от @Validated и зачем нужны Testcontainers — цель достигнута.

---

### Слайд 3. План занятия
`На слайде`
- Блок 1: обработка ошибок и исключения
- Блок 2: валидация входных данных
- Блок 3: логирование
- Блок 4: тестирование API

`Текст спикера`
Четыре темы, которые образуют «слой надёжности» вашего сервиса. Каждая из них закроет конкретную проблему: ошибки — формат ответа, валидация — входные данные, логирование — диагностика, тестирование — уверенность в коде.

---

## Блок 1. Обработка ошибок и исключения

### Слайд 4. Стандартное поведение Spring при ошибке
`На слайде`
- Spring возвращает `DefaultErrorAttributes`
- Содержит: `timestamp`, `status`, `error`, `message`, `path`
- Проблема: в dev-режиме утекает `trace` (полный stack trace)
- Формат не контролируется разработчиком

`Пример кода`
```json
{
  "timestamp": "2026-03-11T10:15:30.123",
  "status": 500,
  "error": "Internal Server Error",
  "message": "",
  "path": "/api/v1/orders",
  "trace": "java.lang.NullPointerException\n\tat com.example..."
}
```

`Текст спикера`
Вот что получает клиент по умолчанию. Здесь сразу три проблемы: stack trace выдаёт внутреннюю структуру приложения, формат может меняться между версиями Spring, и вы не контролируете, какие поля присутствуют в ответе. Для production это неприемлемо.

---

### Слайд 5. Проблемы стандартной обработки
`На слайде`
- Утечка внутренних деталей (stack trace, имена классов)
- Разный формат для разных типов ошибок
- Нет способа добавить бизнес-контекст (какое поле невалидно)
- Клиент не может программно обработать ошибку
- Нарушение OWASP: информация помогает атакующему

`Текст спикера`
Если клиент — фронтенд, ему нужен стабильный контракт ошибок: код, сообщение, может быть список невалидных полей. Stack trace и имена внутренних классов — это подарок для атакующего и бесполезный шум для фронтенд-разработчика.

---

### Слайд 6. Решение: единый формат ошибок
`На слайде`
- Собственный DTO для ответа об ошибке
- Обязательное поле: `status`
- Опциональные поля: `message`, `timestamp`
- Для валидации: расширение с `errors: Map<String, String>`

`Пример кода`
```kotlin
open class ErrorResponse(
    val status: Int,
    val message: String? = null,
    val timestamp: LocalDateTime = LocalDateTime.now()
)

class ValidationErrorResponse(
    status: Int,
    message: String? = null,
    val errors: Map<String, String>,
    timestamp: LocalDateTime = LocalDateTime.now()
) : ErrorResponse(status, message, timestamp)
```

`Текст спикера`
Два класса покрывают все случаи. Базовый `ErrorResponse` — для 404, 409, 500. Наследник `ValidationErrorResponse` добавляет карту ошибок по полям. Обратите внимание: `message` nullable — не каждая ошибка требует текстового пояснения. Используем `open class`, а не `data class`, потому что `data class` не поддерживает наследование.

---

### Слайд 7. Пример ответа при ошибке валидации
`На слайде`
- HTTP 400 Bad Request
- Тело: `status`, `message`, `errors`, `timestamp`
- `errors` — карта: имя поля → описание ошибки

`Пример кода`
```json
{
  "status": 400,
  "message": "Ошибка валидации",
  "errors": {
    "name": "Название не может быть пустым",
    "price": "Цена должна быть больше 0"
  },
  "timestamp": "2026-03-11T10:15:30.123"
}
```

`Текст спикера`
Фронтенд получает структурированный ответ и может подсветить конкретные поля формы. Сравните с дефолтным Spring-ответом, где все ошибки валидации свалены в одну строку `message`.

---

### Слайд 8. Зачем нужны кастомные исключения?
`На слайде`
- Стандартные исключения Java/Kotlin не несут бизнес-смысл
- `NullPointerException` — ошибка программиста, не бизнеса
- Кастомные исключения:
  - Несут бизнес-контекст (что именно не найдено)
  - Позволяют маппить на конкретный HTTP-код
  - Упрощают обработку в одном месте

`Текст спикера`
Когда вы бросаете `RuntimeException("Restaurant not found")`, обработчик не может отличить её от любой другой RuntimeException. Но если это `NotFoundException`, обработчик точно знает: это 404, и может сформировать правильный ответ.

---

### Слайд 9. sealed class: иерархия кастомных исключений
`На слайде`
- `sealed class` ограничивает набор наследников
- Компилятор гарантирует полноту `when`
- Все бизнес-исключения наследуются от одного корня

`Пример кода`
```kotlin
sealed class AppException(message: String) : RuntimeException(message)

class NotFoundException(message: String) : AppException(message)
class AlreadyExistsException(message: String) : AppException(message)
class InvalidOrderStateException(message: String) : AppException(message)
```

`Текст спикера`
`sealed class` — идиоматичный Kotlin. Все возможные бизнес-ошибки перечислены в одном месте. Если вы добавите новый наследник, компилятор подскажет обновить `when`-выражения, в которых он используется.

---

### Слайд 10. Когда создавать свои исключения, а когда нет?
`На слайде`
- Создавать: бизнес-правило нарушено (не найдено, дубликат, невалидный переход)
- Не создавать: оборачивание системных ошибок (IOException, SQLException)
- Не создавать: ошибки, которые ловит фреймворк (MethodArgumentNotValidException)
- Правило: кастомное исключение = конкретный HTTP-код + понятное сообщение

`Текст спикера`
Не нужно создавать `DatabaseException` или `NetworkException` — это внутренние проблемы, которые ловятся fallback-обработчиком. Кастомные исключения нужны для случаев, когда вы хотите вернуть клиенту конкретный осмысленный ответ.

---

### Слайд 11. @RestControllerAdvice: централизованная обработка
`На слайде`
- `@RestControllerAdvice` — глобальный обработчик ошибок для всех контроллеров
- `@ExceptionHandler(Type::class)` — метод для конкретного типа исключения
- Spring выбирает наиболее конкретный обработчик
- Один класс — все ошибки в одном месте

`Текст спикера`
Без `@RestControllerAdvice` обработка ошибок размазана по контроллерам: try/catch в каждом методе. С ним — один класс, который перехватывает все исключения и формирует единый ответ. Это чисто, предсказуемо и тестируемо.

---

### Слайд 12. Реализация GlobalExceptionHandler
`На слайде`
- Один метод для `AppException` с `when`-маппингом на HTTP-код
- Отдельный метод для `MethodArgumentNotValidException`
- Fallback для `Exception` (500)

`Пример кода`
```kotlin
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(AppException::class)
    fun handleCommon(e: AppException): ResponseEntity<ErrorResponse> {
        val status = when (e) {
            is NotFoundException -> HttpStatus.NOT_FOUND
            is AlreadyExistsException -> HttpStatus.CONFLICT
            is InvalidOrderStateException -> HttpStatus.BAD_REQUEST
        }
        return ResponseEntity
            .status(status)
            .body(ErrorResponse(status.value(), e.message))
    }

    @ExceptionHandler(MethodArgumentNotValidException::class)
    fun handleValidation(ex: MethodArgumentNotValidException): ResponseEntity<ValidationErrorResponse> {
        val errors = ex.bindingResult.fieldErrors.associate {
            it.field to (it.defaultMessage ?: "Некорректное значение")
        }
        return ResponseEntity
            .status(HttpStatus.BAD_REQUEST)
            .body(ValidationErrorResponse(400, "Ошибка валидации", errors))
    }

    @ExceptionHandler(Exception::class)
    fun handleUnexpected(e: Exception): ResponseEntity<ErrorResponse> {
        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ErrorResponse(500, "Внутренняя ошибка сервера"))
    }
}
```

`Текст спикера`
Обратите внимание на три уровня обработки. `AppException` — все наши бизнес-ошибки, `when` маппит sealed-подкласс на HTTP-код. `MethodArgumentNotValidException` — ошибки валидации от Spring, здесь мы собираем карту ошибок по полям. `Exception` — fallback для всего остального. Важно: в fallback не возвращаем `e.message` клиенту — оно может содержать внутренности системы.

---

### Слайд 13. Порядок обработки исключений в Spring
`На слайде`
- Spring ищет наиболее конкретный обработчик
- `NotFoundException` → `AppException` → `Exception`
- Если есть обработчик для точного типа — он побеждает
- `Exception::class` — это fallback, срабатывает последним

`Картинка`
Дерево наследования: `Exception` → `RuntimeException` → `AppException` → `NotFoundException`. Стрелки от `NotFoundException` к `handleCommon()`, от `MethodArgumentNotValidException` к `handleValidation()`, от `Exception` к `handleUnexpected()`. Подпись: "Spring идёт от конкретного к общему".

`Промпт для генерации`
Schematic diagram on white background for a presentation slide. Vertical inheritance tree on the left: boxes labeled "Exception" → "RuntimeException" → "AppException" → "NotFoundException", connected by vertical arrows pointing down. A separate branch from "RuntimeException" leads to "MethodArgumentNotValidException". On the right side, three handler boxes: "handleCommon()", "handleValidation()", "handleUnexpected()". Colored dashed arrows connect: NotFoundException → handleCommon() (blue), MethodArgumentNotValidException → handleValidation() (orange), Exception → handleUnexpected() (gray). Caption at the bottom: "Spring идёт от конкретного к общему". Clean flat style, no shadows, no gradients, readable sans-serif font, minimal colors.

`Текст спикера`
Если выбросить `NotFoundException`, Spring сначала поищет `@ExceptionHandler(NotFoundException::class)`. Не найдёт — пойдёт к родителю, найдёт `AppException::class`. Это позволяет ловить все бизнес-ошибки одним обработчиком.

---

## Блок 2. Валидация входных данных

### Слайд 14. Зачем валидировать на бэкенде?
`На слайде`
- Фронтенд может быть обойдён (curl, Postman, другой клиент)
- Бизнес-правила живут на сервере
- Невалидные данные → коррупция БД, 500, непредсказуемое поведение
- Валидация — первая линия обороны

`Текст спикера`
Даже если на фронтенде есть валидация, бэкенд должен проверять всё заново. Любой может отправить запрос через curl с произвольным телом. Если не проверить — невалидные данные попадут в базу и вызовут каскад проблем.

---

### Слайд 15. Jakarta Validation: аннотации для полей
`На слайде`
- `@NotBlank` — не null, не пустая строка, не только пробелы
- `@NotNull` — не null (но может быть пустой строкой)
- `@Size(min, max)` — длина строки или коллекции
- `@Min`, `@Max` — числовые границы
- `@Positive`, `@PositiveOrZero` — знак числа
- `@Email` — формат email
- `@NotEmpty` — коллекция не пустая

`Текст спикера`
Jakarta Validation (бывший javax.validation) — стандарт валидации в Java-мире. Аннотации декларативно описывают ограничения. Spring интегрируется с ними из коробки.

---

### Слайд 16. Применение аннотаций в Kotlin: @field:
`На слайде`
- В Kotlin параметр конструктора может быть полем, getter-ом, параметром
- Аннотация по умолчанию уходит на параметр конструктора
- Jakarta Validation проверяет поля → нужен `@field:`

`Пример кода`
```kotlin
data class CreateRestaurantRequest(
    @field:NotBlank(message = "Название не может быть пустым")
    val name: String,

    @field:NotBlank(message = "Адрес не может быть пустым")
    val address: String
)

data class CreateDishRequest(
    @field:NotBlank(message = "Название не может быть пустым")
    val name: String,

    @field:Positive(message = "Цена должна быть больше 0")
    val price: BigDecimal
)
```

`Текст спикера`
Это специфика Kotlin. Без `@field:` аннотация попадёт на параметр конструктора, а валидатор проверяет поля класса. Забытый `@field:` — самая частая причина, почему «валидация не работает» в Kotlin-проектах.

---

### Слайд 17. Активация валидации: @Valid
`На слайде`
- `@Valid` перед параметром `@RequestBody` активирует проверку
- При провале Spring выбрасывает `MethodArgumentNotValidException`
- Не работает без `@Valid` — аннотации на полях игнорируются

`Пример кода`
```kotlin
@PostMapping("/api/v1/restaurants")
fun createRestaurant(
    @Valid @RequestBody request: CreateRestaurantRequest
): ResponseEntity<RestaurantResponse> {
    // сюда попадём только если валидация прошла
}
```

`Текст спикера`
`@Valid` — это триггер. Без неё аннотации `@NotBlank` и `@Positive` просто лежат мёртвым грузом. Один забытый `@Valid` — и невалидные данные пролетают до сервисного слоя.

---

### Слайд 18. @Valid vs @Validated: сравнение
`На слайде`

| Критерий | `@Valid` | `@Validated` |
|:---|:---|:---|
| Источник | Jakarta (стандарт) | Spring (расширение) |
| Где ставить | На параметр метода | На класс контроллера |
| Что проверяет | @RequestBody | @PathVariable, @RequestParam |
| Исключение при провале | `MethodArgumentNotValidException` | `ConstraintViolationException` |
| Группы валидации | Нет | Да |

`Текст спикера`
`@Valid` — стандартная валидация тела запроса. `@Validated` — расширение Spring для валидации path-переменных и query-параметров. Они дополняют друг друга, а не конкурируют. Для тела запроса — `@Valid`, для параметров URL — `@Validated` на классе контроллера.

---

### Слайд 19. @Validated: валидация параметров URL
`На слайде`
- `@Validated` ставится на класс контроллера
- Аннотации валидации — на `@PathVariable` и `@RequestParam`
- При провале: `ConstraintViolationException`
- Нужен отдельный обработчик в `@RestControllerAdvice`

`Пример кода`
```kotlin
@Validated
@RestController
class UserController(private val userService: UserService) {

    @GetMapping("/api/v1/users/{id}")
    fun getUser(@PathVariable @Min(1) id: Long): ResponseEntity<UserResponse> {
        // id гарантированно >= 1
    }
}
```

`Текст спикера`
Типичный кейс: id должен быть положительным числом. Без `@Validated` на классе проверка `@Min(1)` на `@PathVariable` не сработает. И не забудьте добавить обработчик `ConstraintViolationException` в ваш `GlobalExceptionHandler`.

---

### Слайд 20. Обработка ConstraintViolationException
`На слайде`
- Отдельный `@ExceptionHandler` в `GlobalExceptionHandler`
- Извлечение сообщений из `ConstraintViolation`
- Возвращаем тот же `ErrorResponse`

`Пример кода`
```kotlin
@ExceptionHandler(ConstraintViolationException::class)
fun handleConstraintViolation(
    e: ConstraintViolationException
): ResponseEntity<ErrorResponse> {
    return ResponseEntity
        .status(HttpStatus.BAD_REQUEST)
        .body(ErrorResponse(400, e.message))
}
```

`Текст спикера`
Обратите внимание: `MethodArgumentNotValidException` и `ConstraintViolationException` — два разных исключения из двух разных источников. Первое — от `@Valid` на `@RequestBody`, второе — от `@Validated` на path/query-параметрах. Оба нужно обрабатывать.

---

### Слайд 21. Собираем всё вместе: путь запроса
`На слайде`
1. Клиент отправляет POST с невалидным телом
2. `@Valid` активирует валидацию → `MethodArgumentNotValidException`
3. `GlobalExceptionHandler.handleValidation()` → `ValidationErrorResponse`
4. Клиент получает 400 + карту ошибок по полям

`Картинка`
Блок-схема: Request → Controller (@Valid) → [провал] → MethodArgumentNotValidException → GlobalExceptionHandler → ValidationErrorResponse → Client (400). Параллельная ветка: Request → Controller → Service → [NotFoundException] → GlobalExceptionHandler → ErrorResponse → Client (404).

`Промпт для генерации`
Schematic flowchart on white background for a presentation slide. Two parallel horizontal paths from left to right. Top path (orange): "Request" box → "Controller (@Valid)" box → diamond "[Validation Fail]" → "MethodArgumentNotValidException" box → "GlobalExceptionHandler" box → "ValidationErrorResponse" box → "Client (400)" box. Bottom path (blue): "Request" box → "Controller" box → "Service" box → diamond "[NotFoundException]" → "GlobalExceptionHandler" box → "ErrorResponse" box → "Client (404)" box. Both paths share the same "GlobalExceptionHandler" box in the center-right. Arrows connect boxes left to right. Clean flat style, no shadows, rounded rectangles, readable sans-serif font, minimal colors on white background.

`Текст спикера`
Вот полная картина. Валидация срабатывает до контроллера, бизнес-исключения — в сервисе. Оба потока сходятся в одном `GlobalExceptionHandler`, который формирует единый формат ответа. Клиент всегда получает предсказуемую структуру.

---

## Блок 3. Логирование

### Слайд 22. Зачем логировать?
`На слайде`
- Диагностика ошибок в production (нет дебаггера)
- Аудит действий пользователей
- Мониторинг производительности
- Расследование инцидентов
- Без логов — debugging вслепую

`Текст спикера`
В production нет точек останова. Логи — это единственное окно в то, что происходило в момент ошибки. Хорошие логи отвечают на вопрос «что случилось и почему» за секунды, плохие — заставляют угадывать часами.

---

### Слайд 23. Инструменты логирования в Java/Kotlin
`На слайде`
- **SLF4J** — фасад (интерфейс), не реализация
- **Logback** — реализация по умолчанию в Spring Boot
- **Log4j2** — альтернативная реализация
- **KotlinLogging** — идиоматичная обёртка над SLF4J для Kotlin
- Стек: KotlinLogging → SLF4J → Logback

`Картинка`
Слоёная диаграмма: сверху KotlinLogging, под ним SLF4J (фасад), под ним Logback (реализация). Стрелка к консоли и файлу. Сбоку — Log4j2 как альтернативная реализация.

`Промпт для генерации`
Schematic layered diagram on white background for a presentation slide. Three horizontal rectangular layers stacked vertically, centered. Top layer (light green): "KotlinLogging" with subtitle "Kotlin API wrapper". Middle layer (light blue): "SLF4J" with subtitle "Facade / Interface". Bottom layer (light purple): "Logback" with subtitle "Default Implementation". Vertical arrows pointing down between layers. From the bottom layer, two arrows go right to icons: a terminal/console icon labeled "Console" and a file icon labeled "File". To the right of the bottom layer, a separate dashed box "Log4j2" with subtitle "Alternative Implementation" connected to the SLF4J layer by a dashed horizontal arrow. Clean flat style, no shadows, readable sans-serif font, soft pastel colors on white background.

`Текст спикера`
SLF4J — это интерфейс, Logback — реализация. Spring Boot включает Logback по умолчанию. KotlinLogging добавляет сверху удобный Kotlin API: lazy-вычисление сообщений, extension-функции. Зависимость: `io.github.oshai:kotlin-logging-jvm`.

---

### Слайд 24. KotlinLogging: использование
`На слайде`
- Подключение: `io.github.oshai:kotlin-logging-jvm:7.0.13`
- Создание логгера: `private val logger = KotlinLogging.logger {}`
- Уровни: `trace`, `debug`, `info`, `warn`, `error`
- Lazy-вычисление: лямбда не вычисляется, если уровень отключён

`Пример кода`
```kotlin
import io.github.oshai.kotlinlogging.KotlinLogging

private val logger = KotlinLogging.logger {}

@Service
class OrderService(private val orderRepository: OrderJpaRepository) {

    fun createOrder(request: CreateOrderRequest): OrderResponse {
        logger.info { "Создание заказа для userId=${request.userId}" }
        // ...
        logger.debug { "Заказ #${order.id} содержит ${order.dishes.size} блюд" }
        return order.toResponse()
    }
}
```

`Текст спикера`
`KotlinLogging.logger {}` — одна строка для создания логгера. Фигурные скобки — это лямбда. Если уровень `debug` отключён, строка с конкатенацией внутри лямбды не вычисляется. Это и удобнее, и производительнее, чем SLF4J с placeholder-ами.

---

### Слайд 25. Уровни логирования
`На слайде`

| Уровень | Когда использовать | Пример |
|:---|:---|:---|
| `ERROR` | Сбой, требует внимания | Ошибка подключения к БД |
| `WARN` | Потенциальная проблема | Retry запроса, deprecated API |
| `INFO` | Значимое бизнес-событие | Создан заказ, пользователь вошёл |
| `DEBUG` | Детали для отладки | SQL-запросы, промежуточные значения |
| `TRACE` | Самый детальный уровень | Вход/выход из каждого метода |

`Текст спикера`
В production обычно стоит INFO. DEBUG включается для конкретного пакета при расследовании проблемы. TRACE — крайне редко, генерирует огромный объём. ERROR и WARN — то, что должно мониториться и вызывать алерты.

---

### Слайд 26. Настройка уровней в application.yaml
`На слайде`
- `logging.level.root` — глобальный уровень (по умолчанию INFO)
- `logging.level.<package>` — уровень для конкретного пакета
- Уровень пакета переопределяет глобальный

`Пример кода`
```yaml
logging:
  level:
    root: WARN
    com.example.delivery: INFO
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

`Текст спикера`
`root: WARN` — по умолчанию логируем только предупреждения и ошибки. Для нашего пакета — `INFO`. Для Hibernate SQL — `DEBUG`, чтобы видеть запросы. Это базовая настройка, но для production нужно больше контроля — файловый вывод, ротация, разделение по уровням.

---

### Слайд 27. logback-spring.xml: production-подход
`На слайде`
- Файл `src/main/resources/logback-spring.xml`
- Полный контроль: appender-ы, паттерны, ротация
- Переопределяет настройки из `application.yaml`
- Spring-профили внутри XML (`<springProfile>`)

`Текст спикера`
`application.yaml` — для простых случаев. Для production нужен `logback-spring.xml`, который даёт полный контроль: куда писать, в каком формате, когда ротировать файлы, какие пакеты на каком уровне. Этот файл — стандарт в промышленных Spring-приложениях.

---

### Слайд 28. Пример logback-spring.xml
`На слайде`
- ConsoleAppender — вывод в stdout
- RollingFileAppender — запись в файл с ротацией
- Паттерн: дата, уровень, логгер, сообщение
- Ротация: по дням, максимум 30 файлов, 100 MB

`Пример кода`
```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/app.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
            <totalSizeCap>100MB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <logger name="com.example.delivery" level="INFO"/>

    <root level="WARN">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

`Текст спикера`
Два appender-а: консоль и файл. Файловый appender ротирует логи по дням, хранит не больше 30 файлов или 100 МБ. Root-уровень — WARN, наш пакет — INFO. В production к этому добавляют отдельный файл для ERROR/WARN, чтобы быстро находить проблемы.

---

### Слайд 29. Виды appender-ов
`На слайде`
- `ConsoleAppender` — stdout, для разработки и Docker
- `FileAppender` — фиксированный файл, без ротации
- `RollingFileAppender` — файл с ротацией (по размеру, по дате)
- Можно комбинировать: консоль + файл + отдельный файл для ошибок

`Текст спикера`
В Docker-контейнерах часто используют только ConsoleAppender: stdout собирается системой оркестрации. В классическом деплое — RollingFileAppender, чтобы логи не заняли весь диск. Для мониторинга удобно выделять WARN и ERROR в отдельный файл.

---

## Блок 4. Тестирование API

### Слайд 30. Зачем тестировать?
`На слайде`
- Стоимость исправления бага растёт со временем
- Разработка → QA → staging → production: x1 → x5 → x20 → x100
- Тесты ловят баги на самом дешёвом этапе
- Тесты — документация к поведению

`Картинка`
График: ось X — этапы (разработка, QA, staging, production), ось Y — стоимость исправления. Экспоненциальный рост. Подпись: "Чем позже нашли — тем дороже починить".

`Промпт для генерации`
Schematic bar chart on white background for a presentation slide. X-axis has four labeled stages: "Разработка" (Development), "QA", "Staging", "Production". Y-axis labeled "Стоимость исправления" (Cost of Fix). Four bars growing exponentially: first bar very short (x1), second bar medium (x5), third bar tall (x20), fourth bar very tall (x100). Each bar has its multiplier label on top: "x1", "x5", "x20", "x100". Bars colored in gradient from green (first) through yellow and orange to red (last). Caption at the bottom: "Чем позже нашли — тем дороже починить". Clean flat style, no shadows, readable sans-serif font, minimal design on white background.

`Текст спикера`
Баг, пойманный тестом при написании кода, исправляется за минуты. Тот же баг в production — это инцидент, откат, расследование. Тесты — самая дешёвая страховка.

---

### Слайд 31. Пирамида тестирования
`На слайде`
- Основание: **Unit-тесты** (много, быстрые, изолированные)
- Середина: **Интеграционные тесты** (среднее количество, медленнее, проверяют связки)
- Вершина: **E2E-тесты** (мало, самые медленные, проверяют всё)

`Картинка`
Пирамида из трёх слоёв. Основание (самое широкое): Unit — "сотни, мс". Середина: Integration — "десятки, секунды". Вершина (самое узкое): E2E — "единицы, минуты".

`Промпт для генерации`
Schematic test pyramid on white background for a presentation slide. Triangle divided into three horizontal sections. Bottom section (widest, green): large label "Unit" with annotation "сотни тестов, миллисекунды". Middle section (medium width, yellow): label "Integration" with annotation "десятки тестов, секунды". Top section (narrowest, red): label "E2E" with annotation "единицы тестов, минуты". Arrow on the left side pointing up labeled "Стоимость и время" (Cost & Time). Arrow on the right side pointing down labeled "Количество тестов" (Number of Tests). Clean flat style, no shadows, no gradients within sections, readable sans-serif font, minimal design on white background.

`Текст спикера`
Пирамида — это не догма, а ориентир. Суть: чем ниже уровень, тем больше тестов и тем быстрее они работают. Unit-тесты проверяют логику в изоляции, интеграционные — взаимодействие компонентов, E2E — весь путь от запроса до ответа.

---

### Слайд 32. Аннотации JUnit 5
`На слайде`

| Аннотация | Назначение |
|:---|:---|
| `@Test` | Помечает тестовый метод |
| `@BeforeEach` / `@AfterEach` | Выполняется до/после каждого теста |
| `@BeforeAll` / `@AfterAll` | Выполняется до/после всех тестов в классе |
| `@DisplayName` | Человекочитаемое имя теста |
| `@Disabled` | Пропустить тест (с указанием причины) |
| `@ExtendWith` | Подключить расширение (например, MockitoExtension) |

- Assertions: `assertEquals`, `assertNotNull`, `assertThrows`, `assertTrue`
- В Kotlin имена тестов можно писать в обратных кавычках: `` `описание поведения` ``

`Текст спикера`
JUnit 5 — стандартный фреймворк тестирования в Java/Kotlin. Аннотации декларативно описывают жизненный цикл теста. `@BeforeEach` — подготовка перед каждым тестом (создание моков, инициализация данных). `@BeforeAll` — один раз на весь класс (подключение к БД, запуск контейнера). В Kotlin `@BeforeAll` и `@AfterAll` требуют `companion object` + `@JvmStatic`.

---

### Слайд 33. Unit-тесты: пример с JUnit 5
`На слайде`
- Unit-тест проверяет один класс/метод в изоляции
- Зависимости заменяются моками
- Быстрые: нет сети, БД, Spring-контекста
- Структура: подготовка (Arrange) → действие (Act) → проверка (Assert)

`Пример кода`
```kotlin
@ExtendWith(MockitoExtension::class)
class OrderServiceTest {

    @Mock
    lateinit var orderRepository: OrderJpaRepository

    @Mock
    lateinit var dishRepository: DishJpaRepository

    @InjectMocks
    lateinit var orderService: OrderService

    private lateinit var validRequest: CreateOrderRequest

    @BeforeEach
    fun setUp() {
        validRequest = CreateOrderRequest(userId = 1L, dishIds = listOf(1L, 2L))
    }

    @Test
    fun `создание заказа с пустым списком блюд бросает исключение`() {
        val emptyRequest = CreateOrderRequest(userId = 1L, dishIds = emptyList())

        assertThrows<InvalidOrderStateException> {
            orderService.createOrder(emptyRequest)
        }
    }

    @Test
    fun `создание заказа с несуществующим блюдом бросает исключение`() {
        `when`(dishRepository.findAllById(validRequest.dishIds))
            .thenReturn(emptyList())

        assertThrows<NotFoundException> {
            orderService.createOrder(validRequest)
        }
    }
}
```

`Текст спикера`
Полноценный unit-тест. `@BeforeEach` подготавливает общие данные. Каждый `@Test` проверяет одно конкретное поведение. Моки заменяют реальные репозитории — тесту не нужна база данных. Такой класс выполняется за миллисекунды.

---

### Слайд 34. Мок-тестирование: Mockito и MockK
`На слайде`
- Мок — подменяет реальный объект фиктивным
- `when(mock.method()).thenReturn(value)` — задать поведение
- `verify(mock).method()` — проверить, что метод был вызван
- Mockito — Java-стандарт, MockK — Kotlin-нативная альтернатива

`Пример кода`
```kotlin
@Test
fun `createOrder сохраняет заказ и возвращает ответ`() {
    // Arrange
    val dishes = listOf(DishEntity(id = 1L, name = "Pizza", price = BigDecimal("499")))
    `when`(dishRepository.findAllById(listOf(1L))).thenReturn(dishes)
    `when`(orderRepository.save(any())).thenReturn(
        OrderEntity(id = 10L, userId = 1L, status = OrderStatus.PENDING, dishes = dishes)
    )

    // Act
    val result = orderService.createOrder(CreateOrderRequest(userId = 1L, dishIds = listOf(1L)))

    // Assert
    assertEquals(10L, result.id)
    assertEquals(OrderStatus.PENDING, result.status)
    verify(orderRepository).save(any())
}
```

`Текст спикера`
Мок заменяет реальный репозиторий. Мы контролируем, что он возвращает, и проверяем, как сервис с ним взаимодействует. Паттерн Arrange-Act-Assert делает тест читаемым: подготовка данных, вызов тестируемого метода, проверка результата.

---

### Слайд 35. Проблема интеграционных тестов
`На слайде`
- Нужна реальная база данных
- H2 ≠ PostgreSQL (разный SQL-диалект, типы данных)
- Тесты на H2 проходят, в production — падают
- Как изолировать тестовую БД от dev/prod?

`Текст спикера`
Unit-тесты с моками не проверяют, что SQL-запрос корректен. H2 ведёт себя не так, как PostgreSQL: разные типы данных, разный SQL-синтаксис. Тест зелёный на H2, а на проде — ошибка. Нужна реальная PostgreSQL для тестов.

---

### Слайд 36. Testcontainers vs docker-compose
`На слайде`

| Критерий | docker-compose | Testcontainers |
|:---|:---|:---|
| Запуск | Ручной (`docker-compose up`) | Автоматический (JUnit управляет) |
| Порты | Фиксированные → конфликты | Случайные → изоляция |
| Состояние БД | Данные остаются между запусками | Чистая БД каждый раз |
| CI/CD | Нужен отдельный шаг в pipeline | Запускается как часть `mvn test` |
| Автоочистка | Нужно помнить `docker-compose down` | Контейнер уничтожается автоматически |

- docker-compose.yaml и Testcontainers **не связаны** — это разные инструменты
- docker-compose — для локальной разработки и ручных тестов
- Testcontainers — для автоматизированных тестов

`Текст спикера`
Частый вопрос: зачем Testcontainers, если у нас уже есть docker-compose? Ответ: docker-compose — для запуска инфраструктуры при разработке. Testcontainers — для тестов. С docker-compose вы должны помнить поднять БД до тестов, очистить данные после, следить за портами. Testcontainers делает всё это автоматически. В CI/CD это особенно критично: `mvn test` работает без дополнительных шагов.

---

### Слайд 37. Подключение Testcontainers
`На слайде`
- Зависимости: `spring-boot-testcontainers`, `testcontainers:postgresql`, `testcontainers:junit-jupiter`
- `@Testcontainers` + `@Container` — управление контейнером
- `@DynamicPropertySource` — передача URL контейнера в Spring

`Пример кода`
```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

`Текст спикера`
Три зависимости — и Testcontainers готов к работе. `spring-boot-testcontainers` упрощает интеграцию со Spring. `testcontainers:postgresql` — модуль для PostgreSQL. `junit-jupiter` — интеграция с JUnit 5 для автоматического управления жизненным циклом контейнеров.

---

### Слайд 38. Аннотации и настройка тестового класса
`На слайде`

| Аннотация | Что делает |
|:---|:---|
| `@SpringBootTest` | Поднимает полный Spring-контекст |
| `webEnvironment = RANDOM_PORT` | Случайный порт → нет конфликтов |
| `@AutoConfigureMockMvc` | Автонастройка MockMvc для HTTP-тестов |
| `@Testcontainers` | JUnit управляет Docker-контейнерами |
| `@Container` | Помечает контейнер для автоматического lifecycle |
| `@DynamicPropertySource` | Передаёт параметры контейнера в Spring |
| `@ActiveProfiles("test")` | Активирует тестовый профиль |
| `@Transactional` | Откатывает изменения после каждого теста |

`Текст спикера`
Каждая аннотация решает свою задачу. `@SpringBootTest` поднимает приложение. `@Testcontainers` + `@Container` управляют контейнером. `@DynamicPropertySource` передаёт случайный URL в Spring. `@AutoConfigureMockMvc` даёт `MockMvc` для тестирования HTTP-запросов. `@Transactional` откатывает изменения в БД после каждого теста — тесты не влияют друг на друга.

---

### Слайд 39. Полный пример интеграционного теста
`На слайде`
- Полный класс с Testcontainers + MockMvc
- Каждая аннотация подписана

`Пример кода`
```kotlin
@SpringBootTest                      // ← полный Spring-контекст
@AutoConfigureMockMvc                // ← автонастройка MockMvc
@Testcontainers                      // ← JUnit управляет контейнерами
@ActiveProfiles("test")              // ← тестовый профиль
class RestaurantIntegrationTest {

    companion object {
        @Container                   // ← контейнер с PostgreSQL
        val postgres = PostgreSQLContainer("postgres:16-alpine")

        @JvmStatic
        @DynamicPropertySource       // ← передаём URL в Spring
        fun configureProperties(registry: DynamicPropertyRegistry) {
            registry.add("spring.datasource.url", postgres::getJdbcUrl)
            registry.add("spring.datasource.username", postgres::getUsername)
            registry.add("spring.datasource.password", postgres::getPassword)
        }
    }

    @Autowired
    lateinit var mockMvc: MockMvc    // ← HTTP-клиент для тестов

    @Test
    fun `POST restaurant возвращает 201 и создаёт запись`() {
        mockMvc.perform(
            post("/api/v1/restaurants")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""{"name": "Test Restaurant", "address": "Test Address"}""")
        )
            .andExpect(status().isCreated)
            .andExpect(jsonPath("$.id").exists())
            .andExpect(jsonPath("$.name").value("Test Restaurant"))
            .andExpect(jsonPath("$.address").value("Test Address"))
    }

    @Test
    fun `POST restaurant с пустым именем возвращает 400 и errors`() {
        mockMvc.perform(
            post("/api/v1/restaurants")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""{"name": "", "address": "Test Address"}""")
        )
            .andExpect(status().isBadRequest)
            .andExpect(jsonPath("$.status").value(400))
            .andExpect(jsonPath("$.errors.name").exists())
    }
}
```

`Текст спикера`
Вот полный интеграционный тест. MockMvc отправляет HTTP-запрос к контроллеру, который идёт через все слои: валидация, сервис, репозиторий, реальная PostgreSQL в контейнере. Fluent API: `perform` → `andExpect` — удобно читается. `jsonPath` проверяет конкретные поля JSON-ответа. Два теста: позитивный (201) и негативный (400 с ошибками валидации).

---

### Слайд 40. Профили приложения: разделение контуров
`На слайде`
- `application.yaml` — общие настройки
- `application-dev.yaml` — для локальной разработки
- `application-test.yaml` — для тестов
- Активация: `spring.profiles.active=test`
- В тесте: `@ActiveProfiles("test")`

`Пример кода`
```yaml
# application-test.yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
logging:
  level:
    root: WARN
    com.example.delivery: DEBUG
```

`Текст спикера`
Профили позволяют использовать разные настройки для разных окружений. Тестовый профиль подключается к контейнерной БД через `@DynamicPropertySource`, использует Flyway для миграций и включает DEBUG-логирование для диагностики.

---

### Слайд 41. Flyway в тестах: автоматическая миграция
`На слайде`
- Testcontainers поднимает пустую PostgreSQL
- Flyway автоматически применяет миграции при старте
- Каждый запуск — чистая схема из ваших миграций
- Заодно проверяется корректность самих миграций

`Текст спикера`
Бонус Testcontainers: миграции проверяются при каждом запуске тестов. Если вы допустили ошибку в SQL-миграции, тест упадёт до начала проверки логики. Это автоматический тест ваших миграций бесплатно.

---

### Слайд 42. Обзорно: TDD — Test-Driven Development
`На слайде`
- Методология: сначала тест, потом код
- Три этапа: **Red** → **Green** → **Refactor**
- Цикл повторяется для каждого поведения
- Преимущества: код всегда покрыт тестами, дизайн вытекает из требований
- Не догма — применяется где уместно (сервисный слой, бизнес-логика)

`Картинка`
Циклическая диаграмма: Red (тест падает) → Green (тест проходит) → Refactor (улучшение) → Red. Стрелки по кругу. Подпись: "Каждый цикл добавляет одно поведение".

`Промпт для генерации`
Schematic circular diagram on white background for a presentation slide. Three large circles arranged in a triangular cycle. Top circle (red): "RED" with subtitle "Тест падает" (Test Fails). Right circle (green): "GREEN" with subtitle "Тест проходит" (Test Passes). Left circle (blue): "REFACTOR" with subtitle "Улучшение кода" (Improve Code). Curved arrows connecting them clockwise: Red → Green → Refactor → Red. Each arrow has a short label: "Написать минимальный код" (Red→Green), "Улучшить без поломок" (Green→Refactor), "Новый тест" (Refactor→Red). Caption at the bottom center: "Каждый цикл добавляет одно поведение". Clean flat style, no shadows, bold circle colors, readable sans-serif font, minimal design on white background.

`Текст спикера`
TDD переворачивает привычный порядок: сначала описываете ожидаемое поведение тестом, потом реализуете. Это кажется непривычным, но даёт важное преимущество: каждая строчка кода появляется для конкретной причины — пройти тест. В лабораторных TDD не требуется, но знать о нём полезно.

---

### Слайд 43. TDD — этап Red: пишем падающий тест
`На слайде`
- Написать тест для ещё не существующего поведения
- Тест не компилируется или падает — и это правильно
- Цель: зафиксировать требование до реализации
- Тест описывает **что** должен делать код, не **как**

`Пример кода`
```kotlin
@Test
fun `новый заказ имеет статус PENDING`() {
    // Arrange
    val dishes = listOf(DishEntity(id = 1, name = "Pizza", price = BigDecimal("499")))
    `when`(dishRepository.findAllById(listOf(1L))).thenReturn(dishes)
    `when`(orderRepository.save(any())).thenAnswer { it.arguments[0] }

    // Act
    val result = orderService.createOrder(
        CreateOrderRequest(userId = 1L, dishIds = listOf(1L))
    )

    // Assert
    assertEquals(OrderStatus.PENDING, result.status)
    assertEquals(1, result.dishes.size)
}
// ❌ Результат: FAIL — метод createOrder ещё не реализован
```

`Текст спикера`
Мы описали требование: новый заказ должен иметь статус PENDING и содержать указанные блюда. Метод `createOrder` пока не написан — тест падает. Это нормально и ожидаемо. Красная полоска в IDE — сигнал, что пора переходить к Green.

---

### Слайд 44. TDD — этап Green: минимальная реализация
`На слайде`
- Написать минимальный код, чтобы тест прошёл
- Не красивый, не оптимальный — просто работающий
- Не добавлять функциональность, которую тест не проверяет
- Цель: зелёная полоска как можно быстрее

`Пример кода`
```kotlin
fun createOrder(request: CreateOrderRequest): OrderResponse {
    val dishes = dishRepository.findAllById(request.dishIds)
    val entity = OrderEntity(
        userId = request.userId,
        status = OrderStatus.PENDING,
        dishes = dishes
    )
    val saved = orderRepository.save(entity)
    return saved.toResponse()
}
// ✅ Результат: тест ЗЕЛЁНЫЙ
```

`Текст спикера`
Минимальная реализация: достаём блюда из БД, создаём заказ со статусом PENDING, сохраняем. Тест проходит. Обратите внимание: здесь нет валидации, нет логирования, нет проверки на несуществующие блюда. Это нормально — мы добавим это в следующих циклах Red-Green-Refactor.

---

### Слайд 45. TDD — этап Refactor: улучшаем код
`На слайде`
- Улучшить код, не ломая тесты
- Убрать дубликацию, вынести логику, переименовать
- Добавить валидацию, логирование, обработку ошибок
- Тесты — страховочная сетка: после рефакторинга всё по-прежнему зелёное
- Если нужно новое поведение — начать новый цикл Red

`Пример кода`
```kotlin
fun createOrder(request: CreateOrderRequest): OrderResponse {
    val dishes = findAndValidateDishes(request.dishIds)
    val entity = OrderEntity(
        userId = request.userId,
        status = OrderStatus.PENDING,
        dishes = dishes
    )
    logger.info { "Создание заказа: userId=${request.userId}, блюд=${dishes.size}" }
    return orderRepository.save(entity).toResponse()
}

private fun findAndValidateDishes(ids: List<Long>): List<DishEntity> {
    if (ids.isEmpty()) throw InvalidOrderStateException("Список блюд не может быть пустым")
    val dishes = dishRepository.findAllById(ids)
    if (dishes.size != ids.size) throw NotFoundException("Некоторые блюда не найдены")
    return dishes
}
// ✅ Старые тесты по-прежнему ЗЕЛЁНЫЕ
// 🔴 Для нового поведения (валидация) — новый цикл Red
```

`Текст спикера`
Теперь рефакторинг: выносим валидацию в отдельный метод, добавляем логирование. Старый тест по-прежнему зелёный — мы не сломали существующее поведение. А для нового поведения (бросание исключения при пустом списке) начинаем новый цикл: пишем тест на пустой список, убеждаемся что он зелёный, идём дальше. Так код растёт итеративно и всегда покрыт тестами.

---

### Слайд 46. Чеклист: надёжный API
`На слайде`
- Единый формат ошибок через `ErrorResponse` / `ValidationErrorResponse`
- `@RestControllerAdvice` с обработчиками для всех типов исключений
- `@Valid` на `@RequestBody`, `@field:` на аннотациях в Kotlin
- Логирование через KotlinLogging + logback-spring.xml
- Unit-тесты для бизнес-логики, интеграционные с Testcontainers + MockMvc
- Stack trace никогда не утекает клиенту

`Текст спикера`
Этот чеклист — минимум для промышленного API. Если любой из пунктов не закрыт, в production вас ждут проблемы: клиенты не смогут обработать ошибки, невалидные данные попадут в базу, при сбое вы не поймёте что произошло, а без тестов — не будете уверены, что ничего не сломали.

---

### Слайд 47. Итоги и связь с лабораторными
`На слайде`
- `ЛР-5`: @RestControllerAdvice, sealed-исключения, @Valid, logback-spring.xml
- `ЛР-6`: unit-тесты сервисного слоя, интеграционные тесты с Testcontainers и MockMvc
- Ключевая цель: API, которому можно доверять

`Текст спикера`
В ЛР-5 вы добавите обработку ошибок, валидацию и логирование. В ЛР-6 — покроете код тестами: unit-тесты для сервисов и интеграционные с Testcontainers. Всё, что мы разобрали сегодня, вы закрепите на практике.

## Блок трансляции кода (без отдельного слайда)
1. Показать дефолтный ответ Spring при 404 (без @RestControllerAdvice).
2. Добавить `sealed class AppException`, `NotFoundException`, `AlreadyExistsException`.
3. Создать `GlobalExceptionHandler` с тремя обработчиками.
4. Добавить `@field:NotBlank` на DTO, поставить `@Valid` в контроллере — показать `ValidationErrorResponse`.
5. Показать настройку KotlinLogging: создание логгера, вызов `logger.info {}`, `logger.error {}`.
6. Запустить unit-тест с Mockito: замокать репозиторий, проверить вызов `save()`.
7. Запустить интеграционный тест с Testcontainers + MockMvc: POST с валидацией.

## Материалы к лекции
- Spring Boot Error Handling: `https://docs.spring.io/spring-boot/reference/web/servlet.html#web.servlet.spring-mvc.error-handling`
- Jakarta Bean Validation: `https://beanvalidation.org/3.0/`
- KotlinLogging: `https://github.com/oshai/kotlin-logging`
- Logback Manual: `https://logback.qos.ch/manual/`
- JUnit 5 User Guide: `https://junit.org/junit5/docs/current/user-guide/`
- Mockito Documentation: `https://site.mockito.org/`
- Testcontainers for Java: `https://java.testcontainers.org/`
- Spring MockMvc: `https://docs.spring.io/spring-framework/reference/testing/spring-mvc-test-framework.html`
- Baeldung — Spring Boot Testing: `https://www.baeldung.com/spring-boot-testing`
- Baeldung — @ControllerAdvice: `https://www.baeldung.com/exception-handling-for-rest-with-spring`
