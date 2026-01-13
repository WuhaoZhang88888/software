# Architecture Document

## Table of Contents

1. [Introduction](#1-introduction)
2. [Context Diagram](#2-context-diagram)
3. [Architectural Drivers](#3-architectural-drivers)
   - [User Story Priorities](#user-story-priorities)
   - [Quality Attribute Scenario Priorities](#quality-attribute-scenario-priorities)
   - [Architectural Constraints](#architectural-constraints-priorities)
4. [Views of the module viewtype](#4-views-of-the-module-viewtype)
   - [Decomposition View](#decomposition-view)
   - [Other Module Views](#other-module-views)
5. [Views of the component-and-connector viewtype](#5-views-of-the-component-and-connector-viewtype)
   - [Component-and-Connector View](#component-and-connector-view)
   - [Other component-and-connector views](#other-component-and-connector-views)
6. [Views of the allocation viewtype](views-of-the-allocation-viewtypee)
   - [Deployment view](#deployment-view)
   - [Work Assignemnt view](#work-assignment-view)
   - [Install view](#install-view)
7. [Sequence Diagrams](#7-sequence-diagrams)
   - [High Priority User Stories](#high-priority-user-stories)
   - [High Priority Quality Attribute Scenarios](#high-priority-quality-attribute-scenarios)
8. [Interfaces](#8-interfaces)
9. [Design Decisions](#9-design-decisions)

## 1. Introduction

This document provides a comprehensive architectural description of the Google Drive system, a cloud-based file storage and synchronization service. It serves as a blueprint for the platform's design and evolution. The document emphasizes the primary architectural drivers: user stories, quality attribute scenarios, and architectural constraints. In addition to these drivers, the document incorporates structures through module, component-and-connector (C&C) and allocation viewtypes views to illustrate the code organization, runtime behavior and physical environment of the system. These drivers and views work in tandem to represent the complete architecture of the project.

## 2. Context Diagram

The context diagram illustrates the boundaries of the Google Drive system and its interactions with external actors, defining the system's scope without detailing internal workings.

```mermaid
graph TD
    subgraph "Case Study System"
        System[Google Drive System]
    end

    User[Registered User]
    Storage[Cloud Storage Provider-S3]
    PushService[Push Notification Service-APN/FCM]

    User <-->|Upload, download and manage files| System
    System <-->|Store and retrieve data| Storage
    System -->|Send push notifications| PushService
```

### External Actors

| Actor | Description |
|-------|-------------|
| **Registered User** | Individuals who interact with the system via web browsers or mobile applications to upload, download, and manage files. They expect cross-device synchronization and real-time notifications. |
| **Cloud Storage Provider** | Entity responsible for the physical persistence of data. |
| **Push Notification Service** | Third-party services (such as Apple Push Notification service for IOS or Firebase Cloud Messaging for Android) used to deliver real-time alerts to mobile devices. |

## 3. Architectural Drivers

### User Story Priorities

| ID | User Story Name | Feature ID | Priority |
|----|----------------|------------|----------|
| US-1.1 | File Upload | 1.1 | **P1** |
| US-1.2 | File Download | 1.2 | **P1** |
| US-1.3 | File Revision History | 1.3 | **P2** |
| US-2.1 | Cross-Device Synchronization | 2.1 | **P1** |
| US-2.2 | Real-time File Notifications | 2.2 | **P2** |
| US-2.3 | Collaborative File Sharing | 2.3 | **P1** |

### Quality Attribute Scenario Priorities

| ID | Scenario Name | Business Priority | Technical Priority |
|----|---------------|-------------------|-------------------|
| QAS-001 | Availability: System crash | **P1** | **P3** |
| QAS-002 | Availability: Storage failure | **P1** | **P3** |
| QAS-003 | Availability: Notification service failure | **P3** | **P3** |
| QAS-004 | Performance: Normal Upload | **P1** | **P1** |
| QAS-005 | Performance: Peak Upload | **P2** | **P2** |
| QAS-007 | Performance: Normal Download | **P1** | **P1** |
| QAS-008 | Performance: Peak Download | **P2** | **P2** |
| QAS-010 | Performance: Normal Notification | **P2** | **P3** |
| QAS-011 | Modifiability: Capacity Handling | **P2** | **P1** |
| QAS-013 | Modifiability: Cost Reduction | **P2** | **P2** |
| QAS-014 | Security: Content Integrity | **P1** | **P1** |
| QAS-015 | Security: Content Confidentiality | **P1** | **P1** |
| QAS-016 | Security: Traffic and Storage Protection | **P1** | **P1** |

### Architectural Constraints Priorities

| ID | Constraint | Priority |
|----|------------|----------|
| C-1 | Storage and Capacity Boundaries | High |
| C-2 | Security and Data Policies | High |
| C-3 | Interface and Operational Constraints | High |

## 4. Views of the module viewtype

### Decomposition View

```mermaid
graph TD
    System[Google Drive System]
    
    System --> ClientApp[Client App Module]
    System --> APIModule[API Module]
    System --> MetadataModule[Metadata Database Module]
    System --> NotifSvc[Notification Service Module]
    System --> Infra[Infrastructure Module]
    
    ClientApp --> MobileAndroid[Android App Module]
    ClientApp --> MobileIOS[IOS App Module]
    ClientApp --> WebApp[Web App Module]
    ClientApp --> Auth[Authentication Module]
    ClientApp --> NotifListener[Notification Listener Module]
    
    APIModule --> Block[Block Server Module]
    APIModule --> API[API Server Module]

    API --> ValidMod[Validation Module]
    API --> Conflict[Conflict Manager Module]
    API --> APIMan[API Manager Module]
    API --> Sync[Sync Coordinator Module]   
    
    Block --> BlockMod[Block Module]
    Block --> EncryptMod[Encryption Module]
    Block --> ComprMod[Compression Module]

    MetadataModule --> Schema[Schema Module]
    MetadataModule --> QuotaMgr[Quota Manager]
    MetadataModule --> AuthLogic[Authorization Module]
    MetadataModule --> Access[Database Access Module]
    MetadataModule --> Version[Version Controller Module]
    MetadataModule --> Device[Device Registry Module]
    MetadataModule --> Sharding[Sharding Manager Module]

    Infra --> LoadBalancer[Load Balancer Module]
    Infra --> Broker[Message Broker Module]
    Infra --> Queue[Offline Queue Store Module]
    Infra --> Cache[Metadata Cache Module]

    NotifSvc --> Dispatcher[Notification Dispatcher Module]
    NotifSvc --> SubMgr[Subscription Manager Module]
    NotifSvc --> LPHandler[Long Polling Handler Module]
    NotifSvc --> OfflineMgr[Offline Queue Manager Module]
```

#### Modules Responsibilities

| Module | Responsibilities |
| :--- | :--- |
| **Google Drive System** | Top-level system; orchestrates high-level interactions between clients, backend logic, and data persistence. |
| **Client App Module** | Parent module for user-facing applications; manages local device file access and platform-specific UI logic. |
| **Android App Module** | Handles native Android interactions, file picking, and mobile-specific UI presentation. |
| **IOS App Module** | Handles native iOS interactions, file picking, and mobile-specific UI presentation. |
| **Web App Module** | Manages browser-based interactions, including drag-and-drop interfaces and web-specific API communication. |
| **Authentication Module** | Centralizes identity verification; manages user credentials, login logic, and session token validation. |
| **API Module** | Parent module for backend services; serves as the coordination point for request handling and block processing. |
| **API Server Module** | Processes metadata requests, manages user profiles, and maintains the state/coordination for resumable uploads. |
| **Validation Module** | Responsible for content integrity; generates checksums during upload and verifies them during download to detect tampering. |
| **API Manager Module** | Processes metadata requests, manages user profiles, and maintains the state and coordination required for resumable uploads. |
| **Sync Coordinator Module** | Orchestrates the synchronization of devices after file changes by using the database to calculate missing updates for specific client instances. |
| **Conflict Manager Module** | Contains the logic to detect version mismatches between client and server during a modification attempt and triggers the client-side resolution flow. |
| **Block Server Module** | Manages the pipeline for file chunking, security, and optimization. |
| **Block Module** | Handles splitting files into 4 MB blocks, managing block-level and storage operations. |
| **Encryption Module** | Implements data-at-rest confidentiality; encrypts blocks/files before storage and decrypts them during retrieval. |
| **Compression Module** | Reduces block size before storage to optimize capacity utilization and transmission speed. |
| **Load Balancer Module** | Distributes incoming traffic across multiple API and Block server instances to ensure horizontal scalability. |
| **Metadata Database Module** | Parent module for all data persistence logic; ensures consistency for file hierarchies and system state. |
| **Schema Module** | Defines the relational database structure. |
| **Quota Manager** | Enforces the 10 GB per-user storage limit; tracks current usage and authorizes or denies uploads based on capacity. |
| **Authorization Module** | Manages resource-level access control; verifies if a specific User ID has permission to access a File or Workspace. |
| **Database Access Module** | Provides an abstraction layer for database operations, encapsulating query logic and connection management. |
| **Version Controller Module** | Generates and manages incremental versions for every file entry to ensure a sequential and accurate file history. |
| **Device Registry Module** | Manages user device states and tracking to coordinate synchronization across a user's ecosystem of registered devices. |
| **Notification Listener** | Submodule in the client app responsible for establishing, maintaining, and renewing the long-polling notification channel. |
| **Notification Service** | High-level module responsible for managing and delivering real-time alerts to clients. |
| **Notification Dispatcher** | The active component that subscribes to the message broker, receives mutation events, and orchestrates delivery to online or offline users. |
| **Subscription Manager** | Maps authenticated users to their active long-polling connection instances and maintains presence state. |
| **Long Polling Handler** | Manages the technical lifecycle of held HTTPS connections, sending a response when the Dispatcher provides an alert or a timeout is reached. |
| **Offline Queue Manager** | Logic for enqueuing missed alerts into the persistent store when a client is unreachable and dequeuing them upon reconnection. |
| **Sharding Manager** | Implements consistent hashing to distribute user metadata across multiple physical database instances to handle 10M DAU and 500 PB of data. |
| **Infrastructure Module** | Centralizes shared technical components like the message broker and offline queue store. |
| **Metadata Cache Module** | Fast storage to offload the database and provide fast access to frequently used metadata. |
| **Message Broker** | Used for internal asynchronous event routing between the API and Notification modules in a Pub/Sub pattern. |
| **Offline Queue Store** | Physical persistence layer for storing pending notifications for users who are currently disconnected. |

### Other Module Views

### Uses View

```mermaid
graph TD
    %% Clients
    App[App Modules]

    %% Logic & Services
    Block_S[Block Server Module]
    Block_M[Block Module]
    Auth[Authentication Module]
    AuthL[Authorization Module]
    Quota[Quota Manager]
    Valid[Validation Module]
    Encrypt[Encryption Module]
    Compr[Compression Module]
    Sync[Sync Coordinator Module]
    Conflict[Conflict Manager Module]
    APIMan[API Manager Module]
    NotifLst[Notification Listener Module]
    NotifDisp[Notification Dispatcher Module]
    SubMgr[Subscription Manager Module]
    LPHandler[Long Polling Handler Module]
    OffMgr[Offline Queue Manager Module]
    Sharding[Sharding Manager Module]

    %% Data Layer
    DBA[Database Access Module]
    Schema[Schema Module]
    Version[Version Controller Module]
    Device[Device Registry Module]

    %% New Data & Infrastructure
    DB[Metadata Database Module]
    Broker[Message Broker Module]
    QueueStore[Offline Queue Store Module]
    Cache[Metadata Cache Module]

    %% --- Uses Relationships (Static Dependencies) ---

    App --> Auth
    App --> APIMan
    App --> Block_S
    App --> NotifLst

    APIMan --> AuthL
    APIMan --> Valid
    APIMan --> Quota
    APIMan --> Sync
    APIMan --> Broker
    
    Sync --> Conflict
    Sync --> Device
    Sync --> Version
    
    Block_S --> Encrypt
    Block_S --> Compr
    Block_S --> Block_M

    NotifDisp --> Broker
    NotifDisp --> SubMgr & LPHandler & OffMgr
    OffMgr --> QueueStore

    APIMan & Block_M & Quota & AuthL & Valid & Conflict & Device & Version --> Cache
    Cache --> DB
    DB --> DBA

    DBA --> Schema & Sharding
```

#### Modules Responsibilities

| Module | Uses | Rationale for Dependency |
| :--- | :--- | :--- |
| **App Modules** | **Authentication Module** | To handle user login, credential management. |
| **App Modules** | **API Manager Module** | To perform metadata operations such as browsing folders and managing user profiles. |
| **App Modules** | **Block Server Module** | To perform data transfers by sending or receiving files. |
| **App Modules** | **Notification Listener Module** | To maintain a persistent channel for receiving real-time file alerts. |
| **API Manager Module** | **Authorization Module** | To verify that the authenticated user has the necessary permissions to perform the requested metadata action or access shared workspaces. |
| **API Manager Module** | **Validation Module** | To trigger integrity checks and verify checksums during file metadata updates or retrieval. |
| **API Manager Module** | **Quota Manager Module** | To verify available storage space on the client side before initiating large file transfers. |
| **API Manager Module** | **Sync Coordinator Module** | To initiate the synchronization process once a metadata change has been successfully done. |
| **API Manager Module** | **Message Broker Module** | To publish events asynchronously after a successful metadata update is persisted. |
| **Sync Coordinator Module** | **Conflict Manager Module** | To invoke version comparison logic and determine if a client-side resolution flow is required. |
| **Sync Coordinator Module** | **Device Registry Module** | To calculate which metadata updates a specific device is missing based on its last known state. |
| **Sync Coordinator Module** | **Version Controller Module** | To identify the specific file versions required to bring a device up to the current state. |
| **Block Server Module** | **Encryption Module** | To ensure all file blocks are encrypted before storage to maintain content confidentiality. |
| **Block Server Module** | **Compression Module** | To reduce the size of encrypted blocks, optimizing bandwidth and storage capacity. |
| **Block Server Module** | **Block Module** | To utilize the core logic for splitting files into chunks and managing individual block transfers. |
| **Notification Dispatcher Module** | **Subscription Manager Module** | To retrieve active connection status and routing information for a target user. |
| **Notification Dispatcher Module** | **Long Polling Handler Module** | To trigger a data push to a client currently maintaining an active "hanging" HTTPS request. |
| **Notification Dispatcher Module** | **Offline Queue Manager Module** | To delegate notification storage if the target user/device is currently unreachable. |
| **Offline Queue Manager Module** | **Offline Queue Store Module** | To physically persist pending notifications in a reliable data store for later retrieval. |
| **API Manager Module / Block Module / Authorization Module / Validation Module / Conflict Manager / Device Registry / Version Controller** | **Metadata Cache Module Module** | To perform high-speed lookups of "hot" metadata. |
| **Metadata Cache Module** | **Metadata Database Module** | To retrieve metadata from the persistent store during a cache miss or to invalidate entries during a write. |
| **Metadata Database Module** | **Database Access Module** | To perform coordinated read/write operations on the underlying data storage. |
| **Database Access Module** | **Schema Module** | To map logical data requests to the specific relational tables and attributes defined in the database schema. |
| **Database Access Module** | **Sharding Manager Module** | To determine which physical database instance holds a specific user's metadata based on consistent hashing. |

### Data Model View

```mermaid
erDiagram
    USER ||--|| QUOTA_MANAGEMENT : "has"
    USER ||--o{ WORKSPACE : "accesses"
    WORKSPACE ||--o{ FILE : "contains"
    FILE ||--o{ FILE_VERSION : "has history"
    FILE_VERSION ||--o{ BLOCK : "is split into"
    FILE_VERSION ||--o{ DEVICE : "is into"
    USER ||--o{ DEVICE : "registers"

    USER {
        uuid user_id PK
        string username
        string hashed_password
        datetime created_at
    }

    DEVICE {
        uuid device_id PK
        uuid user_id FK
        bigint push_id
        datetime last_logged_in_at
    }

    QUOTA_MANAGEMENT {
        uuid user_id PK, FK
        bigint current_used
        bigint max_limit
    }

    WORKSPACE {
        uuid workspace_id PK
        uuid user_id FK
        boolean is_shared
        datetime created_at
    }

    FILE {
        uuid file_id PK
        uuid workspace_id FK
        uuid version_id FK
        string file_name
        bigint file_size
        string relative_path
        boolean is_directory
        string checksum
        datetime last_modified
        datetime created_at
    }

    BLOCK {
        uuid block_id PK
        uuid file_id FK
        int index_number
        string block_checksum
        int size
    }

    FILE_VERSION {
        uuid version_id PK
        uuid file_id FK
        uuid device_id FK
        int version_number
        datetime last_modified
    }
```

#### Modules Responsibilities

| Table | Responsibilities |
| :--- | :--- |
| **USER** | Acts as the primary identity record; stores unique identifiers, credentials and timestamps for account creation. |
| **DEVICE** | Tracks registered client instances (computer, smartphone, tablet) and their last login status to coordinate synchronization events across a user's ecosystem. |
| **QUOTA_MANAGEMENT** | Tracks storage consumption per user to validate upload requests. |
| **WORKSPACE** | Defines the logical container for files and directories; manages the file state to facilitate collaborative sharing between multiple users. |
| **FILE** | Manages the metadata for logical files and directories, including naming, hierarchy (path), and the checksum for end-to-end integrity. |
| **FILE_VERSION** | Stores immutable historical records of file states, tracking which version was created by which device to support revision history and recovery. |
| **BLOCK** | Tracks individual 4 MB file chunks, it stores the sequence (`index_number`) and block-level checksums for granular integrity verification. |

## 5. Views of the component-and-connector viewtype

### Component-and-connector view

```mermaid
graph LR
    %% Components
    subgraph User_Device [User Device]
        ClientA[Client IOS App Instance]
        ClientB[Client Android App Instance]
        ClientC[Client Web App Instance]
    end

    subgraph Backend_Cloud [Google Drive System]
        LB[Load Balancer]
        API[API Server Instance]
        BS[Block Server Instance]
        NS[Notification Service Instance]
        Cache[Metadata Cache Instance]
        Broker[Message Broker - Pub/Sub]
        DB[(Metadata DB Cluster - Sharded)]
        OBQ[Offline Backup Queue]
    end

    subgraph External [External Service]
        StorageS3[S3 Standard]
        StorageGlacier[S3 Glacier]
    end

    %% Connectors (Runtime Interactions)
    ClientA --- |"HTTPS (SSL)"| LB
    ClientB --- |"HTTPS (SSL)"| LB
    ClientC --- |"HTTPS (SSL)"| LB
    
    %% Long Polling Connection
    LB --- |"Long Polling"| NS
    NS --- |"Enqueue/Dequeue"| OBQ

    LB --- |"REST/JSON"| API
    LB --- |"Binary Stream"| BS
    
    %% Cache and DB interaction
    API --- |"Cache Lookup"| Cache
    BS --- |"Cache Lookup"| Cache
    Cache --- |"DB Sync"| DB
    
    %% Event Routing
    API --- |"Publish Event"| Broker
    Broker --- |"Subscribe Event"| NS
        
    %% Tiered Storage
    BS --- |"Proprietary API"| StorageS3
    StorageS3 -.- |"Lifecycle Policy"| StorageGlacier
```

#### Component-and-connector Responsibilities

| Component-and-Connector | Responsibilities | Architectural Style |
|-------------------------|------------------|---------------------|
| **Client Instance** | - Initiates file requests and authentication sessions. <br> - Maintains a long-polling connection with the Notification Service to receive real-time updates. | Client-Server (Client) |
| **Load Balancer** | - Serves as the single entry point to distribute traffic across server clusters. <br> - Handles TLS termination to offload encryption tasks from backend nodes. | Load Balancer Pattern |
| **API Server** | - Manages stateless logic including user authentication, validation and quota verification. <br> - Coordinates metadata updates and triggers mutation events to the Message Broker for notification distribution. | Client-Server (Server) |
| **Block Server** | - Processes data streams by performing block-level chunking, encryption and compression. <br> - Manages persistence of chunks to the cloud storage provider. | Pipe-and-Filter (Asynchronous) |
| **Notification Service Instance** | - Manages long-polling connections with client devices. <br> - Consumes events from the Message Broker and dispatches them to active or offline users. | Client-Server (Server) / Publisher-Subscriber |
| **Offline Backup Queue** | - Acts as a buffer. <br> - Stores notification metadata for users/devices that are currently offline. | Messaging Queue |
| **Metadata Cache Instance** | - Stores metadata in-memory to offload the primary DB cluster. <br> - Implements cache invalidation logic to ensure consistency with the sharded database. | |
| **Message Broker** | - Serves as an asynchronous internal connection carrying mutation events from API servers to the Notification Service. | Publisher-Subscriber |
| **Metadata DB Cluster** | - Provides persistent, sharded, ACID-compliant storage. <br> - Uses Master-Slave replication per shard to ensure strong consistency and read scalability. | |
| **S3 Standard / Glacier** | - Stores physical blocks as durable, highly-available objects. <br> - Uses lifecycle policies to move infrequently accessed data to cold storage. <br> - Triggers callbacks to signal successful persistence of file data. | |
| **HTTPS/TLS Connector** | - Provides an encrypted communication pipe for all client-to-system traffic. <br> - Enforces TLS to ensure traffic protection in transit (QAS-016). | Secure Pipe |
| **Long Polling Connector** | - A specialized connector that holds an HTTPS response open until a file mutation occurs or a timeout is reached. <br> - Facilitates server-initiated updates over standard web protocols. | Asynchronous Request-Response |

### Other component-and-connector views

### Pipe-and-filter view

```mermaid
graph LR
    %% Data Source
    In((Client Data Stream)) --> F0

    subgraph BS_Pipeline [Block Pipeline]
        F0[Block Filter]
        F1[Encryption Filter]
        F2[Compression Filter]
        
        %% Pipe
        F0 ==>|Chunk| F1
        F1 ==>|Ciphertext| F2
    end

    %% Data Sink
    F2 --> Out((Cloud Storage))
```

#### Pipe-and-filter Responsibilities

| Filter | Responsibilities |
| :--- | :--- |
| **Block Filter** | Acts as the ingestion point for the data stream; responsible for chunking the incoming file into 4 MB pieces and managing the sequencing of blocks. |
| **Encryption Filter** | Implements content confidentiality by applying encryption to each block chunk before it is further processed. |
| **Compression Filter** | Optimizes storage and transmission by reducing the size of encrypted blocks before they are sent to external cloud storage. |

## 6. Views of the allocation viewtype

### Deployment view

#### Deployment

| Software Element | Required | Environmental element | Provided |
|------------------|----------|-----------------------|----------|
|-                | -         | -                     | -        |

### Work Assignment view

#### Work Assignment

| Software Element | Required | Environmental element | Provided |
|------------------|----------|-----------------------|----------|
|-                | -         | -                     | -        |

### Install view


#### Install

| Software Element | Required | Environmental element | Provided |
|------------------|----------|-----------------------|----------|
|-                | -         | -                     | -        |

## 7. Sequence Diagrams

### High Priority User Stories

#### US-001

#### US-002


## 8. Interfaces

| Interface | Method/Endpoint | Description |
| :--- | :--- | :--- |
| **User Interface (UI)** | `Visual / Interaction` | The interactive layer for Web and Mobile apps where users select files, view directories, resolve sync conflicts and manage their storage. |
| **Auth Interface** | `POST /auth/login` | Validates user credentials. |
| **API Interface** | `POST /files/upload?type=simple` | Endpoint for small files that can be uploaded in a single HTTP. |
| **API Interface** | `POST /files/upload?type=resumable` | Initiates the session for large files, allows the client to send data in multiple blocks. |
| **API Interface** | `GET /files/download/{path}` | Retrieves the file's logical metadata and content. |
| **API Interface** | `GET /files/list_revisions` | Retrieve the version history for a specific file. |
| **Metadata DB Interface** | `SQL Queries` | Internal interface used to access the database. |
| **Permission/Quota API** | `Internal Methods` | Private service calls used to verify authorization status and available storage capacity (10 GB limit). |

## 9. Design Decisions

| Driver | Decision | Rationale | Alternatives and trade-off |
|:---|:---|:---|:---|
| **US-1.1, C-1, QAS-004** | **Block-based Architecture** | Supports processing of blocks instead of files to improve throughput. ||
| **QAS-014, QAS-015, QAS-016, C-2** | **Integrity/Confidentiality** | Centralizing authentication, encryption and validation ensures consistent security across all platforms (iOS, Android, Web). ||
| **QAS-004, QAS-007** | **Load Balancer** | Scaling servers and splitting the entry load enhances throughput, as well as splitting the treatment in two servers, block server and API server. | **Direct Client-to-Server**: Leads to a single point of failure and poor performance. |
| **US-2.1, US-1.3, C-3** | **First-to-Process Wins** | Uses incremental version IDs to detect collisions; the first update to reach the server is accepted. | **Passimistic Lock**: Block file when it is being modified by another allowed user. Goes against availability. |
| **US-2.3** | **Workspace-based Sharing** | Decouples file possession from user accounts via logical workspaces, allowing granular "Read/Write" permission management. ||
| **C-3, QAS-005** | **Delta Sync** | Only synchronizes modified chunks to minimize network traffic and storage waste. | **Full File Sync**: Simpler implementation but wastes significant bandwidth and slows performance for large files. |
| **US-2.2, QAS-003** | **Publisher-Subscriber Pattern** | Decouples API servers from the notification service to prevent real-time alert overhead from impacting core file operations. ||
| **US-2.2, QAS-010** | **Long Polling** | Suited for one-way communication; handles infrequent updates efficiently over standard HTTPS/TLS. | **WebSockets**: Bi-directional and low latency, over-engineering in this case. |
| **US-2.2, QAS-011** | **Offline Backup Queue** | Ensure notifications are delivered even if a user is temporarily disconnected. ||
| **US-1.1, US-1.2, C-2** | **Relational Metadata DB** | Using a relational database with ACID properties ensures that file metadata is consistent across all user devices simultaneously. |  |
| **QAS-011, C-1** | **Metadata Database Sharding** | Necessary to distribute the metadata load across multiple physical instances to avoid bottlenecks. | **Vertical Scaling**: Easier to manage but has a physical ceiling. |
| **QAS-005, QAS-008** | **Metadata Cache & Read Slaves** | Offloads the primary database from peak read traffic through in-memory storage and distributed replication. | **Direct DB Access**: Avoids cache management complexity but risks total system failure during traffic surges. |
| **QAS-013** | **S3 Glacier** | Utilizes lifecycle policies to move inactive data to cheaper storage, meeting the 50% cost reduction goal. | **Block-Level De-duplication**: Increased metadata complexity. |
