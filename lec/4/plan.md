# Блок 1. Введение
* проблема АПИ: любой может сделать запрос к серверу и получить ответ, если знает url
* какие еще угрозы апи могут быть (OWASP API Security)
* пути решения проблемы защиты API (обзорно)
* авторизация и аутентификация отличия
* стейтфул и стейтлес что это и отличия
* роли и права доступа (RBAC)
* матрица доступа для сервиса доставки

# Блок 2. JWT
* токены доступа и их виды (opaque vs self-contained)
* JWT: структура (Header, Payload, Signature)
* жизненный цикл JWT и refresh-токен
* безопасность JWT: хранение, частые ошибки

# Блок 3. Spring Security + JWT — реализация
* Spring Security: архитектура и Security Filter Chain
* SecurityFilterChain: конфигурация (Kotlin DSL)
* BCryptPasswordEncoder
* UserEntity и UserDetailsService
* эндпоинты /auth/register и /auth/login
* JwtService: генерация и валидация (jjwt)
* JwtAuthenticationFilter: кастомный фильтр
* подключение фильтра в цепочку
* @PreAuthorize и защита методов по ролям
* получение текущего пользователя (@AuthenticationPrincipal)
* CORS и CSRF для stateless API

# Блок 4. OAuth2 и OIDC (обзорно)
* протокол OAuth2: механизм работы, действующие "лица"
* Authorization Code Flow
* OIDC поверх OAuth2
* Keycloak как Identity Provider, Spring Security OAuth2