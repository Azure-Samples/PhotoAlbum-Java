# API & Service Communication Contracts

The application exposes five HTTP routes from one deployable service. Communication is synchronous HTTP between browser and application, followed by synchronous in-process service/repository calls to Oracle.

## Service Catalog

| Service | Port | Category | Purpose |
|---|---:|---|---|
| photoalbum-java-app | 8080 | API Layer / Web UI | Gallery, upload, detail, delete, and image delivery |
| oracle-db | 1521 | Infrastructure | Persists photo records and BLOB content; Docker Compose database dependency |

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| photoalbum-java-app | GET | `/` | No body | Thymeleaf gallery page with photos |
| photoalbum-java-app | POST | `/upload` | Multipart `files` list | JSON map with uploaded and failed photo results; 400 when no files are supplied |
| photoalbum-java-app | GET | `/detail/{id}` | Path parameter `id` | Thymeleaf detail page; redirects to `/` for empty or missing IDs |
| photoalbum-java-app | POST | `/detail/{id}/delete` | Path parameter `id` | Redirect to `/` with success/failure flash message |
| photoalbum-java-app | GET | `/photo/{id}` | Path parameter `id` | `Resource` containing image bytes; 404 if missing and 500 on exception |

## Management & Observability Endpoints

| Service | Endpoint | Custom Metrics |
|---|---|---|
| photoalbum-java-app | None identified; Spring Boot Actuator is not declared | None identified |

## DTOs & Contracts

`UploadResult` is a mutable service result carrying per-file success state, filename, error message, and photo ID. The upload endpoint builds a dynamic JSON map for successful and failed upload details rather than using a dedicated response DTO. `Photo` is the service-level JPA entity passed to the Thymeleaf model; it is not immutable. Jackson provides the Spring Boot JSON serialization stack. No OpenAPI/Swagger, protobuf, or GraphQL contracts were found.

## Communication Patterns

- Browser calls are synchronous HTTP. Controllers call `PhotoService`; the service calls `PhotoRepository`; the repository uses JPA/Hibernate against the single Oracle database.
- No asynchronous messaging, remote service calls, API gateway, service discovery, retry, circuit breaker, or client-side load balancing was found.
- Upload and delete POST operations require HTTP Basic authentication. Gallery, details, and photo reads are permitted without authentication. The application does not configure TLS; deployment must provide HTTPS externally if required. The security configuration disables CSRF and uses stateless requests.
- Docker Compose starts the app only after Oracle reports healthy. Full startup details are in `configuration-inventory.md`.

## Service Technology Matrix

| Service | Web | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| photoalbum-java-app | Spring MVC / Thymeleaf | Spring Data JPA / Hibernate | None | None | Not declared | None identified | None identified |
| oracle-db | Oracle Database | Relational database | N/A | N/A | Compose health check only | N/A | N/A |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant Client as "Browser"
    participant Security as "Spring Security"
    participant Controller as "Photo Controller"
    participant Service as "PhotoService"
    participant Repository as "PhotoRepository"
    participant Database as "Oracle Database"
    Client->>Security: POST /upload with multipart files
    Security->>Security: Authenticate HTTP Basic credentials
    alt Authentication rejected
        Security-->>Client: 401 Unauthorized
    else Authenticated request
        Security->>Controller: Forward upload request
        Controller->>Service: uploadPhoto(file)
        Service->>Service: Check MIME type, size, and image dimensions
        alt Validation rejected
            Service-->>Controller: Failed UploadResult
            Controller-->>Client: JSON failedUploads result
        else Accepted upload
            Service->>Repository: save(Photo)
            Repository->>Database: Insert metadata and BLOB
            Database-->>Repository: Persisted Photo
            Repository-->>Service: Photo with ID
            Service-->>Controller: Successful UploadResult
            Controller-->>Client: JSON uploadedPhotos result
        end
    end
```
