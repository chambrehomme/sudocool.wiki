This document outlines the architecture for the Sudocool application, utilizing Kotlin Multiplatform, Compose Multiplatform, and a Ktor backend.

Architecture Diagram:
```mermaid
graph TD
    classDef android fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:white;
    classDef ios fill:#2196F3,stroke:#1976D2,stroke-width:2px,color:white;
    classDef shared fill:#FFD54F,stroke:#FFB300,stroke-width:2px,color:black;
    classDef core fill:#FFF59D,stroke:#FBC02D,stroke-width:2px,color:black;
    classDef backend fill:#42A5F5,stroke:#1E88E5,stroke-width:2px,color:white;
    classDef api fill:#E0E0E0,stroke:#9E9E9E,stroke-width:2px,color:black;
    classDef db fill:#FF9800,stroke:#F57C00,stroke-width:2px,color:white;

    subgraph Platforms ["Target Platforms"]
        direction LR
        AndroidApp["Android App"]:::android
        IOSApp["iOS App"]:::ios
    end

    subgraph SharedClient ["Client common code"]
        direction TB
        View["View:<br>Composables<br>Theming"]:::shared
        ViewModel["ViewModel:<br>Game state<br>Presentation logic"]:::shared
        Model["Model:<br>Use Cases<br>Repository<br>DB<br>API Client"]:::shared
        
        View -->|"sends intents/events"| ViewModel
        ViewModel -->|"exposes state"| View
        ViewModel -->|"fetches/updates"| Model
    end

    AndroidApp -->|"Bindings"| View
    IOSApp -->|"Native UI wrappers"| View

    Core["Core:<br>Models<br>Client-server shared business logic"]:::core
    
    Model -.->|"uses"| Core
    ViewModel -.->|"uses"| Core

    subgraph Backend ["Backend server"]
        direction LR
        WebServer["Ktor web server:<br>Endpoints<br>Routing"]:::backend
        Controllers["API controllers"]:::backend
        ServerLogic["Business Logic:<br/>Server-only logic<br>Shared 'core'"]:::backend

        WebServer --> Controllers
        Controllers --> ServerLogic
    end

    Model --> |"requests"|WebServer
    ServerLogic -.->|"uses"| Core
```