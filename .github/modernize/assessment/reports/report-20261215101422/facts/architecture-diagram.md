# Architecture Diagram

Photo Album is a single Spring Boot web application backed by an Oracle database. The diagrams show the browser request flow, application layers, and the principal controller-to-service-to-repository relationships.

## Application Architecture

```mermaid
flowchart TD
    subgraph ClientLayer["Client Layer"]
        Browser["Browser and static JavaScript"]
    end
    subgraph ApplicationLayer["Application Layer - Spring Boot 2.7.18"]
        MVC["Spring MVC and Thymeleaf"]
        Auth["Spring Security HTTP Basic"]
        Controllers["Gallery, Detail, and Photo controllers"]
        Services["PhotoService business logic"]
    end
    subgraph DataLayer["Data Layer"]
        Repositories["Spring Data JPA repositories"]
        Hibernate["Hibernate ORM 5.6.15"]
        Oracle[("Oracle Database")]
    end
    Browser -->|"HTTP page and upload requests"| MVC
    MVC --> Auth
    Auth -->|"authorized state changes"| Controllers
    MVC --> Controllers
    Controllers -->|"photo operations"| Services
    Services -->|"repository calls"| Repositories
    Repositories --> Hibernate
    Hibernate -->|"SQL and BLOB persistence"| Oracle
    Oracle -->|"photo metadata and bytes"| Hibernate
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---:|---|
| Presentation | Spring MVC and Thymeleaf | Spring Boot 2.7.18 / Thymeleaf 3.0.15.RELEASE | Server-rendered gallery and detail pages; JSON upload response |
| Business | Java PhotoService | Java 8 source target | Upload validation, photo operations, and navigation |
| Persistence | Spring Data JPA and Hibernate | 2.7.18 / 5.6.15.Final | Repository abstraction and ORM mapping |
| Database | Oracle Database | Compose image `gvenzl/oracle-free:latest` | Photo metadata and photo BLOB storage |
| Security | Spring Security | 5.7.11 | HTTP Basic authentication on state-changing endpoints |
| Build and runtime | Maven / Eclipse Temurin | Maven 3.9.6 Docker build; Java 8 | Builds and runs the executable Spring Boot JAR |

### Data Storage & External Services

The only external application dependency is Oracle Database, used for the `Photo` entity and its binary image data. No external APIs, message brokers, caches, or separate application services are configured. The database image is tagged `latest`, while the README refers to Oracle XE 21c, so the exact runtime database version is not pinned consistently.

### Key Architectural Decisions

- A single deployable Spring Boot application uses controller, service, and repository layers.
- Photo bytes are stored as Oracle BLOBs; the upload-generated filesystem-style path is retained for compatibility and is not used to serve files.
- The Docker Compose application waits for the database health check before startup; all other external integration patterns are absent.

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation["Presentation"]
        HomeCtrl["HomeController"]
        DetailCtrl["DetailController"]
        PhotoCtrl["PhotoFileController"]
        Views["Thymeleaf views and upload.js"]
    end
    subgraph BusinessLogic["Business Logic"]
        PhotoSvc["PhotoServiceImpl"]
    end
    subgraph DataAccess["Data Access"]
        PhotoRepo["PhotoRepository"]
        PhotoEntity["Photo entity"]
        OracleDB[("Oracle Database")]
    end
    subgraph Infrastructure["Infrastructure"]
        SecurityCfg["SecurityConfig"]
    end
    Views -->|"requests and upload results"| HomeCtrl
    Views -->|"photo navigation and deletion"| DetailCtrl
    Views -->|"image bytes"| PhotoCtrl
    HomeCtrl -->|"delegates"| PhotoSvc
    DetailCtrl -->|"delegates"| PhotoSvc
    PhotoCtrl -->|"retrieves photo bytes"| PhotoSvc
    PhotoSvc -->|"queries and persists"| PhotoRepo
    PhotoRepo -->|"maps"| PhotoEntity
    PhotoRepo -->|"JPA operations"| OracleDB
    SecurityCfg -.->|"protects POST operations"| HomeCtrl
    SecurityCfg -.->|"protects deletion"| DetailCtrl
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| HomeController | Presentation | Spring MVC controller | Renders gallery and accepts multipart uploads |
| DetailController | Presentation | Spring MVC controller | Renders photo details/navigation and handles deletion |
| PhotoFileController | Presentation | Spring MVC controller | Returns stored BLOB bytes as an HTTP resource |
| PhotoServiceImpl | Business Logic | Spring service | Validates uploads and coordinates photo persistence and retrieval |
| PhotoRepository | Data Access | Spring Data JPA repository | Persists photos and runs Oracle-specific queries |
| Photo | Data Access | JPA entity | Represents metadata and binary content for one photo |
| SecurityConfig | Infrastructure | Spring Security configuration | Uses HTTP Basic and protects upload/delete POST routes |
