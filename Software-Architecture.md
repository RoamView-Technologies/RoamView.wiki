# 5.4 Software Architecture / System Overview

## High-Level Diagram
<img width="75%" height="50%" alt="image" src="https://github.com/user-attachments/assets/7eb96b63-8667-450b-a2c7-71c21ad2700c" />

## Components
- **Robot Software:** runs onboard (ROS 2 nodes, SLAM, Nav2)
- **Ingestion Service:** receives session data/video/map uploads from robot
- **Object Storage:** raw 3D maps, video, images
- **Processing Service:** turns raw scans into usable 3D tiles/reports
- **Web / Mobile Application:** client-facing teleoperation + dashboard

## Key Frameworks & Libraries
See [External Libraries](External-Libraries) for the full list (ROS 2, Nav2, SLAM framework, COLMAP, OpenMVS, Three.js, Cesium 3D Tiles, React, React Native, PostgreSQL, Node.js).

## Use Cases
The most up to date version of the use case diagrams [can be viewed here](https://online.visual-paradigm.com/share.jsp?id=333938323731352d3133). Please contact [@RealBJr](https://github.com/RealBJr) for editing access to this artifact.

## General User Operations
<img width="75%" height="40%" alt="image" src="https://github.com/user-attachments/assets/f9c01dff-45c7-4328-a595-ecc19c1e3bc4" />

## On-Site Admin Operations
<img width="75%" height="33.5%" alt="image" src="https://github.com/user-attachments/assets/0c668828-ef9a-4d8e-b7d4-6a3eb3beaf2a" />

## System Admin Operations
<img width="75%" height="35%" alt="image" src="https://github.com/user-attachments/assets/2a2f384a-730b-4598-91ca-216bcad7c63b" />

## Critical Use Cases
Limited to use cases the actors (User / On-Site Admin) directly interact with in the RoamView application layer; backend service internals (Processing Service, Ingestion Service) excluded. See [this diagram](https://online.visual-paradigm.com/share.jsp?id=333938323731352d3132) for more details. Specific requirement details are available in the [**Software Specification section**](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/wiki/Software-Specification).

**Diagrams:** GU = General User Operations &nbsp;|&nbsp; OA = On-Site Admin Operations &nbsp;|&nbsp; SA = System Admin<br>
**Actors:** User, On-Site Admin, Admin(System Admin)

| ID      | Diagram | Use Case                       | Actor(s)                           | Relationship | Related Use Case(s) | Related Card(s) |
| ------- | ------- | ------------------------------ | ---------------------------------- | ------------ | ------------------- | --------------- |
| UC-GU01 | GU      | Live Walkthrough               | User, On-Site Admin, System Admins | Include      | UC-GU08             | —               |
| UC-GU02 | GU      | Auth                           | User, On-Site Admin, System Admins | —            | —                   | —               |
| UC-GU03 | GU      | Load publicly available Meshes | User, On-Site Admin, System Admins | —            | —                   | —               |
| UC-GU04 | GU      | Load authorized private Meshes | User, On-Site Admin, System Admins | Extend       | UC-GU06             | —               |
| UC-GU05 | GU      | Load mesh scans history        | User, On-Site Admin, System Admins | Extend       | UC-GU07             | —               |
| UC-GU06 | GU      | Compare mesh version           | User, On-Site Admin, System Admins | —            | —                   | —               |
| UC-GU07 | GU      | Send Video Stream              | Robot                              | —            | —                   | —               |
| UC-GU08 | GU      | Send Video Recording           | Robot                              | —            | —                   | —               |
| UC-GU09 | GU      | Compare mesh version           | Robot                              | —            | —                   | —               |
| UC-GU10 | GU      | Send 3D mesh                   | Robot                              | —            | —                   | —               |
| UC-GU11 | GU      | Annotate Generated Mesh        | User, On-Site Admin, System Admins | Extend       | UC-GU03, UC-GU04    | —               |
| UC-OA01 | OA      | Schedule Inspections           | On-Site Admin                      | Include      | UC-OA02             | —               |
| UC-OA02 | OA      | Auth                           | On-Site Admin                      | —            | —                   | —               |
| UC-OA03 | OA      | Load Generated Meshes          | On-Site Admin                      | Include      | UC-OA04             | —               |
| UC-SA01 | SA      | Load Stats and Historical Data | System Admins                      | —            | —                   | —               |
| UC-SA02 | SA      | Privatize Meshes               | System Admins                      | —            | —                   | —               |
| UC-SA03 | SA      | Load Stats and Historical Data | Manage Accounts                    | —            | —                   | —               |
### Implementation Details
#### UC-GU01: Live Walkthrough
<img width="75%" height="45%" alt="image" src="https://github.com/user-attachments/assets/023a48d7-cc2f-490e-81d7-cbdc1dc3a76d" />

#### UC-GU03: Load publicly available meshes
<img width="75%" height="52.5%" alt="image" src="https://github.com/user-attachments/assets/a9b8b399-bf4f-4829-8c35-92fa6a0a2d85" />

#### UC-GU04: Load authorized private Meshes
<img width="75%" height="52.5%" alt="image" src="https://github.com/user-attachments/assets/409edcc5-6c93-43b0-902a-7b2d52e292bc" />

#### UC-GU08: Send Video Recording
<img width="75%" height="37.5%" alt="image" src="https://github.com/user-attachments/assets/2e965caf-fd74-4ed7-b857-b29269b17f47" />

#### UC-OA01: Schedule Inspections
<img width="75%" height="45%" alt="image" src="https://github.com/user-attachments/assets/bf9e24b4-f07d-498d-b6b4-9753c93a60d0" />

#### UC-OA03: Load Generated Meshes
<img width="75%" height="63%" alt="image" src="https://github.com/user-attachments/assets/fc0ce82d-dc01-43ac-97fa-bef86d841eb1" />

## Class Diagrams
### Backend / web domain model
```mermaid
classDiagram
    direction TB
    class Organization {
        +UUID id
        +String name
    }
    class User {
        +UUID id
        +String email
        +Role role
        +authenticate() bool
    }
    class Role {
        <<enumeration>>
        USER
        ON_SITE_ADMIN
    }
    class Site {
        +UUID id
        +String name
        +String address
    }
    class Robot {
        +UUID id
        +String serialNumber
        +RobotStatus status
        +isOnline() bool
    }
    class Session {
        +UUID id
        +SessionMode mode
        +SessionStatus status
        +String videoStorageKey
        +start() void
        +end() void
    }
    class SessionMode {
        <<enumeration>>
        AUTONOMOUS
        LIVE_WALKTHROUGH
    }
    class Mesh {
        +UUID id
        +MeshVisibility visibility
        +String objectStorageKey
        +String tilesetKey
        +int version
        +getSignedUrl() String
    }
    class Annotation {
        +UUID id
        +Geometry position
        +String label
        +Severity severity
    }
    class Measurement {
        +UUID id
        +float valueMeters
    }
    class InspectionReport {
        +UUID id
        +String pdfStorageKey
        +generate() void
    }
    class ScheduledInspection {
        +UUID id
        +DateTime runAt
        +createJob() InspectionJob
    }
    class InspectionJob {
        +UUID id
        +JobStatus status
        +store() void
        +notifyRobot() void
    }
    Organization "1" --> "*" User : employs
    Organization "1" --> "*" Site : owns
    Organization "1" --> "*" Robot : owns
    User "1" --> "0..*" Session : operates
    Site "1" --> "*" Session : hosts
    Site "1" --> "0..1" Robot : assigned
    Robot "1" --> "*" Session : performs
    Session "1" --> "0..1" Mesh : produces
    Mesh "0..1" --> "0..1" Mesh : previousVersion
    Mesh "1" --> "*" Annotation : has
    Mesh "1" --> "*" Measurement : has
    User "1" --> "*" Annotation : authors
    Session "1" --> "0..1" InspectionReport : generates
    Site "1" --> "*" ScheduledInspection : schedules
    Robot "1" --> "*" ScheduledInspection : target
    ScheduledInspection "1" --> "0..1" InspectionJob : creates
    InspectionJob "1" --> "0..1" Session : resultsIn
    User ..> Role : role
    Session ..> SessionMode : mode
```
## Domain Model
```mermaid
classDiagram
    direction TB

    class Organization {
        name
    }
    class User {
        email
        role
    }
    class Site {
        name
        address
    }
    class Robot {
        serialNumber
        status
    }
    class Session {
        mode
        status
        startedAt
        endedAt
    }
    class Mesh {
        <<3D Map>>
        visibility
        version
        objectStorageKey
    }
    class Annotation {
        label
        severity
        position
    }
    class Measurement {
        type
        valueMeters
    }
    class InspectionReport {
        title
        generatedAt
    }
    class ScheduledInspection {
        runAt
        status
    }
    class InspectionJob {
        status
    }

    Organization "1" --> "*" User : employs
    Organization "1" --> "*" Site : owns
    Organization "1" --> "*" Robot : owns
    User "1" --> "0..*" Session : operates
    Site "1" --> "*" Session : hosts
    Site "1" --> "0..1" Robot : assigned
    Robot "1" --> "*" Session : performs
    Session "1" --> "0..1" Mesh : produces
    Mesh "0..1" --> "0..1" Mesh : previousVersion
    Mesh "1" --> "*" Annotation : has
    Mesh "1" --> "*" Measurement : has
    User "1" --> "*" Annotation : authors
    User "1" --> "*" Measurement : authors
    Session "1" --> "0..1" InspectionReport : generates
    Site "1" --> "*" ScheduledInspection : schedules
    Robot "1" --> "*" ScheduledInspection : target
    ScheduledInspection "1" --> "0..1" InspectionJob : creates
    InspectionJob "1" --> "0..1" Session : resultsIn
```

### Core entities

**Organization** — Tenant that owns users, sites, and robots.
**User** — Signs in to RoamView. Role is User or On-Site Admin.
**Site** — Physical location. At most one robot is assigned to a site.
**Robot** — On-site unit. Runs an autonomous inspection or a live walkthrough.
**Session** — One walkthrough. Mode is autonomous or live walkthrough. Status moves from recording through processing to ready.
**Mesh** — 3D map from a session. Public or private. `previousVersion` links maps for compare-mesh-version. File bytes are in object storage; this entity holds the key.
**Annotation / Measurement** — Pins and distances on a generated mesh.
**Inspection report** — Summary of a session. PDF is in object storage.
**Scheduled inspection / Inspection job** — On-site admin books a run; that creates a job; the robot is notified; a completed job becomes a session.

## ER-Diagram
```mermaid
erDiagram
    direction TB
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
        string video_storage_key
        timestamp started_at
        timestamp ended_at
    }
    meshes {
        uuid id PK
        uuid session_id FK
        uuid previous_mesh_id FK
        string visibility
        int version
        string object_storage_key
        string tileset_key
        string preview_key
        timestamp created_at
    }
    annotations {
        uuid id PK
        uuid mesh_id FK
        uuid author_id FK
        geometry position
        string label
        string severity
        text notes
        timestamp created_at
    }
    measurements {
        uuid id PK
        uuid mesh_id FK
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
    scheduled_inspections {
        uuid id PK
        uuid site_id FK
        uuid robot_id FK
        timestamp run_at
        string status
    }
    inspection_jobs {
        uuid id PK
        uuid schedule_id FK
        uuid session_id FK
        string status
    }
    organizations ||--o{ users : has
    organizations ||--o{ sites : owns
    organizations ||--o{ robots : owns
    sites ||--o| robots : assigned
    users ||--o{ sessions : operates
    sites ||--o{ sessions : hosts
    robots ||--o{ sessions : performs
    sessions ||--o| meshes : produces
    sessions ||--o| reports : generates
    meshes |o--o| meshes : previous_version
    meshes ||--o{ annotations : has
    meshes ||--o{ measurements : has
    users ||--o{ annotations : authors
    users ||--o{ measurements : authors
    sites ||--o{ scheduled_inspections : schedules
    robots ||--o{ scheduled_inspections : target
    scheduled_inspections ||--o| inspection_jobs : creates
    inspection_jobs ||--o| sessions : results_in
```
### 3D map storage
3D maps are not stored as PostgreSQL BLOBs. `meshes.object_storage_key` and `meshes.tileset_key` point at object storage. The same pattern applies to `sessions.video_storage_key` and `reports.pdf_storage_key`. The API returns a signed URL; the client streams bytes from object storage / CDN.

### Notes
- PostgreSQL stores structured metadata. Large binaries (3D maps, video, tiles) are stored in object storage and referenced by key.

### Notation
Crow’s-foot marks show how many rows participate in a relationship.

| Symbol | Meaning                      |
| ------ | ---------------------------- |
| `\|\|` | Exactly one (required)       |
| `○\|`  | Zero or one (optional)       |
| `○<`   | Zero or more (optional many) |

**PK** is the primary key (unique id of a row). **FK** is a foreign key (points at another table’s PK).