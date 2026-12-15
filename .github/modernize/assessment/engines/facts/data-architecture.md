# Data Architecture & Persistence Layer

The persistence model has one application entity mapped through Spring Data JPA and Hibernate to Oracle. The photo content is stored in the database as a BLOB alongside upload metadata.

## Database Configuration

| Service/Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| photoalbum-java-app | Oracle | Default | Oracle JDBC `ojdbc8` 21.5.0.0 | Environment-backed JDBC URL; default points to `oracle-db:1521/FREEPDB1` | None detected; Hibernate creates schema on startup |
| photoalbum-java-app | Oracle | `docker` | Oracle JDBC `ojdbc8` 21.5.0.0 | Compose supplies the Oracle service URL and credentials through environment variables | None detected; Hibernate creates schema on startup |
| Tests | H2 in-memory | `test` | H2 2.1.214 | `jdbc:h2:mem:testdb` | Hibernate `create-drop` for tests |

## Data Ownership per Service

| Service | Tables Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| photoalbum-java-app | `PHOTOS` | Spring Data JPA / Hibernate | None identified | Stores metadata and photo bytes in one Oracle table |
| Oracle database container | Application schema for Photo Album | Oracle Database | None identified | Initialization scripts create a least-privilege app user; database volume persists data |

## Entity Model

The `Photo` entity is the only persistent application entity. There are no entity-to-entity relationships.

```mermaid
erDiagram
    Photo {
        string id PK
        string originalFileName
        bytes photoData
        string storedFileName
        string filePath
        long fileSize
        string mimeType
        datetime uploadedAt
        int width
        int height
    }
```

## Key Repository Methods

| Service | Repository | Notable Methods | Purpose |
|---|---|---|---|
| photoalbum-java-app | `PhotoRepository` (`Photo`, `src/main/java/com/photoalbum/repository/PhotoRepository.java`) | `findAllOrderByUploadedAtDesc()` | Lists photos newest-first |
| photoalbum-java-app | `PhotoRepository` | `findPhotosUploadedBefore(LocalDateTime)` / `findPhotosUploadedAfter(LocalDateTime)` | Supports previous/next photo navigation |
| photoalbum-java-app | `PhotoRepository` | `findPhotosByUploadMonth(String, String)` | Filters uploads by year and month using Oracle `TO_CHAR` |
| photoalbum-java-app | `PhotoRepository` | `findPhotosWithPagination(int, int)` | Applies Oracle `ROWNUM` pagination |
| photoalbum-java-app | `PhotoRepository` | `findPhotosWithStatistics()` | Returns file-size rank and cumulative total using Oracle analytic functions |

Standard CRUD operations are inherited from `JpaRepository`. Query values that come from method parameters use named binds.

## Caching Strategy

No application cache provider or cache annotations were found. There is no Redis, Caffeine, EhCache, JCache, or Hibernate second-level cache configuration. Browser cache-busting timestamps are added to image URLs; this is not a server-side data cache.

## Data Ownership Boundaries

A single Oracle schema is shared by the one application service; there are no separate bounded-context databases or cross-service database calls. `PhotoRepository` is the application data-access boundary, and `PhotoServiceImpl` coordinates all observed reads and writes. Photo details and BLOB bytes are returned from the same row. The Docker profile's schema behavior is Hibernate-managed rather than a versioned migration workflow.

### Data Classification & Sensitivity

| Entity | Sensitive Fields | Classification | Controls in Place |
|---|---|---|---|
| Photo | `originalFileName`, `photoData` | Potential personal data: filenames and image contents may contain identifying information; no PHI or PCI fields are modeled | No field-level masking or application-level encryption is configured. Database/storage encryption is not established by the repository configuration. |

