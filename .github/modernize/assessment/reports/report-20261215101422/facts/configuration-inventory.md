# Configuration & Externalized Settings Inventory

Configuration is sourced from Maven, Spring property files, Docker Compose, environment variables, and Oracle initialization scripts. Runtime profiles include the default configuration, `docker`, and the test-only `test` profile; secret values are not embedded in this inventory.

## Configuration Sources

| Source | Type | Path/Location | Notes |
|---|---|---|---|
| Maven project | Build and dependency configuration | `pom.xml` | Spring Boot parent and Java compiler target; no Maven profiles |
| Default Spring properties | Runtime config | `src/main/resources/application.properties` | App port, database placeholders, multipart settings, and logging |
| Docker Spring properties | Runtime profile config | `src/main/resources/application-docker.properties` | Oracle profile and Docker-specific logging settings |
| Test Spring properties | Test profile config | `src/test/resources/application-test.properties` | H2 in-memory database and test settings |
| Docker Compose | Container and environment config | `docker-compose.yml` | Starts Oracle and app; reads required secrets from `.env` |
| Environment template | Secret/config template | `.env.example` | Contains placeholder values only; local `.env` is ignored |
| Oracle bootstrap | Database initialization | `oracle-init/*` | Creates the application schema user and verifies database readiness |
| Dockerfile | Container build/runtime config | `Dockerfile` | Java 8 build/runtime images and JVM heap options |

## Build Profiles

| Profile | Activation | Purpose | Key Dependencies/Plugins |
|---|---|---|---|
| Maven default | Default Maven invocation | Builds executable JAR with Spring Boot Maven plugin | Spring Boot parent 2.7.18; no named Maven profile declared |
| Docker build | Dockerfile build stages | Package application and run JAR in Java 8 runtime image | Maven 3.9.6 / Eclipse Temurin 8 build stage; Temurin 8 JRE runtime |

## Runtime Profiles

| Profile | Activation Method | Config Files | Key Overrides |
|---|---|---|---|
| Default | No active profile specified | `application.properties` | Oracle JDBC defaults; app listens on 8080 |
| `docker` | Compose sets `SPRING_PROFILES_ACTIVE=docker` | `application.properties`, `application-docker.properties` | Oracle service URL; INFO app logging, WARN Spring web logging |
| `test` | `@ActiveProfiles("test")` in test | `application.properties`, `application-test.properties` | H2 memory database, `create-drop`, reduced SQL logging |

## Properties Inventory

| Property Key | Default / Source | Profiles | Source |
|---|---|---|---|
| `server.port` | `8080` | default, docker | Property file |
| `spring.datasource.url` | `${SPRING_DATASOURCE_URL:jdbc:oracle:thin:@oracle-db:1521/FREEPDB1}` | default, docker | Environment placeholder with default |
| `spring.datasource.username` | `${SPRING_DATASOURCE_USERNAME:photoalbum}` | default, docker | Environment placeholder with default |
| `spring.datasource.password` | `${SPRING_DATASOURCE_PASSWORD}` | default, docker | Required environment variable; value intentionally omitted |
| `spring.datasource.driver-class-name` | `oracle.jdbc.OracleDriver` | default, docker | Property file |
| `spring.jpa.database-platform` | Oracle dialect | default, docker | Property file |
| `spring.jpa.hibernate.ddl-auto` | `create` | default, docker | Property file |
| `spring.jpa.show-sql` | `true` | default, docker | Property file |
| `spring.servlet.multipart.max-file-size` / `max-request-size` | `10MB` / `50MB` | default | Property file |
| `app.file-upload.max-file-size-bytes` | `10485760` | default, docker, test | Property file |
| `app.file-upload.allowed-mime-types` | JPEG, PNG, GIF, WebP | default, docker, test | Property file |
| `app.file-upload.max-files-per-upload` | `10` | default, docker, test | Declared property; enforcement in upload controller was not identified |
| `logging.level.com.photoalbum` | DEBUG / INFO | default / docker | Property files |
| `app.admin.username` | Compose `APP_ADMIN_USERNAME`, default `admin` | Docker | Security configuration placeholder |
| `app.admin.password` | Required `APP_ADMIN_PASSWORD` | Docker | Required environment secret; value intentionally omitted |

## Startup Parameters & Resource Requirements

| Service | JVM/Runtime Options | Memory | Instance Count |
|---|---|---|---|
| photoalbum-java-app | `-Xms256m -Xmx512m` via `JAVA_OPTS` | JVM heap capped at 512 MiB; container memory limit not set | One Compose container; no scaling configuration |
| oracle-db | Oracle container defaults | No Compose memory limit configured; README recommends at least 4 GB available to Docker | One Compose container |

## Startup Dependency Chain

1. Docker Compose starts `oracle-db` and performs its configured health check (`healthcheck.sh`, 30-second interval, 10-second timeout, 15 retries, 180-second start period).
2. `photoalbum-java-app` starts only after `oracle-db` is healthy (`depends_on: condition: service_healthy`).
3. The application uses `restart: on-failure`; no external config server, readiness endpoint, or additional startup dependency was found.

## Secrets & Sensitive Configuration

| Secret Reference | Type | Storage (masked) |
|---|---|---|
| `ORACLE_PASSWORD` | Oracle administrator password | Required environment variable loaded by Compose; `.env.example` contains a placeholder only |
| `APP_USER_PASSWORD` / `SPRING_DATASOURCE_PASSWORD` | Application database password | Required environment variable; actual value not included |
| `APP_ADMIN_PASSWORD` | Application HTTP Basic password | Required environment variable; actual value not included |

### Secrets Provisioning Workflow

The operator copies `.env.example` to the ignored local `.env` file and supplies unique values. Docker Compose passes database and admin credentials into the relevant containers as environment variables. No Key Vault, Vault, AWS Secrets Manager, managed identity, or encrypted property workflow is configured. The test profile defines a test-only credential for context initialization; its value is not reproduced here.

## Feature Flags

| Flag Name | Default | Controlled By |
|---|---|---|
| None identified | N/A | No feature-flag framework or conditional feature toggle was found |

## Framework & Runtime Versions

| Component | Version | Source |
|---|---|---|
| Java source/target | 8 | `pom.xml` |
| Spring Boot | 2.7.18 | `pom.xml` parent |
| Spring Framework | 5.3.31 | Maven dependency tree |
| Spring Security | 5.7.11 | Maven dependency tree |
| Hibernate | 5.6.15.Final | Maven dependency tree |
| Thymeleaf | 3.0.15.RELEASE | Maven dependency tree |
| Oracle JDBC | 21.5.0.0 | Maven dependency tree |
| Maven | 3.9.6 in Docker build image | `Dockerfile` |
| Application runtime image | Eclipse Temurin 8 JRE | `Dockerfile` |
| Database container | `gvenzl/oracle-free:latest` | `docker-compose.yml`; README separately describes Oracle XE 21c |
