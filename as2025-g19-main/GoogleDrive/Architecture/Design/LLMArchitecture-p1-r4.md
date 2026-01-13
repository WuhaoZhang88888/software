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

This document describes the final architecture for the Google Drive system. Following the completion of Round 4, the architecture has been hardened to ensure 99.99% availability and resilience against component failures, storage outages, and network instability. It integrates core file management, real-time synchronization, and high-availability infrastructure.
## 2. Context Diagram

The context diagram illustrates the boundaries of the Google Drive system and its interactions with external actors, defining the system's scope without detailing internal workings.

```mermaid
graph TD
    subgraph "Case Study System"
        System[Google Drive System]
    end

    User[Registered User]
    Storage[Cloud Storage Provider- S3]
    PushService[Push Notification Service-APN/FCM]

    User <-->|Uploads, downloads and manages files| System
    System <-->|Stores and retrieves data| Storage
    System -->|Sends mobile push notifications| PushService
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

    LoadBalancer --> HealthCheck[Health Check Submodule]
    LoadBalancer --> FailoverLogic[Failover Logic Submodule]

    Access --> MasterSlavePromoter[Failover Manager]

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
| **API Manager Module** | Refined to ensure statelessness, allowing for task redistribution if an instance crashes. |
| **Sync Coordinator Module** | Orchestrates the synchronization of devices after file changes by using the database to calculate missing updates for specific client instances. |
| **Conflict Manager Module** | Contains the logic to detect version mismatches between client and server during a modification attempt and triggers the client-side resolution flow. |
| **Block Server Module** | Manages the pipeline for file chunking, security, and optimization. |
| **Block Module** | Handles splitting files into 4 MB blocks, managing block-level and storage operations. |
| **Encryption Module** | Implements data-at-rest confidentiality; encrypts blocks/files before storage and decrypts them during retrieval. |
| **Compression Module** | Reduces block size before storage to optimize capacity utilization and transmission speed. |
| **Load Balancer Module** | Refined to include health checks and secondary failover logic to maintain 99.99% availability. |
| **Metadata Database Module** | Parent module for all data persistence logic; ensures consistency for file hierarchies and system state. |
| **Schema Module** | Defines the relational database structure. |
| **Quota Manager** | Enforces the 10 GB per-user storage limit; tracks current usage and authorizes or denies uploads based on capacity. |
| **Authorization Module** | Manages resource-level access control; verifies if a specific User ID has permission to access a File or Workspace. |
| **Database Access Module** | Refined with Master-Slave failover logic to ensure strong consistency during outages. |
| **Version Controller Module** | Generates and manages incremental versions for every file entry to ensure a sequential and accurate file history. |
| **Device Registry Module** | Manages user device states and tracking to coordinate synchronization across a user's ecosystem of registered devices. |
| **Notification Listener** | Submodule in the client app responsible for establishing, maintaining, and renewing the long-polling notification channel. |
| **Notification Service** | Refined to manage mass client reconnections following service failure. |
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
    User -->|HTTPS| LB_P[Primary Load Balancer]
    LB_P <-->|Heartbeat| LB_S[Secondary Load Balancer]
    
    LB_P -->|Health Check| API_A[API Server A]
    LB_P -->|Health Check| API_B[API Server B]
    
    API_A --> DB_M[(Metadata DB Master)]
    DB_M -.->|Replication| DB_S[(Metadata DB Slave)]
    
    API_A --> S3_P[S3 Primary Region]
    S3_P -.->|CRR| S3_S[S3 Secondary Region]
```

#### Component-and-connector Responsibilities

| Component-and-Connector | Responsibilities | Architectural Style |
|-------------------------|------------------|---------------------|
| Primary/Secondary LB | The Primary handles traffic; the Secondary monitors via Heartbeat and takes over if needed. | Active-Passive (Warm Spare) |
| API/Block Servers | Multiple stateless instances processed independently; failing instances are removed from rotation. | Active-Active |
| Metadata DB Cluster | Master handles writes; Slave replicates and is promoted if Master fails. | Failover Pattern |
| S3 CRR Connector | Replicates blocks to a secondary region to mask total regional failures. | Data Replication |
| Heartbeat Connector | Monitors health between redundant components for instant fault detection. | Monitor Tactic |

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
| Heartbeat API ||Internal interface between redundant Load Balancers to monitor availability.|
|Health Endpoint|/health|Provided by API and Block servers for the Load Balancer to query operational status.|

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
| **QAS-001** (System Crash) | **Heartbeat & Failover** | Ensures 99.99% availability by monitoring the primary Load Balancer and promoting a backup immediately upon fault detection. | **Manual Recovery**: Significant downtime during human intervention. Trade-off: Brief failover latency during Virtual IP transition. |
| **QAS-001** (Server Failure) | **Stateless API/Block Servers** | Designing servers to be stateless allows any healthy instance to pick up unfinished or pending jobs if another fails. | **Stateful Servers**: Complex session replication required. Trade-off: Requires continuous health check monitoring by the Load Balancer. |
| **QAS-002** (Storage Failure) | **S3 Cross-Region Replication (CRR)** | Protects data against a total regional disaster or provider-level outage by maintaining copies in a separate geographical region. | **Same-Region Replication**: Lower cost but vulnerable to regional outages. Trade-off: Increases storage costs and introduces minor replication latency. |
| **C-2** (Strong Consistency) | **Master-Slave Promotion** | Ensures strong consistency during failover by maintaining a single authorized writer at all times. | **Multi-Master**: High complexity and risk of split-brain/data corruption. Trade-off: Write operations may pause during the election/promotion of a new master. |
| **QAS-003** (Notification Failure) | **Replicated Offline Queues** | Prevents the loss of mutation alerts during node crashes by persisting data in multiple queue instances. | **Non-persistent Messaging**: Simple but results in data loss during outages. Trade-off: Increased complexity in managing client re-subscriptions to secondary queues. |
