# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Student Attendance Portal

## Structure

- `app/` — Spring Boot app (Java 21, Maven wrapper, Thymeleaf UI, H2 database). The Maven project lives here, not at the repo root.
- `tests/` — UI tests (Selenium + TestNG) and API tests (REST Assured), separate from the app's own unit tests in `app/src/test/`.
- `docs/backlog/acceptance-criteria.md` — source of truth for acceptance criteria (ACs).

Base package is `com.school.attendance_portal` (underscore — the hyphenated name is not a valid Java package). New components must live under it so `@SpringBootApplication` component scanning picks them up.

## Commands

Use the Maven wrapper from `app/` (`./mvnw` in Git Bash, `.\mvnw.cmd` in PowerShell).

```bash
cd app && ./mvnw -q verify                 # build + unit tests
cd app && ./mvnw spring-boot:run           # run the app (http://localhost:8080)
cd app && ./mvnw test -Dtest=SomeTests             # single test class
cd app && ./mvnw test -Dtest=SomeTests#someMethod  # single test method
```

## Rules

- Never commit to `main`. Branch as `feature/SAP-<n>-<name>` or `test/SAP-<n>-<name>`.
- Every AC maps to at least one test named with its AC ID (e.g. `S6_AC03`). AC IDs are written `S6-AC03` in `docs/backlog/acceptance-criteria.md`; use an underscore in test names.
- Error messages must match the AC text exactly.
- Role checks on every controller endpoint; never trust a role supplied in the request (derive it from the authenticated principal).
- No secrets in code; put them in `application-local.properties` (git-ignored).

## Stack notes

Spring Boot 4.2, server-rendered:

- **Web:** Spring MVC + Thymeleaf (`src/main/resources/templates/`), with `thymeleaf-extras-springsecurity6` for `sec:` attributes in templates.
- **Persistence:** Spring Data JPA on in-memory H2 (data is lost on restart); H2 web console via `spring-boot-h2console`.
- **Security:** Spring Security is on the classpath, so every endpoint requires login until a `SecurityFilterChain` bean is defined. If the H2 console is used, the security config must permit its path and relax CSRF/frame-options for it.
- **Validation:** Jakarta Bean Validation. DevTools enables automatic restarts during `spring-boot:run`.
- **Testing:** Spring Boot 4 splits test support into per-starter test modules (`*-data-jpa-test`, `*-webmvc-test`, `*-security-test`, `*-thymeleaf-test`, `*-validation-test`) instead of a single `spring-boot-starter-test`; add the matching module when a new test slice is needed.
