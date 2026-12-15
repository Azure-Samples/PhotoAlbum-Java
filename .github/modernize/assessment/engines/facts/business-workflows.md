# Core Business Workflows

Photo Album lets users upload, browse, inspect, navigate, and delete image files. The core business record is one photo with its metadata and binary contents, stored together in the application database.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| Photo | photoalbum-java-app / Photo Gallery | An uploaded image and the metadata needed to display, navigate, and remove it | One independent photo record; no relationships to other domain entities |

## Service-to-Domain Mapping

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| photoalbum-java-app | Photo Gallery | Photo | Oracle database for persistent metadata and image BLOBs |
| oracle-db | Photo Gallery persistence | PHOTOS table | Consumed synchronously through the application repository; no separate domain API |

## Primary Workflows

### Workflow 1: Upload photos

1. An authenticated user submits one or more multipart files through the gallery page.
2. The controller delegates each file to `PhotoServiceImpl`.
3. The service checks the supplied MIME type against the configured image allowlist, enforces the per-file byte limit, rejects empty files, and inspects image dimensions when an ImageIO reader is available.
4. Images exceeding the 40-million-pixel threshold are rejected. The uploaded bytes and original filename are stored with a generated UUID-based record identifier in Oracle.
5. The controller returns each successful photo ID and display metadata, or a per-file error.

The configured per-request file count is 10, but the controller does not enforce that property before iterating through the supplied list. If dimension extraction fails or no ImageIO reader is found, the service continues without dimensions.

### Workflow 2: Browse and inspect photos

1. The browser requests the gallery or a detail page.
2. The controller requests records from the service, which queries Oracle through `PhotoRepository`.
3. The detail flow retrieves neighboring photo IDs based on upload timestamps. The browser requests image bytes by photo ID; the image controller returns the database BLOB.

### Workflow 3: Delete a photo

1. An authenticated user submits a delete request for a photo ID.
2. The service looks up the record; if found, it deletes that entity from Oracle.
3. The controller redirects to the gallery with a success or not-found message.

## Cross-Service Data Flows

There are no independently deployed application services or cross-service data aggregation flows. Browser requests terminate at the single Spring Boot application, and all persisted photo data is read from or written to Oracle by the repository. No downstream-service fallback or eventual consistency path was found.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant User as "Gallery User"
    participant Security as "Authentication Filter"
    participant Controller as "HomeController"
    participant Service as "PhotoService"
    participant Repository as "PhotoRepository"
    participant Database as "Oracle Database"
    User->>Security: Submit photo upload
    Security->>Security: Verify HTTP Basic credentials
    alt Credentials rejected
        Security-->>User: 401 Unauthorized
    else Authenticated
        Security->>Controller: Accept multipart request
        Controller->>Service: Validate and upload each file
        alt Type, size, or dimension rule rejects file
            Service-->>Controller: Failed upload result
            Controller-->>User: Display per-file error
        else File accepted
            Service->>Repository: Save Photo record
            Repository->>Database: Persist metadata and photo bytes
            Database-->>Repository: Saved record
            Repository-->>Service: Photo identifier
            Service-->>Controller: Upload success
            Controller-->>User: Display photo in gallery
        end
    end
```

## Business Rules & Decision Logic

- An upload is accepted only when its supplied MIME type is in the configured JPEG/PNG/GIF/WebP allowlist, its size is positive and no greater than 10 MiB, and any detected dimensions do not exceed 40 million pixels.
- Photo IDs are generated as UUID strings; stored filenames use a generated UUID plus the extension extracted from the original name. Photo bytes are stored in the database.
- Failed image reading returns an upload failure; dimension-reader errors are logged and the record may continue without dimensions.
- Browsing orders photos by upload timestamp; detail navigation queries earlier and later timestamps.
- Deletion requires authentication. There is no owner-level authorization model; the configured admin account controls state-changing operations.
- Upload batches are iterated in full by the controller despite a declared maximum-file-count setting; the server-side per-request count limit is not enforced in the observed code.
