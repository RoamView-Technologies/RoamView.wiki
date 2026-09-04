# 5.6 ER Diagram

```mermaid
erDiagram
    organizations ||--o{ users : has
    organizations ||--o{ sites : owns
    organizations ||--o{ robots : owns
    sites ||--o{ sessions : hosts
    robots ||--o{ sessions : performs
    users ||--o{ sessions : operates
    sessions ||--o{ scans : contains
    sessions ||--o{ assets : produces
    sessions ||--o{ annotations : has
    sessions ||--o{ measurements : has
    sessions ||--o| reports : generates
    assets ||--o| tilesets : may_reference
    organizations {
        uuid id PK
        string name
        string slug
        timestamp created_at
    }
    users {
        uuid id PK
        uuid org_id FK
        string email
        string password_hash
        string role
        timestamp created_at
    }
    sites {
        uuid id PK
        uuid org_id FK
        string name
        string address
        geometry footprint
        timestamp created_at
    }
    robots {
        uuid id PK
        uuid org_id FK
        uuid site_id FK
        string name
        string serial_number
        string status
        int battery_pct
        timestamp last_seen_at
    }
    sessions {
        uuid id PK
        uuid site_id FK
        uuid robot_id FK
        uuid operator_id FK
        string mode
        string status
        timestamp started_at
        timestamp ended_at
    }
    scans {
        uuid id PK
        uuid session_id FK
        int sequence_number
        geometry pose
        timestamp captured_at
    }
    assets {
        uuid id PK
        uuid session_id FK
        string kind
        string storage_key
        string content_type
        bigint byte_size
        string checksum_sha256
        int lod_level
    }
    tilesets {
        uuid id PK
        uuid asset_id FK
        string root_tileset_key
        jsonb bounding_volume
        float geometric_error
        int max_lod_level
    }
    annotations {
        uuid id PK
        uuid session_id FK
        uuid author_id FK
        geometry position
        string label
        string severity
        text notes
        timestamp created_at
    }
    measurements {
        uuid id PK
        uuid session_id FK
        uuid author_id FK
        string type
        jsonb points
        float value_meters
        timestamp created_at
    }
    reports {
        uuid id PK
        uuid session_id FK
        uuid author_id FK
        string title
        string pdf_storage_key
        timestamp generated_at
    }
```
## 3D map storage
3D maps are not stored as PostgreSQL BLOBs.
Each session can produce mesh, 3D Tiles, video, and preview files. Postgres records those as `assets` rows (`kind` = mesh, tile, video, preview, or raw sensor data). `storage_key` points at the object in object storage. `tilesets` holds viewer metadata for a tile asset (`root_tileset_key`, bounding volume, LOD).
The API never returns map bytes from the database. It resolves the key, issues a short-lived signed URL, and the client streams from object storage / CDN.
Typical object keys:
```
org/{orgId}/site/{siteId}/session/{sessionId}/
  mesh/
  tiles/
  video/
  raw/
  preview/
```

## Notes
- PostgreSQL stores structured metadata. Large binaries (3D maps, video, tiles) are stored in object storage and referenced by key.

## Notation

Crow’s-foot marks show how many rows participate in a relationship.

| Symbol | Meaning |
|--------|---------|
| `\|\|` | Exactly one (required) |
| `○\|` | Zero or one (optional) |
| `○<` | Zero or more (optional many) |

**PK** is the primary key (unique id of a row). **FK** is a foreign key (points at another table’s PK).

