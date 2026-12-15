# Dependency Map

Photo Album declares 11 direct Maven dependencies. Maven resolves 101 unique dependency coordinates across compile, runtime, and test scopes; this map focuses on representative production libraries and separates test dependencies.

## Dependencies

```mermaid
flowchart LR
    App["Photo Album"]
    subgraph Web["Web Frameworks"]
        WebStarter["Spring Boot Web 2.7.18"]
        ThymeleafStarter["Spring Boot Thymeleaf 2.7.18"]
        Thymeleaf["Thymeleaf 3.0.15.RELEASE"]
        Tomcat["Embedded Tomcat 9.0.83"]
    end
    subgraph Data["Database and ORM"]
        JpaStarter["Spring Boot Data JPA 2.7.18"]
        Hibernate["Hibernate 5.6.15.Final"]
        OracleDriver["Oracle JDBC 21.5.0.0"]
        Hikari["HikariCP 4.0.3"]
    end
    subgraph Security["Security"]
        SecurityStarter["Spring Boot Security 2.7.18"]
        SpringSecurity["Spring Security 5.7.11"]
    end
    subgraph Logging["Logging"]
        Logback["Logback 1.2.12"]
        Log4j["Log4j API 2.17.2"]
    end
    subgraph Utilities["Utilities"]
        Jackson["Jackson 2.13.5"]
        CommonsIO["Commons IO 2.11.0"]
        Devtools["Spring Boot DevTools 2.7.18"]
    end
    App -->|"web"| Web
    App -->|"persistence"| Data
    App -->|"authentication"| Security
    App -->|"logging"| Logging
    App -->|"support"| Utilities
    WebStarter -.->|"includes"| Tomcat
    ThymeleafStarter -.->|"includes"| Thymeleaf
    JpaStarter -.->|"uses"| Hibernate
    JpaStarter -.->|"uses"| Hikari
    SecurityStarter -.->|"includes"| SpringSecurity
```

### Dependency Summary

| Category | Count shown | Key Libraries | Notes |
|---|---:|---|---|
| Web Frameworks | 4 | Spring Boot Web and Thymeleaf, Thymeleaf, embedded Tomcat | Servlet-based MVC and server-rendered views |
| Database / ORM | 4 | Spring Data JPA, Hibernate, Oracle JDBC, HikariCP | Oracle is the configured runtime database |
| Security | 2 | Spring Boot Security, Spring Security | HTTP Basic protection configured for state-changing endpoints |
| Logging | 2 | Logback, Log4j API | Spring Boot logging stack |
| Utilities | 3 | Jackson, Commons IO, Spring Boot DevTools | DevTools is optional; Jackson handles JSON support |

The diagram presents selected key runtime dependencies, not all transitive libraries. Maven resolved 101 unique coordinates: 73 compile, 2 runtime, and 26 test-scope entries.

### Version & Compatibility Risks

The project uses Spring Boot 2.7.18 with Java 8 and older managed Spring Framework, Spring Security, Hibernate, Jackson, Tomcat, and Commons IO versions. The dependency CVE scan reported known advisories across the resolved dependency tree (including low-severity items); see the security assessment for the complete advisory list and patched-version details. The Oracle JDBC driver is runtime-scoped, while H2 is test-scoped.

### Notable Observations

- Dependency versions are primarily inherited from the Spring Boot 2.7.18 parent BOM; there is no lockfile.
- The Maven dependency tree includes 26 test-scope dependencies, including JUnit 5, Mockito, AssertJ, and H2.
- The build declares Commons IO directly; the primary persistence driver is Oracle JDBC.

## Test Dependencies

| Framework | Version | Notes |
|---|---|---|
| Spring Boot Starter Test | 2.7.18 | Test support and Spring test integration |
| JUnit Jupiter | 5.8.2 | Unit-test framework and engine |
| Mockito | 4.5.1 | Test doubles |
| AssertJ | 3.22.0 | Assertions |
| H2 | 2.1.214 | In-memory test database |
| JSONPath / JSONassert | 2.7.0 / 1.5.1 | JSON response assertions |

Total test-scope dependencies: 26

The checked-in tests currently contain a Spring context-load test. No dedicated integration-test container or contract-testing framework is declared.
