# [Ссылка на презентацию](https://docs.google.com/presentation/d/1I_46qfittnBIVqES5lBqq6Ht_iXOsczstadl_I3g6IQ/edit?usp=sharing)

---

# Лекция 4. Безопасность API: аутентификация, авторизация, JWT

## Параметры занятия
- Длительность: `90 минут`
- Формат: `70 минут теория + 10 минут трансляция кода + 10 минут Q&A`
- Связанные лабораторные: `ЛР-7` (2 занятия)
- Примечание: live-demo показывается трансляцией экрана, отдельного слайда под demo нет.

## Послайдовый план (62 слайда)

### Слайд 1. Тема и цель лекции
`На слайде`
- Лекция 4: безопасность API
- Аутентификация, авторизация, JWT, Spring Security
- Цель: закрыть базовый security baseline для production-like сервиса

`Текст спикера`
На прошлых лекциях мы сделали API надёжным: обработка ошибок, валидация, тесты. Но любой, кто знает URL, может отправить запрос и получить ответ. Сегодня закрываем эту дыру: разбираемся, кто может обращаться к API и что ему разрешено делать.

---

### Слайд 2. Результаты обучения после лекции
`На слайде`
- Объяснять разницу между аутентификацией и авторизацией
- Описывать основные угрозы API: Injection, CSRF, CORS, IDOR
- Сравнивать stateful (сессии) и stateless (токены)
- Описывать структуру JWT и его жизненный цикл
- Конфигурировать Spring Security для REST API
- Реализовывать JWT-аутентификацию с фильтром
- Защищать эндпоинты по ролям через @PreAuthorize
- Знать основы OAuth2/OIDC (обзорно)

`Текст спикера`
Если после занятия вы можете объяснить, чем CSRF отличается от CORS, почему сессия не подходит для мобильного клиента, что внутри JWT и как Spring Security решает, пускать ли запрос — цель достигнута.

---

### Слайд 3. План занятия
`На слайде`
- Блок 1: угрозы API, пути защиты, аутентификация, авторизация, роли
- Блок 2: JWT — структура, жизненный цикл, безопасность
- Блок 3: Spring Security + JWT — реализация
- Блок 4 (обзорно): OAuth2, OIDC, внешние провайдеры

`Текст спикера`
Четыре блока. Первый — какие угрозы есть у API и какие подходы их закрывают. Второй — JWT как основной механизм для stateless-аутентификации. Третий — как всё это реализовать в Spring Boot. Четвёртый — обзорно про OAuth2 и когда он нужен вместо собственного JWT.

---

## Блок 1. Зачем защищать API

### Слайд 4. Проблема: открытый API
`На слайде`
- Любой может отправить запрос, если знает URL
- `curl http://localhost:8080/api/v1/orders` — все заказы всех пользователей
- `DELETE /api/v1/restaurants/1` — удалить чужой ресторан
- Нет разницы между пользователем, админом и злоумышленником

`Пример кода`
```bash
# Любой человек в интернете может это сделать
curl http://your-api.com/api/v1/users
curl -X DELETE http://your-api.com/api/v1/restaurants/1
curl http://your-api.com/api/v1/orders
```

`Текст спикера`
Вот ваш сервис доставки прямо сейчас. Любой, кто знает адрес, может прочитать все заказы, удалить ресторан, изменить чужие данные. Никакой разницы между легитимным пользователем и атакующим. Это не гипотетическая проблема — боты сканируют открытые API автоматически.

---

### Слайд 5. Какие угрозы есть у API
`На слайде`
- **Broken Authentication** — обход или отсутствие проверки личности
- **Broken Authorization (IDOR)** — доступ к чужим ресурсам
- **Injection** — SQL, NoSQL, команды ОС через входные данные
- **CSRF** — вредоносный сайт отправляет запрос от имени пользователя
- **CORS misconfiguration** — чужой сайт получает доступ к API
- **Mass Assignment** — клиент отправляет поля, которые не должен менять
- **Brute Force** — подбор паролей, токенов

`Текст спикера`
OWASP выделяет топ угроз для API. Некоторые очевидны — например, отсутствие аутентификации или brute force. Но есть менее очевидные: инъекции, CSRF, неправильная настройка CORS, mass assignment. Давайте разберём неочевидные подробнее — именно на них чаще всего горят начинающие разработчики.

---

### Слайд 6. Угроза: Injection
`На слайде`
- Злоумышленник внедряет код через входные данные
- **SQL Injection**: `GET /api/v1/restaurants?name=' OR 1=1 --`
- Результат: получить все записи из таблицы или выполнить произвольный SQL
- **Command Injection**: подстановка команд ОС
- Защита:
  - Parameterized queries (JPA/Hibernate делают автоматически)
  - Валидация входных данных (`@Valid`)
  - Никогда не конкатенировать пользовательский ввод в SQL

`Пример кода`
```kotlin
// ❌ ОПАСНО — конкатенация пользовательского ввода
@Query("SELECT r FROM Restaurant r WHERE r.name = '$name'")
fun findByName(name: String): Restaurant?

// ✅ БЕЗОПАСНО — parameterized query
@Query("SELECT r FROM Restaurant r WHERE r.name = :name")
fun findByName(@Param("name") name: String): Restaurant?

// ✅ БЕЗОПАСНО — Spring Data derived method (параметры автоматически)
fun findByName(name: String): Restaurant?
```

`Текст спикера`
SQL Injection — одна из самых старых и до сих пор распространённых уязвимостей. Если вы конкатенируете пользовательский ввод в SQL-запрос, злоумышленник может завершить ваш запрос и выполнить свой. Хорошая новость: Spring Data JPA и JPQL с параметрами защищают от этого автоматически. Плохая новость: если вы пишете raw SQL через конкатенацию — защиты нет. Derived methods в Spring Data — самый безопасный вариант.

---

### Слайд 7. Угроза: CSRF (Cross-Site Request Forgery)
`На слайде`
- Пользователь залогинен в вашем API (cookie с сессией)
- Пользователь открывает `evil.com` в другой вкладке
- `evil.com` содержит: `<form action="http://your-api.com/api/v1/orders" method="POST">`
- Браузер **автоматически** прикладывает cookie к запросу
- Сервер видит валидную сессию → выполняет запрос
- Пользователь создал заказ, не зная об этом

`Картинка`
Схема CSRF-атаки: пользователь залогинен на your-api.com (cookie), одновременно заходит на evil.com, evil.com отправляет форму на your-api.com, браузер прикладывает cookie, сервер выполняет запрос.

`Промпт для генерации`
Schematic diagram on white background for a presentation slide showing a CSRF attack. Left: a user icon with two browser tabs. Tab 1 (green): "your-api.com" with a cookie icon labeled "JSESSIONID". Tab 2 (red): "evil.com" with a hidden form. From Tab 2, a red arrow goes to "your-api.com Server" (right) labeled "POST /api/v1/orders + Cookie: JSESSIONID (auto-attached by browser)". The server has a green checkmark "Valid session → executes request". Below: red warning text "User didn't intend this request!". Clean flat style, no shadows, readable sans-serif font, minimal colors on white background.

`Текст спикера`
CSRF — атака, которая эксплуатирует автоматическую отправку cookie браузером. Вот сценарий: вы залогинены в API через сессию. Открываете другой сайт — и он содержит скрытую форму, которая отправляет запрос к вашему API. Браузер автоматически прикладывает cookie. Сервер видит валидную сессию и выполняет запрос. Ключевое: CSRF работает **только с cookie**. Если аутентификация через заголовок `Authorization` — атака невозможна, потому что браузер не добавляет этот заголовок автоматически. Запомните это — вернёмся при настройке Spring Security.

---

### Слайд 8. Угроза: CORS и Same-Origin Policy
`На слайде`
- **Same-Origin Policy (SOP)** — браузер блокирует запросы между разными origin
- **Origin** = scheme + host + port (`http://localhost:3000` ≠ `http://localhost:8080`)
- **CORS** — контролируемое ослабление SOP, сервер решает, кому разрешить
- Заголовок ответа: `Access-Control-Allow-Origin: http://localhost:3000`
- **Misconfiguration**: `Access-Control-Allow-Origin: *` + `Access-Control-Allow-Credentials: true`
- ⚠️ CORS — защита **браузера**, не сервера. Postman и curl не подчиняются SOP

`Текст спикера`
Same-Origin Policy — фундаментальный механизм безопасности браузера: JavaScript на одном сайте не может делать запросы к другому сайту. Но если у вас фронтенд на `localhost:3000` и API на `localhost:8080` — это разные origin, и запросы заблокируются. CORS позволяет серверу явно разрешить определённые origin. Частая ошибка: поставить `Access-Control-Allow-Origin: *` — это разрешает любому сайту обращаться к вашему API. Для публичного API это может быть допустимо, но для API с аутентификацией — нет. Важно: CORS — механизм браузера. curl и Postman его игнорируют. Это не замена аутентификации.

---

### Слайд 9. Угроза: Mass Assignment
`На слайде`
- Клиент отправляет поля, которые **не должен** менять
- Пример: при регистрации отправить `"role": "ADMIN"`
```json
POST /auth/register
{
  "email": "hacker@mail.com",
  "password": "123456",
  "role": "ADMIN"
}
```
- Если маппить JSON напрямую в Entity → `role` перезапишется
- Защита: **DTO** — принимайте только разрешённые поля
- `RegisterRequest(email, password)` — поля `role` нет, нечего маппить

`Текст спикера`
Mass Assignment — когда клиент отправляет поля, которые вы не ожидали. Если вы принимаете JSON и маппите его напрямую в JPA-entity, злоумышленник может добавить любое поле — например, `role: ADMIN`. Решение простое: используйте DTO. `RegisterRequest` содержит только `email` и `password`. Поля `role` в нём нет — отправить его невозможно. Вы уже используете DTO в лабораторных — это и есть защита от mass assignment.

---

### Слайд 10. Угроза: IDOR (Insecure Direct Object Reference)
`На слайде`
- Пользователь A видит свой заказ: `GET /api/v1/orders/42`
- Пользователь A подставляет чужой ID: `GET /api/v1/orders/43` → видит заказ пользователя B
- Сервер проверил аутентификацию ✅, но не проверил **принадлежность ресурса** ❌
- Защита: в сервисном слое проверять `order.userId == currentUserId`

`Пример кода`
```kotlin
// ❌ IDOR-уязвимость: любой аутентифицированный видит любой заказ
fun getOrder(id: Long): OrderResponse {
    val order = orderRepository.findById(id)
        .orElseThrow { NotFoundException("Заказ не найден") }
    return order.toResponse()
}

// ✅ Проверка принадлежности
fun getOrder(id: Long, currentUserEmail: String): OrderResponse {
    val order = orderRepository.findById(id)
        .orElseThrow { NotFoundException("Заказ не найден") }
    if (order.user.email != currentUserEmail) {
        throw ForbiddenException("Нет доступа к этому заказу")
    }
    return order.toResponse()
}
```

`Текст спикера`
IDOR — самая коварная уязвимость, потому что аутентификация работает, а авторизация — нет. Пользователь залогинен, токен валиден, роль правильная. Но он подставляет чужой ID в URL — и видит чужой заказ. Сервер должен проверять не только «кто вы», но и «ваш ли это ресурс». В контроллере получаем текущего пользователя через `@AuthenticationPrincipal`, в сервисе сравниваем с владельцем ресурса.

---

### Слайд 11. Защита от CSRF: CSRF Token (Synchronizer Token Pattern)
`На слайде`
- Сервер генерирует **уникальный токен** и сохраняет в сессии
- Токен вставляется в HTML-форму (скрытое поле)
- При мутирующем запросе (POST/PUT/DELETE) клиент отправляет токен обратно
- Сервер сравнивает токен из запроса с токеном из сессии
- `evil.com` **не может** узнать токен (Same-Origin Policy) → запрос отклоняется

`Пример кода`
```kotlin
// Spring Security: CSRF включён по умолчанию
// Для серверных форм (Thymeleaf) токен добавляется автоматически:
http {
    csrf { }  // по умолчанию — HttpSessionCsrfTokenRepository
}
```

```html
<!-- Thymeleaf: скрытое поле с CSRF-токеном (добавляется автоматически) -->
<form method="POST" action="/api/v1/orders">
    <input type="hidden" name="_csrf" value="a1b2c3d4-random-token"/>
    <button type="submit">Заказать</button>
</form>
```

`Текст спикера`
Synchronizer Token — классическое решение CSRF. Сервер генерирует случайный токен и привязывает его к сессии пользователя. Каждая HTML-форма содержит этот токен в скрытом поле. При отправке формы токен уходит вместе с данными. Сервер сравнивает его с тем, что в сессии. Почему `evil.com` не может подделать форму? Потому что Same-Origin Policy запрещает чужому сайту прочитать ответ вашего сервера — а значит, узнать значение токена. В Spring Security с Thymeleaf это работает из коробки.

---

### Слайд 12. Защита от CSRF: SameSite Cookie
`На слайде`
- Атрибут cookie **SameSite** — защита на уровне браузера
- `SameSite=Strict` — cookie **не отправляется** при любых кросс-доменных запросах
- `SameSite=Lax` — cookie отправляется только при навигации (GET), не при POST
- `SameSite=None` — отправляется всегда (требует `Secure`)
- Поддерживается всеми современными браузерами
- ⚠️ Не защищает от поддоменных атак (`sub.evil.com`)

`Пример кода`
```kotlin
// Установка cookie с SameSite
val cookie = ResponseCookie.from("JSESSIONID", sessionId)
    .httpOnly(true)
    .secure(true)
    .sameSite("Strict")   // ← защита от CSRF на уровне браузера
    .path("/")
    .build()
response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString())
```

`Текст спикера`
SameSite — самый простой способ защиты от CSRF. Один атрибут в cookie — и браузер не отправляет его при запросах с чужих сайтов. `Strict` — максимальная защита, но есть нюанс: если пользователь перейдёт на ваш сайт по ссылке из письма, cookie тоже не отправится, и он увидит страницу без авторизации. `Lax` — компромисс: блокирует POST с чужих сайтов, но разрешает навигацию по ссылкам. Это не замена CSRF-токену, а дополнительный уровень защиты — defense in depth.

---

### Слайд 13. Защита от CSRF: Double Submit Cookie
`На слайде`
- Сервер отправляет CSRF-токен **в cookie** (не в сессии)
- Клиент (JavaScript) читает cookie и добавляет токен **в заголовок** запроса
- Сервер сравнивает значение из cookie и из заголовка
- Если совпали — запрос легитимный
- `evil.com` может отправить cookie (автоматически), но **не может прочитать** его (SOP) → не может добавить заголовок
- ✅ Не требует серверного хранилища (stateless-friendly)

`Пример кода`
```kotlin
// Spring Security: CookieCsrfTokenRepository — реализация Double Submit Cookie
http {
    csrf {
        csrfTokenRepository = CookieCsrfTokenRepository.withHttpOnlyFalse()
        // withHttpOnlyFalse() — чтобы JavaScript мог прочитать cookie
    }
}
// Spring кладёт CSRF-токен в cookie XSRF-TOKEN
// Клиент читает его и отправляет в заголовке X-XSRF-TOKEN
```

```javascript
// SPA-клиент: читаем cookie и добавляем заголовок
fetch("/api/v1/orders", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "X-XSRF-TOKEN": getCookie("XSRF-TOKEN")  // ← значение из cookie
    },
    body: JSON.stringify(orderData)
});
```

`Текст спикера`
Double Submit Cookie — вариант, идеальный для SPA-приложений. Идея: токен хранится не в серверной сессии, а в cookie. Клиент читает cookie через JavaScript и отправляет это же значение в заголовке. Сервер сравнивает: если cookie и заголовок совпадают — запрос легитимный. Почему это безопасно? `evil.com` может заставить браузер отправить cookie, но из-за Same-Origin Policy не может его прочитать — а значит, не может скопировать значение в заголовок. Spring Security поддерживает это через `CookieCsrfTokenRepository`. Обратите внимание на `withHttpOnlyFalse()` — без этого JavaScript не сможет прочитать cookie.

---

### Слайд 14. Защита от CSRF: проверка Origin / Referer
`На слайде`
- Браузер автоматически добавляет заголовки `Origin` и `Referer` к запросам
- Сервер проверяет: совпадает ли `Origin` с ожидаемым доменом
- Если `Origin` — чужой домен → отклонить запрос
- ⚠️ Ненадёжно как **единственная** защита:
  - Заголовки могут быть удалены прокси/расширениями
  - `Referer` может отсутствовать (политика Referrer-Policy)
- Используется как **дополнительный** уровень, не основной

`Пример кода`
```kotlin
@Component
class OriginCheckFilter : OncePerRequestFilter() {

    private val allowedOrigins = setOf(
        "http://localhost:3000",
        "https://your-app.com"
    )

    override fun doFilterInternal(
        request: HttpServletRequest,
        response: HttpServletResponse,
        filterChain: FilterChain
    ) {
        if (request.method in listOf("POST", "PUT", "DELETE")) {
            val origin = request.getHeader("Origin")
            if (origin != null && origin !in allowedOrigins) {
                response.sendError(HttpServletResponse.SC_FORBIDDEN, "Invalid origin")
                return
            }
        }
        filterChain.doFilter(request, response)
    }
}
```

`Текст спикера`
Четвёртый подход — проверка заголовка `Origin`. Браузер автоматически добавляет его ко всем кросс-доменным запросам. Если `Origin` не совпадает с нашим доменом — запрос подозрительный. Но этот подход ненадёжен как единственная защита: некоторые запросы могут не содержать `Origin`, корпоративные прокси иногда удаляют этот заголовок. Используйте его как дополнительный уровень вместе с одним из предыдущих подходов. Кстати, в Spring Security CORS-фильтр уже выполняет подобную проверку origin.

---

### Слайд 15. Защита от Brute Force: rate limiting
`На слайде`
- **Brute Force** — перебор паролей, токенов, ID
- Способы защиты:
  - **Rate limiting** — ограничение числа запросов за период
  - **Account lockout** — блокировка после N неудачных попыток
  - **Exponential backoff** — задержка удваивается с каждой ошибкой
  - **CAPTCHA** — после подозрительной активности
- Инструменты: Bucket4j, Resilience4j, Nginx rate limiting

`Пример кода`
```kotlin
// Простой rate limiter на уровне сервиса (in-memory)
@Service
class AuthService(
    private val authenticationManager: AuthenticationManager,
    private val jwtService: JwtService
) {
    private val loginAttempts = ConcurrentHashMap<String, AtomicInteger>()

    fun login(request: LoginRequest): TokenResponse {
        val attempts = loginAttempts.getOrPut(request.email) { AtomicInteger(0) }

        if (attempts.get() >= 5) {
            throw TooManyRequestsException("Слишком много попыток. Попробуйте позже")
        }

        try {
            val auth = authenticationManager.authenticate(
                UsernamePasswordAuthenticationToken(request.email, request.password)
            )
            loginAttempts.remove(request.email)  // сброс при успехе
            return TokenResponse(jwtService.generateToken(auth))
        } catch (e: BadCredentialsException) {
            attempts.incrementAndGet()
            throw e
        }
    }
}
```

`Текст спикера`
Brute Force — атака перебором. Без ограничений злоумышленник может отправить тысячи запросов в секунду. Простейшая защита — счётчик неудачных попыток: после пяти ошибок — блокировка. В production используют Bucket4j или внешний rate limiting через Nginx или API Gateway. В нашем учебном проекте хватит простого `ConcurrentHashMap` для счёта попыток. Важно: сбрасывайте счётчик при успешном логине, иначе легитимный пользователь после одной опечатки останется с вечным счётчиком.

---

### Слайд 16. Защита от CORS misconfiguration: правильная настройка
`На слайде`
- **Правильно**: явно указать разрешённые origins
  - `allowedOrigins = listOf("http://localhost:3000")`
- **Опасно**: `Access-Control-Allow-Origin: *` + `Credentials: true`
- **Preflight**: для POST/PUT/DELETE с JSON браузер сначала отправляет OPTIONS
  - Сервер должен ответить CORS-заголовками на OPTIONS
  - Иначе: основной запрос **не будет** отправлен
- `maxAge` — кеширование preflight (без него OPTIONS перед каждым POST)

`Пример кода`
```kotlin
// Правильная CORS-конфигурация
http {
    cors {
        configurationSource = UrlBasedCorsConfigurationSource().apply {
            registerCorsConfiguration("/**", CorsConfiguration().apply {
                allowedOrigins = listOf("http://localhost:3000")  // ← конкретный origin
                allowedMethods = listOf("GET", "POST", "PUT", "DELETE")
                allowedHeaders = listOf("Authorization", "Content-Type")
                allowCredentials = true
                maxAge = 3600  // кеш preflight на 1 час
            })
        }
    }
}

// ❌ ОПАСНО:
// allowedOrigins = listOf("*")       // любой сайт получит доступ
// allowCredentials = true             // + с credentials → утечка данных
```

`Текст спикера`
CORS — не атака, а misconfiguration. Ошибка в настройке открывает ваш API любому сайту. Правило простое: всегда указывайте конкретные домены. Звёздочка допустима только для полностью публичных API без аутентификации. `maxAge` — время кеширования preflight-запроса: без него браузер будет отправлять OPTIONS перед каждым POST, удваивая задержку. Подробнее настроим CORS в блоке 3 в рамках SecurityFilterChain.

---

### Слайд 17. Защита от Injection и Mass Assignment: валидация и DTO
`На слайде`
- **Injection**: параметризованные запросы — JPA/Hibernate делают автоматически
- **Mass Assignment**: DTO — принимаем только разрешённые поля
- **Оба**: валидация входных данных (`@Valid`)
- Вы уже используете эти подходы с ЛР-5:
  - `@Query("... WHERE r.name = :name")` — параметризация (слайд 6)
  - `CreateRestaurantRequest(name, address)` — DTO (слайд 9)
  - `@field:NotBlank` — валидация

`Пример кода`
```kotlin
// Три уровня защиты от Injection и Mass Assignment — уже в вашем коде:

// 1. Параметризованные запросы (JPA автоматически)
fun findByName(name: String): Restaurant?     // derived method — безопасно

// 2. DTO — только нужные поля, "role" отправить невозможно
data class RegisterRequest(
    @field:NotBlank val email: String,
    @field:Size(min = 6) val password: String
    // поля role нет → Mass Assignment невозможен
)

// 3. Валидация — отсекает некорректные данные до бизнес-логики
@PostMapping("/register")
fun register(@Valid @RequestBody request: RegisterRequest) = // ...
```

`Текст спикера`
Хорошая новость: от инъекций и mass assignment вы уже защищены. Derived methods и JPQL с параметрами в Spring Data JPA автоматически экранируют ввод. DTO-паттерн, который вы используете с лабораторных, не даёт клиенту передать лишние поля. Валидация через `@Valid` дополняет защиту, отсекая некорректные данные до того, как они попадут в бизнес-логику. Мы подробно разбирали примеры в начале блока — эти подходы работают в связке.

---

### Слайд 18. Карта решений: подход → угроза
`На слайде`

| Угроза | Основная защита | Дополнительная защита |
|:---|:---|:---|
| **CSRF** | CSRF Token / stateless (Authorization header) | SameSite Cookie, Double Submit, Origin check |
| **Injection** | Параметризованные запросы (JPA) | @Valid, Content Security Policy |
| **CORS misconfiguration** | Явный список origins | maxAge для preflight |
| **Mass Assignment** | DTO (только нужные поля) | @Valid |
| **IDOR** | Проверка владения в сервисе | Авторизация по ролям |
| **Broken Auth** | Сильные пароли + BCrypt | MFA, rate limiting |
| **Brute Force** | Rate limiting | Account lockout, CAPTCHA |

- Безопасность — **комбинация** подходов, не один механизм

`Текст спикера`
Вот итоговая карта. Для каждой угрозы — основная и дополнительная защита. CSRF закрывается четырьмя способами, которые мы только что разобрали. Для нашего stateless API главная защита от CSRF — сам факт использования заголовка `Authorization` вместо cookie: браузер не добавляет этот заголовок автоматически. Запомните: нет серебряной пули. Каждый подход закрывает свою угрозу, реальная безопасность — это комбинация слоёв.

---

### Слайд 19. Аутентификация vs Авторизация
`На слайде`

| | Аутентификация | Авторизация |
|:---|:---|:---|
| Вопрос | **Кто** вы? | **Что** вам можно? |
| Когда | Первый шаг | После аутентификации |
| Пример | Логин + пароль → «Это Иван» | Иван — USER → может читать меню |
| Ошибка | `401 Unauthorized` | `403 Forbidden` |
| Аналогия | Паспортный контроль | Допуск в VIP-зону |

`Картинка`
Двухэтапная схема: слева — паспортный контроль (аутентификация), справа — проверка допуска к зонам (авторизация). Человек проходит сначала первый, потом второй этап.

`Промпт для генерации`
Schematic two-stage diagram on white background for a presentation slide. Left side: a person icon approaches a "Passport Control" checkpoint (labeled "Authentication — WHO are you?"), shows a card, gets a green checkmark. Right side: the same person approaches a gate with a guard (labeled "Authorization — WHAT can you do?"), the guard checks a list and either gives a green checkmark (allowed) or red cross (denied). Two horizontal zones on the right: "User Zone" (green, open) and "Admin Zone" (red, locked). Arrow flowing left to right through both stages. Clean flat style, no shadows, rounded shapes, readable sans-serif font, minimal colors on white background.

`Текст спикера`
Самая частая путаница: аутентификация и авторизация. Аутентификация — это паспортный контроль: вы предъявляете документ, система проверяет, кто вы. Авторизация — следующий шаг: документ проверен, но имеете ли вы право войти именно в эту зону? HTTP-коды тоже разные: 401 — «я не знаю, кто вы», 403 — «я знаю, кто вы, но вам сюда нельзя».

---

### Слайд 20. Способы аутентификации
`На слайде`
- **Что вы знаете** — пароль, PIN, секретный вопрос
- **Что у вас есть** — телефон (SMS/TOTP), физический ключ (YubiKey)
- **Кто вы** — отпечаток пальца, Face ID
- **Многофакторная аутентификация (MFA)** — комбинация двух и более факторов
- В нашем API: логин + пароль → токен

`Текст спикера`
Факторы аутентификации делятся на три группы. Пароль — самый распространённый, но слабый фактор. Второй фактор (SMS, TOTP) значительно повышает безопасность. В нашем учебном проекте мы используем логин + пароль, но в production добавление MFA — must have.

---

### Слайд 21. Stateful-аутентификация: сессии
`На слайде`
1. Клиент отправляет логин + пароль
2. Сервер создаёт сессию, сохраняет в памяти/Redis/БД
3. Сервер возвращает `Set-Cookie: JSESSIONID=abc123`
4. Клиент отправляет cookie с каждым запросом
5. Сервер ищет сессию по ID → знает, кто пользователь

`Картинка`
Sequence-диаграмма: Client → Server: POST /login (credentials). Server: создаёт session, сохраняет в Session Store. Server → Client: Set-Cookie: JSESSIONID. Client → Server: GET /orders (Cookie: JSESSIONID). Server: lookup session → OK.

`Промпт для генерации`
Schematic sequence diagram on white background for a presentation slide. Three vertical lifelines: "Client" (left), "Server" (center), "Session Store" (right, e.g., memory/Redis). Step 1: Client sends arrow to Server labeled "POST /login (email, password)". Step 2: Server sends arrow to Session Store labeled "save(sessionId, userData)". Step 3: Server sends arrow back to Client labeled "Set-Cookie: JSESSIONID=abc123". Step 4: Client sends arrow to Server labeled "GET /orders + Cookie: JSESSIONID=abc123". Step 5: Server sends arrow to Session Store labeled "find(abc123)". Step 6: Session Store returns arrow to Server labeled "userData". Step 7: Server sends arrow back to Client labeled "200 OK + orders". Clean flat style, no shadows, readable sans-serif font, numbered steps, minimal colors on white background.

`Текст спикера`
Классическая схема: сервер хранит состояние сессии. При логине создаётся запись с данными пользователя, клиенту возвращается ID сессии в cookie. Каждый следующий запрос приходит с этим cookie, сервер по ID находит сессию и знает, кто сделал запрос. Это работает, но есть проблемы — в том числе уязвимость к CSRF, о которой мы уже говорили.

---

### Слайд 22. Stateless-аутентификация: токены
`На слайде`
1. Клиент отправляет логин + пароль
2. Сервер проверяет, генерирует **подписанный токен**
3. Сервер возвращает токен в теле ответа
4. Клиент отправляет токен в заголовке: `Authorization: Bearer <token>`
5. Сервер **проверяет подпись** токена → знает, кто пользователь
6. Сервер **не хранит** состояние

`Картинка`
Sequence-диаграмма: Client → Server: POST /login. Server: генерирует и подписывает токен (нет обращения к хранилищу). Server → Client: { "token": "eyJ..." }. Client → Server: GET /orders + Authorization: Bearer eyJ... Server: проверяет подпись → OK.

`Промпт для генерации`
Schematic sequence diagram on white background for a presentation slide. Two vertical lifelines only: "Client" (left), "Server" (right). No session store — emphasized with a crossed-out storage icon on the right side. Step 1: Client sends arrow to Server labeled "POST /login (email, password)". Step 2: Server box with text "generate & sign JWT". Step 3: Server sends arrow back to Client labeled '{"token": "eyJhbG..."}'. Step 4: Client sends arrow to Server labeled "GET /orders + Authorization: Bearer eyJhbG...". Step 5: Server box with text "verify signature ✓". Step 6: Server sends arrow back to Client labeled "200 OK + orders". Clean flat style, no shadows, readable sans-serif font, numbered steps, minimal colors on white background.

`Текст спикера`
Stateless-подход: сервер не хранит сессий. Вместо cookie — токен в заголовке `Authorization`. Сервер подписывает токен секретным ключом. При каждом запросе проверяет подпись и извлекает данные пользователя прямо из токена. Нет обращения к хранилищу сессий — отсюда и название «stateless».

---

### Слайд 23. Stateful vs Stateless: сравнение
`На слайде`

| Критерий | Stateful (сессии) | Stateless (JWT) |
|:---|:---|:---|
| Хранение состояния | На сервере (память/Redis/БД) | В токене у клиента |
| Масштабирование | Нужен общий session store | Любой экземпляр проверяет подпись |
| Инвалидация | Удалить сессию из store | Сложно — токен валиден до истечения |
| Мобильные клиенты | Проблемы с cookie | `Authorization` заголовок — удобно |
| Размер | Cookie: ~32 байта (ID) | JWT: ~800+ байт (данные + подпись) |
| CSRF-атака | Уязвим (cookie отправляется автоматически) | Не уязвим (заголовок не отправляется автоматически) |

`Текст спикера`
Ключевое отличие: сессия — это ссылка на данные на сервере, JWT — это сами данные на клиенте. Для горизонтального масштабирования (несколько инстансов сервера) сессии требуют общего хранилища. JWT — нет, любой инстанс может проверить подпись. Но есть обратная сторона: отозвать JWT до истечения срока — сложная задача. Мобильные приложения предпочитают JWT, потому что cookie — механизм браузера. И важно: stateless-подход иммунен к CSRF — вспомните, почему.

---

### Слайд 24. Почему stateless для современных API
`На слайде`
- Микросервисы: каждый сервис проверяет токен самостоятельно
- Мобильные и SPA-клиенты: нет нативной поддержки cookie
- Горизонтальное масштабирование: без sticky sessions
- Разделение ответственности: сервер не хранит пользовательское состояние
- Стандарт де-факто: JWT используют GitHub, Google, Auth0

`Текст спикера`
Современные API обслуживают не только браузер, но и мобильные приложения, другие сервисы, CLI-инструменты. Для всех этих клиентов заголовок `Authorization` удобнее, чем cookie. Плюс — при масштабировании не нужно синхронизировать сессии между экземплярами. Это не значит, что сессии — плохо. Для server-rendered приложений (Thymeleaf, JSP) сессии — естественный выбор. Но для REST API стандарт — JWT.

---

### Слайд 25. Авторизация: роли и права доступа (RBAC)
`На слайде`
- **RBAC** — Role-Based Access Control
- Пользователю назначается роль: `USER`, `ADMIN`, `COURIER`
- Роль определяет набор разрешённых действий
- Проверка: «имеет ли пользователь с этой ролью доступ к этому ресурсу?»
- Альтернатива: ABAC (Attribute-Based) — более гибкий, но сложнее

`Текст спикера`
RBAC — самая распространённая модель авторизации. Вместо того чтобы назначать права каждому пользователю индивидуально, мы создаём роли и даём роли набор разрешений. Пользователь получает роль — и вместе с ней все разрешения этой роли. Для большинства приложений RBAC достаточно. ABAC — когда нужны правила вроде «доступ разрешён с 9 до 18 из офисной сети».

---

### Слайд 26. Ролевая модель сервиса доставки
`На слайде`

| Роль | Описание | Примеры действий |
|:---|:---|:---|
| `USER` | Обычный пользователь | Просмотр ресторанов/блюд, создание заказа, просмотр своих заказов |
| `ADMIN` | Администратор | Управление ресторанами и меню, просмотр всех заказов, управление пользователями |
| Аноним | Неаутентифицированный | Регистрация, логин, (опционально) просмотр ресторанов |

`Текст спикера`
Для нашего сервиса доставки достаточно двух ролей. USER — может просматривать меню и делать заказы. ADMIN — управляет ресторанами и блюдами, видит все заказы. Анонимный пользователь — может только зарегистрироваться или залогиниться. Опционально можно открыть просмотр ресторанов без аутентификации.

---

### Слайд 27. Матрица доступа: эндпоинт × роль
`На слайде`

| Эндпоинт | Аноним | USER | ADMIN |
|:---|:---|:---|:---|
| `POST /auth/register` | ✅ | — | — |
| `POST /auth/login` | ✅ | — | — |
| `GET /api/v1/restaurants` | ✅ | ✅ | ✅ |
| `POST /api/v1/restaurants` | ❌ | ❌ | ✅ |
| `GET /api/v1/dishes` | ✅ | ✅ | ✅ |
| `POST /api/v1/dishes` | ❌ | ❌ | ✅ |
| `POST /api/v1/orders` | ❌ | ✅ | ✅ |
| `GET /api/v1/orders` (свои) | ❌ | ✅ | ✅ (все) |

`Текст спикера`
Матрица доступа — первый шаг проектирования безопасности. Прежде чем писать код, определите: какие эндпоинты открыты, какие требуют аутентификации, какие — конкретную роль. В нашем сервисе: чтение меню открыто всем, создание ресторанов — только админам, заказы — только аутентифицированным пользователям. Эта таблица станет основой для конфигурации Spring Security.

---

## Блок 2. JWT

### Слайд 28. Токены доступа: виды
`На слайде`
- **Opaque token** — случайная строка (`a1b2c3d4`), смысл только на сервере
  - Сервер хранит маппинг: `token → user data`
  - Плюс: легко отозвать (удалить из БД)
  - Минус: каждый запрос → обращение к хранилищу
- **Self-contained token (JWT)** — данные внутри токена, подписаны
  - Сервер не хранит ничего
  - Плюс: нет обращения к хранилищу
  - Минус: нельзя отозвать до истечения

`Текст спикера`
Два принципиально разных подхода. Opaque-токен — просто случайная строка: чтобы узнать, чей он, сервер обращается к базе. JWT — самодостаточный: данные пользователя зашиты внутри и защищены подписью. Для REST API обычно выбирают JWT, потому что он не требует хранилища и работает в распределённой среде. Но помните: отозвать JWT до истечения — нетривиальная задача.

---

### Слайд 29. JWT: что это
`На слайде`
- **JSON Web Token** (RFC 7519)
- Компактный, URL-safe формат передачи claims (утверждений)
- Три части, разделённые точкой: `Header.Payload.Signature`
- Подписан → целостность гарантирована
- Не зашифрован → данные читаемы (Base64)
- ⚠️ JWT ≠ шифрование, JWT = подпись

`Текст спикера`
Важный момент: JWT — это подпись, не шифрование. Любой может декодировать payload из Base64 и прочитать содержимое. Подпись гарантирует, что данные не изменены. Не кладите в JWT пароли, номера карт или другие секреты. Только идентификатор пользователя, роль и служебные поля.

---

### Слайд 30. Структура JWT: три части
`На слайде`
```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyQG1haWwuY29tIiwicm9sZSI6IlVTRVIiLCJpYXQiOjE3MTE2OTkwMDAsImV4cCI6MTcxMTcwMjYwMH0.K7vGn3s8X2qP...
```
- **Header** — алгоритм подписи и тип токена
- **Payload** — данные (claims): кто, когда выдан, когда истекает
- **Signature** — HMAC(header + payload, secret)
- Каждая часть — Base64URL-кодирование

`Картинка`
JWT-токен разбит на три цветные части: красный Header, фиолетовый Payload, голубой Signature. Под каждой частью — декодированный JSON.

`Промпт для генерации`
Schematic diagram on white background for a presentation slide. A long horizontal bar divided into three colored sections separated by dots. Left section (coral/red): labeled "Header" with decoded JSON below: {"alg": "HS256", "typ": "JWT"}. Middle section (purple): labeled "Payload" with decoded JSON below: {"sub": "user@mail.com", "role": "USER", "iat": 1711699000, "exp": 1711702600}. Right section (blue): labeled "Signature" with formula below: HMAC-SHA256(base64(header) + "." + base64(payload), secret). Arrows from each section pointing down to their decoded content. Clean flat style, no shadows, readable sans-serif font, soft colors on white background.

`Текст спикера`
Вот реальный JWT. Три части, разделённые точками. Header — JSON с алгоритмом. Payload — JSON с данными пользователя и сроком жизни. Signature — результат HMAC от первых двух частей с секретным ключом. Можете зайти на jwt.io и вставить любой JWT — увидите содержимое.

---

### Слайд 31. JWT Header
`На слайде`
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
- `alg` — алгоритм подписи
  - `HS256` — HMAC + SHA-256 (симметричный ключ)
  - `RS256` — RSA + SHA-256 (асимметричные ключи)
- `typ` — тип токена (всегда `JWT`)
- HS256: один секрет на подпись и проверку
- RS256: приватный ключ подписывает, публичный проверяет

`Текст спикера`
Header описывает, как подписан токен. HS256 — симметричный алгоритм: один и тот же секрет используется и для подписи, и для проверки. Подходит для монолита, где один сервер и подписывает, и проверяет. RS256 — асимметричный: подписывает приватным ключом, проверяет публичным. Подходит для микросервисов: сервер авторизации подписывает, остальные сервисы проверяют публичным ключом. В лабораторной используем HS256.

---

### Слайд 32. JWT Payload: claims
`На слайде`
```json
{
  "sub": "user@mail.com",
  "role": "USER",
  "iat": 1711699000,
  "exp": 1711702600
}
```

| Claim | Расшифровка | Обязательный |
|:---|:---|:---|
| `sub` | Subject — идентификатор пользователя | Рекомендуемый |
| `iat` | Issued At — время выдачи (unix timestamp) | Рекомендуемый |
| `exp` | Expiration — время истечения | Рекомендуемый |
| `iss` | Issuer — кто выдал токен | Опциональный |
| `role` | Кастомный claim — роль пользователя | Кастомный |

`Текст спикера`
Payload содержит claims — утверждения о пользователе. Есть стандартные claims из RFC: `sub`, `exp`, `iat`. Есть кастомные — любые данные, которые вам нужны. Мы добавим `role`, чтобы сервер мог проверить авторизацию без обращения к БД. Ещё раз напомню: payload не зашифрован. Не кладите сюда чувствительные данные.

---

### Слайд 33. JWT Signature
`На слайде`
```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```
- Гарантирует **целостность**: данные не изменены
- Гарантирует **подлинность**: токен выдан нашим сервером
- Если изменить хотя бы один символ в payload → подпись не совпадёт
- Секретный ключ: ≥ 256 бит, хранить в переменных окружения

`Текст спикера`
Подпись — это HMAC от header и payload с секретным ключом. Если злоумышленник изменит payload (например, поменяет role с USER на ADMIN), подпись перестанет совпадать — сервер отклонит токен. Без секретного ключа создать валидную подпись невозможно. Поэтому ключ должен быть длинным, случайным и храниться в переменных окружения, а не в коде.

---

### Слайд 34. Жизненный цикл JWT
`На слайде`
1. **Логин**: клиент отправляет credentials → сервер выдаёт access token
2. **Использование**: клиент добавляет токен в каждый запрос
3. **Проверка**: сервер валидирует подпись и срок действия
4. **Истечение**: токен перестаёт быть валидным (exp)
5. **Обновление**: клиент использует refresh token для получения нового access token

`Картинка`
Циклическая диаграмма жизненного цикла JWT: Login → Access Token → Use in Requests → Token Expires → Refresh → New Access Token → Use in Requests.

`Промпт для генерации`
Schematic lifecycle diagram on white background for a presentation slide. Horizontal timeline flowing left to right with numbered steps. Step 1 (green): "Login" box with arrow down labeled "POST /auth/login". Step 2 (blue): "Access Token issued" box with "TTL: 1 hour" label. Step 3 (blue): "Use in requests" box with repeating arrow loop labeled "Authorization: Bearer ...". Step 4 (orange): "Token expires" box with clock icon. Step 5 (green): "Refresh" box with arrow labeled "POST /auth/refresh" going back to Step 2 "New Access Token". Dashed line from Step 5 back to Step 2. Below the timeline: "Refresh Token TTL: 7 days". Clean flat style, no shadows, readable sans-serif font, soft colors on white background.

`Текст спикера`
Типичный TTL access-токена — от 15 минут до 1 часа. Короткий срок жизни снижает риск: если токен украден, он быстро протухнет. Refresh-токен живёт дольше — дни или недели — и используется только для получения нового access-токена. Такая схема — баланс между безопасностью и удобством.

---

### Слайд 35. Refresh-токен
`На слайде`
- Access token: короткоживущий (15 мин – 1 час), используется в каждом запросе
- Refresh token: долгоживущий (7–30 дней), используется **только** для обновления
- Refresh token хранится в БД → можно отозвать
- Схема: access token истёк → отправить refresh → получить новый access

`Пример кода`
```kotlin
// POST /auth/refresh
@PostMapping("/refresh")
fun refresh(@RequestBody request: RefreshRequest): TokenResponse {
    val refreshToken = refreshTokenRepository.findByToken(request.refreshToken)
        ?: throw InvalidTokenException("Невалидный refresh token")

    if (refreshToken.expiresAt.isBefore(Instant.now())) {
        refreshTokenRepository.delete(refreshToken)
        throw InvalidTokenException("Refresh token истёк")
    }

    val newAccessToken = jwtService.generateToken(refreshToken.user)
    return TokenResponse(accessToken = newAccessToken)
}
```

`Текст спикера`
Refresh-токен решает проблему «отозвать JWT нельзя». Access-токен живёт 15 минут — даже если его украдут, окно атаки минимально. Refresh-токен хранится в БД — и его можно удалить в любой момент, например, при смене пароля или подозрительной активности. В лабораторной refresh-токен опционален, но в production это стандартная практика.

---

### Слайд 36. Безопасность JWT: частые ошибки
`На слайде`
- ❌ Хранить JWT в `localStorage` — уязвим к XSS
- ❌ Секрет `"secret"` или `"12345"` — подбирается за секунды
- ❌ Не проверять `exp` — токен вечный
- ❌ Класть пароли/PII в payload — Base64 ≠ шифрование
- ❌ Алгоритм `none` — токен без подписи (классическая атака)
- ✅ **HttpOnly cookie** для браузера (альтернатива `Authorization` header)
- ✅ Секрет ≥ 256 бит из переменных окружения
- ✅ Всегда проверять `exp` и `iss`

`Текст спикера`
Типичные ошибки при работе с JWT. Хранение в localStorage — любой XSS-скрипт украдёт токен. Короткий секрет — подбирается брутфорсом. Алгоритм `none` — это реальная атака: злоумышленник ставит `"alg": "none"` и убирает подпись. Библиотеки защищают от этого, но нужно это знать. Для браузерных клиентов более безопасный вариант — HttpOnly cookie. Давайте разберём, что это.

---

### Слайд 37. HttpOnly cookie: безопасная передача токена в браузере
`На слайде`
- `HttpOnly` — JavaScript **не может** прочитать cookie (`document.cookie` не видит)
- `Secure` — cookie отправляется **только** через HTTPS
- `SameSite` — ограничивает отправку cookie при кросс-доменных запросах
  - `Strict` — cookie не отправляется при переходе с другого сайта
  - `Lax` — отправляется только при навигации (GET), не при POST
  - `None` — отправляется всегда (требует `Secure`)

`Пример кода`
```kotlin
// Логин: вместо тела ответа — Set-Cookie
@PostMapping("/login")
fun login(@Valid @RequestBody request: LoginRequest, response: HttpServletResponse): ResponseEntity<Unit> {
    val authentication = authenticationManager.authenticate(
        UsernamePasswordAuthenticationToken(request.email, request.password)
    )
    val token = jwtService.generateToken(authentication)

    val cookie = ResponseCookie.from("access_token", token)
        .httpOnly(true)      // JavaScript не может прочитать
        .secure(true)        // только HTTPS
        .sameSite("Strict")  // не отправляется с чужих сайтов
        .path("/")
        .maxAge(Duration.ofHours(1))
        .build()
    response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString())

    return ResponseEntity.ok().build()
}
```

`Текст спикера`
HttpOnly cookie — компромисс между удобством cookie и безопасностью. XSS-скрипт не может прочитать `document.cookie` — флаг `HttpOnly` это запрещает. `Secure` гарантирует передачу только через HTTPS. `SameSite=Strict` защищает от CSRF — cookie не отправляется, если запрос пришёл с другого сайта. В лабораторной мы используем `Authorization` заголовок — это проще для тестирования через curl и Postman. Но в production для браузерных клиентов HttpOnly cookie — более безопасный вариант.

---

## Блок 3. Spring Security + JWT

### Слайд 38. Spring Security: что это
`На слайде`
- Фреймворк для аутентификации и авторизации в Spring-приложениях
- Работает через **цепочку фильтров** (Filter Chain)
- Каждый HTTP-запрос проходит через фильтры до контроллера
- Конфигурация через `SecurityFilterChain` (bean)
- Зависимость: `spring-boot-starter-security`

`Пример кода`
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

`Текст спикера`
Spring Security — стандарт де-факто для безопасности в Spring-экосистеме. Основная идея: каждый HTTP-запрос проходит через цепочку фильтров ещё до того, как попадёт в контроллер. Фильтры проверяют аутентификацию, авторизацию, CSRF, CORS. Важно: после добавления зависимости Spring Security **по умолчанию закрывает все эндпоинты**. Первое, что вы увидите — 401 на все запросы.

---

### Слайд 39. Архитектура: Security Filter Chain
`На слайде`
```
HTTP Request
    ↓
[CorsFilter]
    ↓
[CsrfFilter]
    ↓
[JwtAuthenticationFilter]  ← наш кастомный фильтр
    ↓
[AuthorizationFilter]
    ↓
Controller
```
- Фильтры выполняются **последовательно**
- Каждый фильтр может прервать цепочку (вернуть 401/403)
- Мы добавим свой `JwtAuthenticationFilter` в цепочку

`Картинка`
Вертикальная цепочка фильтров: HTTP Request → CorsFilter → CsrfFilter → JwtAuthenticationFilter (выделен) → AuthorizationFilter → Controller. Стрелка «401/403» отходит от JwtAuthenticationFilter в сторону.

`Промпт для генерации`
Schematic vertical flow diagram on white background for a presentation slide. A vertical chain of rounded rectangular boxes connected by downward arrows. Top: "HTTP Request" (gray). Then a vertical dashed border labeled "Security Filter Chain" containing four boxes stacked vertically: "CorsFilter" (light blue), "CsrfFilter" (light blue), "JwtAuthenticationFilter" (orange, highlighted with thicker border and a star icon, labeled "Custom"), "AuthorizationFilter" (light blue). Bottom: "Controller" (green). From the "JwtAuthenticationFilter" box, a horizontal red arrow pointing right to a "401 Unauthorized" red box. From the "AuthorizationFilter" box, a horizontal red arrow pointing right to a "403 Forbidden" red box. Clean flat style, no shadows, readable sans-serif font, minimal colors on white background.

`Текст спикера`
Вот как выглядит цепочка фильтров. Запрос проходит сверху вниз. CorsFilter проверяет кросс-доменные запросы. CsrfFilter — защита от CSRF (мы его отключим для stateless API). JwtAuthenticationFilter — наш кастомный фильтр, который извлекает токен из заголовка и проверяет его. AuthorizationFilter — проверяет, есть ли у пользователя нужная роль. Если любой фильтр отклоняет запрос, контроллер не вызывается.

---

### Слайд 40. SecurityFilterChain: базовая конфигурация
`На слайде`
- `@Configuration` + `@EnableWebSecurity` — включение Spring Security
- `SecurityFilterChain` — bean, определяющий правила
- DSL на Kotlin: `http.csrf { }`, `http.authorizeHttpRequests { }`, `http.sessionManagement { }`

`Пример кода`
```kotlin
@Configuration
@EnableWebSecurity
class SecurityConfig {

    @Bean
    fun securityFilterChain(http: HttpSecurity): SecurityFilterChain {
        http {
            csrf { disable() }                       // stateless → CSRF не нужен
            sessionManagement {
                sessionCreationPolicy = SessionCreationPolicy.STATELESS
            }
            authorizeHttpRequests {
                authorize("/auth/**", permitAll)      // регистрация и логин
                authorize("/api/v1/restaurants", permitAll) // чтение открыто
                authorize(HttpMethod.POST, "/api/v1/restaurants", hasRole("ADMIN"))
                authorize(anyRequest, authenticated)  // остальное — только с токеном
            }
        }
        return http.build()
    }
}
```

`Текст спикера`
Конфигурация через Kotlin DSL — читается как спецификация. Отключаем CSRF, потому что мы stateless и не используем cookie для аутентификации. Устанавливаем `STATELESS` — Spring не будет создавать сессии. Дальше — правила: `/auth/**` открыт всем, создание ресторанов — только ADMIN, всё остальное — аутентифицированным пользователям. Порядок правил важен: Spring проверяет сверху вниз и применяет первое совпадение.

---

### Слайд 41. Хеширование паролей: BCrypt
`На слайде`
- **Никогда** не храните пароли в открытом виде
- BCrypt: адаптивная хеш-функция с солью
- Соль: случайная строка, добавляемая к паролю перед хешированием
- Результат: `$2a$10$N9qo8uLOickgx2ZMRZoMyeIj...` (60 символов)
- `BCryptPasswordEncoder` — стандарт в Spring Security

`Пример кода`
```kotlin
@Bean
fun passwordEncoder(): PasswordEncoder = BCryptPasswordEncoder()

// Регистрация: хешируем пароль перед сохранением
val hashedPassword = passwordEncoder.encode(request.password)
// "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy"

// Логин: сравниваем хеш
passwordEncoder.matches(rawPassword, hashedPassword) // true/false
```

`Текст спикера`
Первое правило работы с паролями: хешировать, а не шифровать. Шифрование — обратимо, хеширование — нет. BCrypt специально спроектирован для паролей: он медленный (защита от brute force) и автоматически генерирует соль (защита от rainbow tables). Spring Security предоставляет `BCryptPasswordEncoder` — используйте его, не изобретайте свой.

---

### Слайд 42. Сущность User
`На слайде`
- `UserEntity` — JPA-сущность с email, паролем и ролью
- Пароль хранится **только** в хешированном виде
- `Role` — enum: `USER`, `ADMIN`
- Миграция Flyway для таблицы `users`

`Пример кода`
```kotlin
@Entity
@Table(name = "users")
class UserEntity(
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long = 0,

    @Column(nullable = false, unique = true)
    val email: String,

    @Column(nullable = false)
    val password: String,          // BCrypt hash

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    val role: Role = Role.USER
)

enum class Role {
    USER, ADMIN
}
```

`Текст спикера`
Сущность пользователя — email как уникальный идентификатор, хешированный пароль и роль. Обратите внимание: поле `password` всегда содержит BCrypt-хеш, никогда — открытый пароль. Роль по умолчанию — USER. Миграция Flyway создаст таблицу с unique constraint на email.

---

### Слайд 43. UserDetailsService: мост между Spring Security и БД
`На слайде`
- Spring Security не знает о вашей БД и сущностях
- `UserDetailsService` — интерфейс: по username вернуть данные пользователя
- `UserDetails` — интерфейс Spring Security: username, password, authorities
- Мы реализуем `UserDetailsService` и возвращаем данные из нашей `UserEntity`

`Пример кода`
```kotlin
@Service
class CustomUserDetailsService(
    private val userRepository: UserRepository
) : UserDetailsService {

    override fun loadUserByUsername(username: String): UserDetails {
        val user = userRepository.findByEmail(username)
            ?: throw UsernameNotFoundException("Пользователь не найден: $username")

        return User.builder()
            .username(user.email)
            .password(user.password)
            .roles(user.role.name)       // "USER" или "ADMIN"
            .build()
    }
}
```

`Текст спикера`
`UserDetailsService` — точка интеграции между Spring Security и вашей базой данных. Он знает одно: по username (у нас — email) достать данные пользователя. Метод `loadUserByUsername` возвращает `UserDetails` — объект, который Spring Security использует для проверки пароля и авторизации. `User.builder()` — встроенный builder из Spring Security.

---

### Слайд 44. Регистрация: эндпоинт
`На слайде`
- `POST /auth/register` — открытый эндпоинт
- Принимает email + пароль
- Хеширует пароль через BCrypt
- Сохраняет пользователя в БД
- Возвращает 201 (без токена — нужно залогиниться)

`Пример кода`
```kotlin
@RestController
@RequestMapping("/auth")
class AuthController(
    private val userService: UserService
) {

    @PostMapping("/register")
    fun register(@Valid @RequestBody request: RegisterRequest): ResponseEntity<UserResponse> {
        val user = userService.register(request)
        return ResponseEntity.status(HttpStatus.CREATED).body(user)
    }
}

// UserService
fun register(request: RegisterRequest): UserResponse {
    if (userRepository.existsByEmail(request.email)) {
        throw AlreadyExistsException("Пользователь с email ${request.email} уже существует")
    }
    val entity = UserEntity(
        email = request.email,
        password = passwordEncoder.encode(request.password),
        role = Role.USER
    )
    return userRepository.save(entity).toResponse()
}
```

`Текст спикера`
Регистрация — простой эндпоинт. Проверяем, что email не занят, хешируем пароль, сохраняем. Обратите внимание: `passwordEncoder.encode()` вызывается до сохранения. В базу попадает только хеш. Токен при регистрации не выдаём — пользователь должен явно залогиниться.

---

### Слайд 45. Логин: эндпоинт и генерация токена
`На слайде`
- `POST /auth/login` — открытый эндпоинт
- Принимает email + пароль
- Проверяет credentials через `AuthenticationManager`
- Генерирует JWT через `JwtService`
- Возвращает токен клиенту

`Пример кода`
```kotlin
@PostMapping("/login")
fun login(@Valid @RequestBody request: LoginRequest): ResponseEntity<TokenResponse> {
    val authentication = authenticationManager.authenticate(
        UsernamePasswordAuthenticationToken(request.email, request.password)
    )
    val token = jwtService.generateToken(authentication)
    return ResponseEntity.ok(TokenResponse(accessToken = token))
}
```

```kotlin
data class TokenResponse(
    val accessToken: String,
    val type: String = "Bearer"
)
```

`Текст спикера`
При логине мы используем `AuthenticationManager` из Spring Security. Он вызывает наш `UserDetailsService`, достаёт пользователя из БД, сравнивает пароли через BCrypt. Если совпали — аутентификация успешна, генерируем JWT. Если нет — Spring Security выбросит `BadCredentialsException`. Клиент получает токен и использует его в последующих запросах.

---

### Слайд 46. AuthenticationManager: bean
`На слайде`
- `AuthenticationManager` — центральный интерфейс аутентификации
- Spring Security не создаёт его bean автоматически (начиная со Spring Boot 3)
- Нужно объявить вручную в конфигурации

`Пример кода`
```kotlin
@Configuration
@EnableWebSecurity
class SecurityConfig {

    @Bean
    fun authenticationManager(config: AuthenticationConfiguration): AuthenticationManager {
        return config.authenticationManager
    }

    @Bean
    fun passwordEncoder(): PasswordEncoder = BCryptPasswordEncoder()

    // ... securityFilterChain
}
```

`Текст спикера`
Частая ошибка при настройке Spring Security: `AuthenticationManager` не инжектится. Начиная со Spring Boot 3, его нужно явно объявить как bean. Это одна строка, но без неё контроллер не сможет вызвать `authenticationManager.authenticate()`.

---

### Слайд 47. JWT-утилита: генерация и валидация
`На слайде`
- Библиотека: `io.jsonwebtoken:jjwt` (Java JWT)
- Три артефакта: `jjwt-api`, `jjwt-impl`, `jjwt-jackson`
- `JwtService` — сервис для генерации и парсинга токенов
- Секрет и TTL — из `application.yaml`

`Пример кода`
```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

`Текст спикера`
JJWT — самая популярная библиотека для работы с JWT в Java/Kotlin. Три артефакта: API — интерфейсы для компиляции, impl и jackson — реализации в runtime. Версия 0.12 — актуальная на момент курса. Секрет и время жизни токена выносим в `application.yaml`, чтобы не хардкодить.

---

### Слайд 48. JwtService: реализация
`На слайде`
- `generateToken()` — создание JWT из данных аутентификации
- `extractEmail()` — извлечение email (subject) из токена
- `isTokenValid()` — проверка подписи и срока действия

`Пример кода`
```kotlin
@Service
class JwtService(
    @Value("\${jwt.secret}") private val secret: String,
    @Value("\${jwt.expiration-ms}") private val expirationMs: Long
) {
    private val key: SecretKey by lazy {
        Keys.hmacShaKeyFor(secret.toByteArray())
    }

    fun generateToken(authentication: Authentication): String {
        val now = Date()
        return Jwts.builder()
            .subject(authentication.name)
            .claim("role", authentication.authorities.first().authority)
            .issuedAt(now)
            .expiration(Date(now.time + expirationMs))
            .signWith(key)
            .compact()
    }

    fun extractEmail(token: String): String {
        return extractClaims(token).subject
    }

    fun isTokenValid(token: String): Boolean {
        return try {
            extractClaims(token)
            true
        } catch (e: JwtException) {
            false
        }
    }

    private fun extractClaims(token: String): Claims {
        return Jwts.parser()
            .verifyWith(key)
            .build()
            .parseSignedClaims(token)
            .payload
    }
}
```

`Текст спикера`
`JwtService` инкапсулирует всю работу с токенами. `generateToken` — собирает JWT: subject — email пользователя, claim — роль, срок действия — из конфигурации. `extractClaims` — парсит токен и проверяет подпись. Если подпись не совпадает или токен истёк, jjwt выбросит `JwtException`. Секрет инжектится из `application.yaml` через `@Value`.

---

### Слайд 49. Конфигурация JWT в application.yaml
`На слайде`
```yaml
jwt:
  secret: ${JWT_SECRET:my-very-long-secret-key-that-is-at-least-256-bits-long-for-hs256}
  expiration-ms: 3600000   # 1 час
```
- `${JWT_SECRET:default}` — берёт из env, если нет — default
- В production: **всегда** через переменные окружения
- Секрет: ≥ 32 символа (256 бит) для HS256
- TTL: 15 мин – 1 час (баланс безопасность/удобство)

`Текст спикера`
Важная практика: секрет никогда не хардкодится в коде. В `application.yaml` указываем переменную окружения с фолбэком для локальной разработки. В production переменная `JWT_SECRET` должна быть длинной случайной строкой. Время жизни токена — один час для учебного проекта. В production обычно 15–30 минут.

---

### Слайд 50. JwtAuthenticationFilter: кастомный фильтр
`На слайде`
- Наследуется от `OncePerRequestFilter` — выполняется один раз за запрос
- Алгоритм:
  1. Извлечь заголовок `Authorization`
  2. Проверить, что начинается с `Bearer `
  3. Извлечь токен, проверить валидность
  4. Загрузить пользователя и установить `SecurityContext`
  5. Передать запрос дальше по цепочке

`Пример кода`
```kotlin
@Component
class JwtAuthenticationFilter(
    private val jwtService: JwtService,
    private val userDetailsService: UserDetailsService
) : OncePerRequestFilter() {

    override fun doFilterInternal(
        request: HttpServletRequest,
        response: HttpServletResponse,
        filterChain: FilterChain
    ) {
        val authHeader = request.getHeader("Authorization")

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response)  // нет токена — пропускаем
            return
        }

        val token = authHeader.substring(7)          // убираем "Bearer "

        if (jwtService.isTokenValid(token)) {
            val email = jwtService.extractEmail(token)
            val userDetails = userDetailsService.loadUserByUsername(email)
            val authToken = UsernamePasswordAuthenticationToken(
                userDetails, null, userDetails.authorities
            )
            SecurityContextHolder.getContext().authentication = authToken
        }

        filterChain.doFilter(request, response)
    }
}
```

`Текст спикера`
Это сердце JWT-аутентификации. Фильтр перехватывает каждый запрос. Если заголовка `Authorization` нет — пропускаем дальше: может быть, эндпоинт открытый. Если есть — извлекаем токен, проверяем подпись и срок действия, загружаем пользователя из БД и устанавливаем его в `SecurityContext`. После этого Spring Security знает, кто сделал запрос, и может проверить авторизацию. Ключевой момент: `filterChain.doFilter()` вызывается всегда — иначе запрос «застрянет» в фильтре.

---

### Слайд 51. Подключение фильтра в цепочку
`На слайде`
- `addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter::class.java)`
- JWT-фильтр должен стоять **перед** стандартным фильтром аутентификации
- Если JWT валиден — `SecurityContext` уже заполнен
- Стандартный фильтр увидит, что аутентификация есть, и пропустит

`Пример кода`
```kotlin
@Bean
fun securityFilterChain(
    http: HttpSecurity,
    jwtFilter: JwtAuthenticationFilter
): SecurityFilterChain {
    http {
        csrf { disable() }
        sessionManagement {
            sessionCreationPolicy = SessionCreationPolicy.STATELESS
        }
        authorizeHttpRequests {
            authorize("/auth/**", permitAll)
            authorize(HttpMethod.GET, "/api/v1/restaurants/**", permitAll)
            authorize(HttpMethod.GET, "/api/v1/dishes/**", permitAll)
            authorize(anyRequest, authenticated)
        }
        addFilterBefore<UsernamePasswordAuthenticationFilter>(jwtFilter)
    }
    return http.build()
}
```

`Текст спикера`
Вот полная конфигурация. Обратите внимание на `addFilterBefore` — наш JWT-фильтр встаёт перед стандартным. Правила авторизации: auth-эндпоинты открыты, GET-запросы к ресторанам и блюдам — открыты (пользователь может просмотреть меню без логина), всё остальное — только с токеном. Это соответствует матрице доступа, которую мы проектировали ранее.

---

### Слайд 52. @PreAuthorize: защита на уровне метода
`На слайде`
- `@EnableMethodSecurity` — включение аннотационной защиты
- `@PreAuthorize("hasRole('ADMIN')")` — проверка роли перед вызовом метода
- Работает на контроллерах и сервисах
- Альтернатива правилам в `SecurityFilterChain`
- SpEL (Spring Expression Language): `hasRole()`, `hasAuthority()`, `#id == authentication.principal.id`

`Пример кода`
```kotlin
@Configuration
@EnableMethodSecurity                              // ← включить
class SecurityConfig { /* ... */ }

@RestController
@RequestMapping("/api/v1/restaurants")
class RestaurantController(private val service: RestaurantService) {

    @GetMapping
    fun getAll(): List<RestaurantResponse> =       // доступно всем (permitAll в chain)
        service.getAll()

    @PostMapping
    @PreAuthorize("hasRole('ADMIN')")              // ← только ADMIN
    fun create(@Valid @RequestBody req: CreateRestaurantRequest): ResponseEntity<RestaurantResponse> =
        ResponseEntity.status(HttpStatus.CREATED).body(service.create(req))

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")              // ← только ADMIN
    fun delete(@PathVariable id: Long): ResponseEntity<Unit> {
        service.delete(id)
        return ResponseEntity.noContent().build()
    }
}
```

`Текст спикера`
`@PreAuthorize` — декларативная защита на уровне метода. Вместо того чтобы прописывать все правила в `SecurityFilterChain`, можно ставить аннотацию прямо на метод контроллера. Это удобно, когда правила зависят от HTTP-метода: GET `/restaurants` — открыт, POST `/restaurants` — только ADMIN. Не забудьте `@EnableMethodSecurity` — без неё аннотация игнорируется.

---

### Слайд 53. Получение текущего пользователя
`На слайде`
- `@AuthenticationPrincipal` — инжекция текущего пользователя в метод
- `SecurityContextHolder.getContext().authentication` — программный доступ
- Используется для: «мои заказы», «мой профиль»

`Пример кода`
```kotlin
@GetMapping("/my")
fun getMyOrders(
    @AuthenticationPrincipal userDetails: UserDetails
): List<OrderResponse> {
    return orderService.getOrdersByUserEmail(userDetails.username)
}

// Или через SecurityContextHolder (в сервисе)
fun getCurrentUserEmail(): String {
    val auth = SecurityContextHolder.getContext().authentication
    return auth.name
}
```

`Текст спикера`
Частая задача: показать пользователю только его заказы. `@AuthenticationPrincipal` инжектирует `UserDetails` текущего аутентифицированного пользователя прямо в метод контроллера. Из сервисного слоя можно обратиться к `SecurityContextHolder` напрямую. Это предотвращает IDOR-уязвимость: пользователь видит только свои данные, а не чужие.

---

### Слайд 54. CORS в Spring Boot
`На слайде`
- Напоминание: CORS — контролируемое ослабление Same-Origin Policy
- Без настройки: браузер блокирует запросы с другого origin
- Конфигурация через `SecurityFilterChain` или `@CrossOrigin`

`Пример кода`
```kotlin
// Вариант 1: глобально в SecurityFilterChain
http {
    cors {
        configurationSource = UrlBasedCorsConfigurationSource().apply {
            registerCorsConfiguration("/**", CorsConfiguration().apply {
                allowedOrigins = listOf("http://localhost:3000")
                allowedMethods = listOf("GET", "POST", "PUT", "DELETE")
                allowedHeaders = listOf("*")
                allowCredentials = true     // разрешить отправку credentials
            })
        }
    }
    // ...
}

// Вариант 2: на контроллере
@CrossOrigin(origins = ["http://localhost:3000"])
@RestController
@RequestMapping("/api/v1/restaurants")
class RestaurantController { /* ... */ }
```

`Текст спикера`
Два способа настроить CORS. Глобально в SecurityFilterChain — применяется ко всем эндпоинтам. Или `@CrossOrigin` на отдельном контроллере — когда нужны разные правила для разных API. В production указывайте конкретные домены, а не `*`. `allowCredentials = true` нужен, если фронтенд отправляет cookie или `Authorization` заголовок. Важно: `allowCredentials = true` несовместим с `allowedOrigins = *` — это ограничение спецификации.

---

### Слайд 55. CSRF в Spring Boot
`На слайде`
- По умолчанию Spring Security **включает** CSRF-защиту
- `CsrfFilter` генерирует токен → клиент должен отправлять его с каждым мутирующим запросом
- **Stateless API (JWT через Authorization header)**: `csrf { disable() }` — безопасно
- **Stateful API (сессии + cookie)**: CSRF-защита **обязательна**

`Пример кода`
```kotlin
// Stateless API: отключаем CSRF (наш случай)
http {
    csrf { disable() }
    sessionManagement { sessionCreationPolicy = SessionCreationPolicy.STATELESS }
    // ...
}

// Stateful API: CSRF включён (по умолчанию), настраиваем cookie-токен
http {
    csrf {
        csrfTokenRepository = CookieCsrfTokenRepository.withHttpOnlyFalse()
        // Spring генерирует XSRF-TOKEN cookie
        // Клиент читает его и отправляет в заголовке X-XSRF-TOKEN
    }
    // ...
}

// Stateful API: контроллер с CSRF-токеном (Thymeleaf делает это автоматически)
// Для SPA: клиент читает cookie XSRF-TOKEN и добавляет заголовок X-XSRF-TOKEN
// fetch("/api/orders", {
//   method: "POST",
//   headers: { "X-XSRF-TOKEN": getCookie("XSRF-TOKEN") }
// })
```

`Текст спикера`
Spring Security включает CSRF по умолчанию — это правильное поведение для server-rendered приложений. Для нашего stateless API мы отключаем CSRF, потому что аутентификация через заголовок `Authorization`, а не через cookie — вспомните механизм CSRF-атаки из первого блока. Но если бы мы использовали сессии с cookie, отключать CSRF нельзя. В этом случае Spring генерирует CSRF-токен и ожидает его в заголовке `X-XSRF-TOKEN`. `CookieCsrfTokenRepository` кладёт токен в cookie `XSRF-TOKEN`, который JavaScript может прочитать (поэтому `withHttpOnlyFalse`), а скрытая форма или SPA-клиент добавляет его в заголовок.

---

### Слайд 56. Полный путь запроса с безопасностью
`На слайде`
```
POST /api/v1/orders + Authorization: Bearer eyJ...
    ↓
[JwtAuthenticationFilter]
    → извлечь токен
    → проверить подпись
    → загрузить UserDetails
    → установить SecurityContext
    ↓
[AuthorizationFilter]
    → проверить: authenticated? ✅
    → проверить: hasRole? ✅
    ↓
[OrderController.create()]
    → @AuthenticationPrincipal → текущий пользователь
    ↓
[OrderService.createOrder()]
    ↓
201 Created
```

`Картинка`
Вертикальная цепочка обработки запроса: HTTP-запрос с Bearer-токеном → JwtAuthenticationFilter (подпись ✓, email, role) → AuthorizationFilter (роль ✓) → Controller → Service → 201 Created.

`Промпт для генерации`
Schematic vertical flow diagram on white background for a presentation slide. Top: rounded box "POST /api/v1/orders" with subtitle "Authorization: Bearer eyJ..." (gray). Arrow down to rounded box "JwtAuthenticationFilter" (orange) with four sub-steps listed inside: "1. Extract token", "2. Verify signature ✓", "3. Load UserDetails", "4. Set SecurityContext". Arrow down to rounded box "AuthorizationFilter" (light blue) with text "authenticated ✓ role ✓". Arrow down to rounded box "OrderController.create()" (green) with text "@AuthenticationPrincipal". Arrow down to rounded box "OrderService" (green). Arrow down to rounded box "201 Created" (green, bold). Clean flat style, no shadows, readable sans-serif font, numbered sub-steps, minimal colors on white background.

`Текст спикера`
Вот полный путь запроса через все слои безопасности. Клиент отправляет POST с JWT в заголовке. JwtAuthenticationFilter извлекает токен, проверяет подпись, загружает пользователя из БД и устанавливает его в SecurityContext. AuthorizationFilter проверяет правила из SecurityFilterChain. Контроллер получает текущего пользователя через `@AuthenticationPrincipal`. Сервис выполняет бизнес-логику. Каждый слой может отклонить запрос: невалидный токен — 401, нет нужной роли — 403.

---

## Блок 4. OAuth2 и OIDC (обзорно)

### Слайд 57. Зачем OAuth2, когда есть свой JWT
`На слайде`
- Свой JWT = свой сервер аутентификации, своя БД паролей
- **Проблемы:**
  - Вы отвечаете за хранение паролей, сброс, MFA
  - Пользователь создаёт ещё один аккаунт (password fatigue)
  - Каждый новый сервис — свои credentials
- **OAuth2:** делегирование аутентификации внешнему провайдеру
- «Войти через Google / GitHub / Яндекс»

`Текст спикера`
Всё, что мы реализовали — работает. Но есть обратная сторона: вы теперь отвечаете за хранение паролей, политику сброса, MFA, блокировку при brute force. В production это серьёзная ответственность. OAuth2 — стандарт делегирования: вместо того чтобы хранить пароли, вы доверяете аутентификацию Google, GitHub или корпоративному Keycloak. Пользователь логинится через знакомый интерфейс.

---

### Слайд 58. OAuth2: действующие лица
`На слайде`

| Роль | Описание | Пример |
|:---|:---|:---|
| **Resource Owner** | Пользователь | Иван |
| **Client** | Приложение, которому нужен доступ | Ваш Spring Boot сервис |
| **Authorization Server** | Выдаёт токены | Google, Keycloak |
| **Resource Server** | Хранит защищённые ресурсы | API с данными пользователя |

- Стандарт: RFC 6749
- Основной flow для веб-приложений: **Authorization Code**

`Текст спикера`
Четыре роли в OAuth2. Resource Owner — пользователь, чьи данные нужны. Client — ваше приложение. Authorization Server — тот, кто проверяет пароль и выдаёт токен (Google, Keycloak). Resource Server — API, который принимает токен и отдаёт данные. В нашем случае: Spring Boot сервис — это и Client, и Resource Server. Authorization Server — внешний.

---

### Слайд 59. OAuth2: Authorization Code Flow
`На слайде`
1. Пользователь нажимает «Войти через Google»
2. Приложение редиректит на Authorization Server
3. Пользователь логинится на стороне Google
4. Google возвращает **authorization code** → приложение
5. Приложение обменивает code → **access token** (серверный запрос)
6. Приложение использует access token для запросов к Resource Server

`Картинка`
Sequence-диаграмма Authorization Code Flow: User → App → Google Auth → User login → Google → App (code) → App → Google (code → token) → App → Resource Server.

`Промпт для генерации`
Schematic sequence diagram on white background for a presentation slide. Four vertical lifelines: "User" (left), "App (Client)" (center-left), "Google (Auth Server)" (center-right), "Resource Server" (right). Step 1: User clicks "Login with Google" on App. Step 2: App redirects User to Google with arrow labeled "redirect to /authorize". Step 3: User enters credentials on Google page. Step 4: Google redirects User back to App with arrow labeled "redirect to /callback?code=abc". Step 5: App sends server-to-server request to Google labeled "POST /token (code=abc)" and receives "access_token". Step 6: App sends request to Resource Server with "Authorization: Bearer token" and receives data. Clean flat style, no shadows, numbered steps, readable sans-serif font, minimal colors on white background.

`Текст спикера`
Authorization Code — самый безопасный flow для веб-приложений. Ключевой момент: authorization code передаётся через браузер, но обменивается на токен серверным запросом. Токен никогда не проходит через браузер. Именно так работают кнопки «Войти через Google» на большинстве сайтов.

---

### Слайд 60. OIDC: идентификация поверх OAuth2
`На слайде`
- **OAuth2** — только авторизация (доступ к ресурсам)
- **OIDC** (OpenID Connect) — добавляет аутентификацию (информацию о пользователе)
- Поверх OAuth2 добавляет **ID Token** (JWT с данными пользователя)
- Эндпоинт `/userinfo` — получить профиль пользователя
- Claims: `sub`, `email`, `name`, `picture`
- OAuth2 отвечает на «что можно?», OIDC — на «кто это?»

`Текст спикера`
OAuth2 сам по себе не говорит, кто пользователь — он только выдаёт токен доступа к ресурсам. OIDC — расширение OAuth2, которое добавляет стандартизированный ID Token с данными пользователя. Когда вы нажимаете «Войти через Google» и приложение получает ваш email и имя — это OIDC. Большинство современных провайдеров поддерживают и OAuth2, и OIDC.

---

### Слайд 61. Keycloak и Spring Security OAuth2
`На слайде`
- **Keycloak** — open-source Identity Provider (Red Hat)
- Поддерживает OAuth2, OIDC, SAML
- Управление пользователями, ролями, MFA — через UI
- Spring Boot интеграция:
  ```yaml
  spring:
    security:
      oauth2:
        resourceserver:
          jwt:
            issuer-uri: http://localhost:8180/realms/delivery
  ```
- Альтернативы: Auth0, Okta, Firebase Auth

`Текст спикера`
Keycloak — готовый Authorization Server, который можно поднять в Docker. Он берёт на себя всю работу: хранение пользователей, логин-форму, выдачу токенов, MFA. Ваше приложение только проверяет подписанный JWT. Конфигурация в Spring Boot — буквально три строки. В рамках курса мы реализуем свой JWT, но в production Keycloak или аналоги — более зрелый выбор. Это тема для самостоятельного изучения.

---

### Слайд 62. Итоги и связь с лабораторной
`На слайде`
- `ЛР-7` (2 занятия): реализация безопасности
  - Регистрация и логин (BCrypt, JWT)
  - `JwtAuthenticationFilter` — фильтр аутентификации
  - `SecurityFilterChain` — конфигурация правил
  - Роли `USER` и `ADMIN`, `@PreAuthorize`
  - Матрица доступа для эндпоинтов
- Ключевая цель: API, к которому не может обратиться кто угодно

`Текст спикера`
В ЛР-7 вы реализуете всё, что мы разобрали в блоках 1–3: регистрацию с BCrypt, логин с выдачей JWT, фильтр для проверки токена, конфигурацию Spring Security и ролевую модель. Лабораторная рассчитана на два занятия — времени достаточно, чтобы сделать аккуратно. OAuth2 и Keycloak — материал для самостоятельного изучения, в лабораторной они не требуются.

---

## Блок трансляции кода (без отдельного слайда)
1. Показать, что после добавления `spring-boot-starter-security` все эндпоинты возвращают 401.
2. Создать `UserEntity` с email, password (BCrypt), role.
3. Реализовать `POST /auth/register` — регистрация с хешированием пароля.
4. Реализовать `POST /auth/login` — проверка credentials, генерация JWT.
5. Показать структуру JWT на jwt.io — декодировать payload.
6. Создать `JwtAuthenticationFilter`, добавить в `SecurityFilterChain`.
7. Отправить запрос с `Authorization: Bearer <token>` — показать 200.
8. Отправить запрос без токена на закрытый эндпоинт — показать 401.
9. Добавить `@PreAuthorize("hasRole('ADMIN')")` на POST-эндпоинт ресторана — показать 403 для USER.

## Материалы к лекции
- Spring Security Reference: `https://docs.spring.io/spring-security/reference/`
- Spring Security Kotlin DSL: `https://docs.spring.io/spring-security/reference/servlet/configuration/kotlin.html`
- JWT.io — визуализация JWT: `https://jwt.io/`
- RFC 7519 (JWT): `https://datatracker.ietf.org/doc/html/rfc7519`
- JJWT (Java JWT): `https://github.com/jwtk/jjwt`
- OWASP API Security Top 10: `https://owasp.org/API-Security/`
- Baeldung — Spring Security JWT: `https://www.baeldung.com/spring-security-jwt`
- Baeldung — Spring Security OAuth2: `https://www.baeldung.com/spring-security-oauth`
- OAuth 2.0 Simplified: `https://www.oauth.com/`
- Keycloak: `https://www.keycloak.org/`
