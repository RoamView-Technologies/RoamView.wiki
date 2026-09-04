# 5.7 Class Diagram

> Insert class diagram(s) — one for robot-side (ROS 2 nodes) and one for backend/web app, if they differ significantly.

Backend / web domain model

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
    }
    class Robot {
        +UUID id
        +String serialNumber
        +RobotStatus status
    }
    class Session {
        +UUID id
        +SessionMode mode
        +SessionStatus status
    }
    class Mesh {
        +UUID id
        +MeshVisibility visibility
        +int version
        +String objectStorageKey
    }
    class Annotation {
        +UUID id
        +String label
        +Severity severity
    }
    class Measurement {
        +UUID id
        +float valueMeters
    }
    class InspectionReport {
        +UUID id
        +String title
    }
    class ScheduledInspection {
        +UUID id
        +DateTime runAt
    }
    class InspectionJob {
        +UUID id
        +JobStatus status
    }

    Organization "1" --> "*" User : employs
    Organization "1" --> "*" Site : owns
    Organization "1" --> "*" Robot : owns
    User "1" --> "0..*" Session : operates
    Site "1" --> "*" Session : hosts
    Site "1" --> "0..1" Robot : assigned
    Robot "1" --> "*" Session : performs
    Session "1" --> "0..1" Mesh : produces
    Mesh "1" --> "0..*" Mesh : previousVersion
    Session "1" --> "*" Annotation : has
    Session "1" --> "*" Measurement : has
    Session "1" --> "0..1" InspectionReport : generates
    User "1" --> "*" Annotation : authors
    Site "1" --> "*" ScheduledInspection : schedules
    Robot "1" --> "*" ScheduledInspection : target
    ScheduledInspection "1" --> "0..1" InspectionJob : creates
    InspectionJob "1" --> "0..1" Session : resultsIn
    Mesh "1" --> "*" Annotation : annotatedOn