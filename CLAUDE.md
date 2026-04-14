# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **curriculum planning repository** for a 16-lecture backend web development course ("Современные средства и методы веб-разработки"). It contains markdown documents, lab assignments, and OpenAPI specs — not a runnable application. There is no build system, test suite, or executable code in the repository itself.

## Course Structure

The course has two synchronized tracks:

- **`lec/`** — 8 lecture plans, each covering theory (2 lectures per conceptual block)
- **`lab/`** — 15 lab assignments that implement practical skills progressively

Key planning documents:
- [`plan.md`](plan.md) — master 16-week course plan organized into 4 blocks
- [`topics.md`](topics.md) — 29 sequential topics with learning objectives
- [`kursovaya.md`](kursovaya.md) — capstone project specifications (10 topic options + custom topic rules)
- [`lab/plan.md`](lab/plan.md) — unified lab track with the cross-cutting project description
- [`lab/track.md`](lab/track.md) — state of the student's project before/after each lab
- [`lec/plan.md`](lec/plan.md) — lecture schedule synchronized to labs

## Lab Architecture

**Labs 1–2** are standalone mini-projects (Kotlin fundamentals, Spring Boot basics).

**Labs 3–15** build a single evolving **Food Delivery Service** project:
- Core entities: `Restaurant`, `Dish`, `User`, `Order`
- Each lab adds a layer: persistence → JPA relations → validation/error handling → testing (JUnit 5, Mockito/MockK, MockMvc, Testcontainers) → security (JWT) → Docker/CI → caching (Redis) → async/scheduling → RabbitMQ → WebSocket → monitoring → load testing

Each lab directory contains a `readme.md` with the assignment. Some labs also include `run-test.sh` (API integration tests via curl/jq). Labs with API contracts also have `spec.yaml` (OpenAPI): [`lab/3/spec.yaml`](lab/3/spec.yaml), [`lab/4/spec.yaml`](lab/4/spec.yaml), [`lab/5/spec.yaml`](lab/5/spec.yaml). Lab 6 has no `run-test.sh` or `spec.yaml` — students write their own tests.

## Existing Content

Lectures created so far: `lec/1/` through `lec/4/`. Labs created so far: `lab/1/` through `lab/8/`.

## Technology Stack (Student Projects)

Students implement labs using:
- **Kotlin** + **Spring Boot** (Maven or Gradle)
- **Spring Data JPA** / **Hibernate** with PostgreSQL
- **Flyway** or **Liquibase** for migrations
- **Spring Security** + JWT
- **Testcontainers** for integration tests
- **Docker** + **docker-compose** + **GitHub Actions**
- **Redis** (caching), **RabbitMQ** (messaging)
- **SpringDoc OpenAPI**, **Spring Actuator**, **k6** (load testing)

## Course Block Overview

| Block | Lectures | Labs | Focus |
|-------|----------|------|-------|
| 1 | 1–4 | 1–4 | Kotlin, Spring Boot, JPA, relations, migrations |
| 2 | 5–8 | 5–8 | Error handling, testing, Spring Security, JWT |
| 3 | 9–12 | 9–12 | Docker, CI/CD, Redis, async, RabbitMQ |
| 4 | 13–16 | 13–15 | WebSocket, Actuator, load testing, capstone defense |

## Content Conventions

- Lecture plans in `lec/` describe what to explain in synchronous sessions
- Lab readmes describe what the student must implement, not how
- Lab specs reference the cross-cutting project state from `lab/track.md`
- OpenAPI specs (`spec.yaml`) define the expected API contract before implementation
