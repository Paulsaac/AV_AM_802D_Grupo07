# Base de datos

Estructura real de la base de datos de ACE en el servidor de Azure, obtenida el 2026-12-02 con la versión `79e9c67` desplegada. No contiene datos.

- [`esquema-mariadb.sql`](esquema-mariadb.sql): tablas, columnas, índices y claves foráneas (MariaDB 11.4).
- 23 tablas: 14 del dominio de ACE y 9 propias de Laravel (sesiones, caché, colas y tokens).
- El esquema se construye con 25 migraciones versionadas. Ninguna tabla se crea a mano.

## Modelo entidad-relación

Generado a partir del esquema. Solo incluye las tablas del dominio.

```mermaid
erDiagram
    local_changes {
        uuid id PK
        bigint screen_id FK
        bigint location_id FK
        varchar entity_type
        bigint entity_id
        longtext base
        longtext proposed
        datetime edited_at
        datetime received_at
        varchar status
        varchar reason
        varchar resolution
        bigint resolved_by FK
        datetime resolved_at
        timestamp created_at
        timestamp updated_at
    }
    location_user {
        bigint location_id FK
        bigint user_id FK
    }
    locations {
        bigint id PK
        varchar name
        varchar address
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        varchar local_access_salt
        varchar local_access_hash
    }
    media {
        bigint id PK
        bigint location_id FK
        varchar file_name
        varchar path
        enum type
        char checksum
        int duration_seconds
        int width
        int height
        bigint size_bytes
        bigint uploaded_by FK
        timestamp created_at
        timestamp updated_at
    }
    playlist_items {
        bigint id PK
        bigint playlist_id FK
        bigint media_id FK
        int position
        int display_duration_seconds
        timestamp created_at
        timestamp updated_at
    }
    playlists {
        bigint id PK
        bigint location_id FK
        varchar name
        char hash
        tinyint is_active
        timestamp created_at
        timestamp updated_at
    }
    schedule_weekdays {
        bigint schedule_id FK
        tinyint weekday
    }
    schedules {
        bigint id PK
        varchar name
        bigint playlist_id FK
        bigint sector_id FK
        bigint screen_id FK
        time start_time
        time end_time
        date start_date
        date end_date
        tinyint is_recurring
        enum status
        timestamp created_at
        timestamp updated_at
    }
    screen_error_receipts {
        bigint id PK
        bigint screen_id FK
        uuid error_id
        datetime received_at
    }
    screen_incidents {
        bigint id PK
        bigint screen_id FK
        enum type
        datetime opened_at
        datetime last_seen_at
        datetime resolved_at
        bigint resolved_by FK
        uuid last_error_id
        varchar code
        varchar message
        bigint media_id
        datetime occurred_at
        int occurrences
        varchar active_type
    }
    screen_pairings {
        bigint id PK
        uuid uuid
        char code
        char secret_hash
        bigint screen_id FK
        datetime expires_at
        datetime bound_at
        datetime claim_expires_at
        datetime claimed_at
        varchar created_ip
        timestamp created_at
        timestamp updated_at
    }
    screens {
        bigint id PK
        bigint sector_id FK
        uuid uuid
        varchar name
        enum sync_status
        longtext diagnostics
        timestamp last_heartbeat_at
        varchar local_ip
        varchar player_version
        varchar resolution
        tinyint is_active
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        longtext telemetry
        datetime telemetry_received_at
        datetime playback_healthy_since
    }
    sectors {
        bigint id PK
        bigint location_id FK
        varchar name
        varchar description
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    users {
        bigint id PK
        varchar name
        varchar email
        timestamp email_verified_at
        varchar password
        enum role
        tinyint is_active
        varchar remember_token
        timestamp created_at
        timestamp updated_at
        timestamp last_login_at
        timestamp previous_login_at
        timestamp publishing_guide_prompt_seen_at
    }
    locations ||--o{ local_changes : "location_id"
    users ||--o{ local_changes : "resolved_by"
    screens ||--o{ local_changes : "screen_id"
    locations ||--o{ location_user : "location_id"
    users ||--o{ location_user : "user_id"
    locations ||--o{ media : "location_id"
    users ||--o{ media : "uploaded_by"
    media ||--o{ playlist_items : "media_id"
    playlists ||--o{ playlist_items : "playlist_id"
    locations ||--o{ playlists : "location_id"
    schedules ||--o{ schedule_weekdays : "schedule_id"
    playlists ||--o{ schedules : "playlist_id"
    screens ||--o{ schedules : "screen_id"
    sectors ||--o{ schedules : "sector_id"
    screens ||--o{ screen_error_receipts : "screen_id"
    users ||--o{ screen_incidents : "resolved_by"
    screens ||--o{ screen_incidents : "screen_id"
    screens ||--o{ screen_pairings : "screen_id"
    sectors ||--o{ screens : "sector_id"
    locations ||--o{ sectors : "location_id"
```

## Migraciones aplicadas en el servidor

El lote indica en qué despliegue se aplicó cada migración: el 1 es la instalación inicial en Azure y los siguientes son actualizaciones posteriores.

| Migración | Lote |
| --- | --- |
| `0001_01_01_000000_create_users_table` | 1 |
| `0001_01_01_000001_create_cache_table` | 1 |
| `0001_01_01_000002_create_jobs_table` | 1 |
| `2026_09_29_163827_create_personal_access_tokens_table` | 1 |
| `2026_09_29_200000_create_locations_table` | 1 |
| `2026_09_29_200001_create_sectors_table` | 1 |
| `2026_09_29_200002_create_screens_table` | 1 |
| `2026_09_29_200003_create_media_table` | 1 |
| `2026_09_29_200004_create_playlists_table` | 1 |
| `2026_09_29_200005_create_playlist_items_table` | 1 |
| `2026_09_29_200006_create_schedules_table` | 1 |
| `2026_09_29_200007_create_schedule_weekdays_table` | 1 |
| `2026_09_29_200008_create_location_user_table` | 1 |
| `2026_09_30_120000_drop_is_active_from_locations_table` | 1 |
| `2026_10_02_110507_add_last_login_at_to_users_table` | 1 |
| `2026_10_04_034036_add_previous_login_at_to_users_table` | 1 |
| `2026_10_04_065545_add_diagnostics_to_screens_table` | 1 |
| `2026_10_05_120000_add_dimensions_to_media_table` | 1 |
| `2026_11_04_135652_add_local_access_credentials_to_locations_table` | 1 |
| `2026_11_04_143032_create_local_changes_table` | 1 |
| `2026_11_09_220000_add_screen_telemetry_and_incidents` | 1 |
| `2026_11_19_100000_add_name_to_schedules_table` | 1 |
| `2026_11_25_120000_create_screen_pairings_table` | 2 |
| `2026_11_29_120000_add_lookup_indexes_to_local_changes_and_media` | 3 |
| `2026_12_01_120000_add_publishing_guide_prompt_seen_at_to_users` | 4 |
