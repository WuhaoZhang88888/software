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
    System --> NotificationModule[Notification Module]
    
    ClientApp --> MobileApps[Mobile App Modules]
    ClientApp --> WebApp[Web App Module]
    
    NotificationModule --> PubSub[Pub/Sub Logic]
    NotificationModule --> PollMgr[Long Polling Manager]
    NotificationModule --> Queue[Offline Backup Queue]

    APIModule --> Block[Block Server Module]
    APIModule --> API[API Server Module]
    APIModule --> Cache[Metadata Cache Module]
    
    Block --> StorageTier[Cold Storage Interface]

    MetadataModule --> Schema[Schema Module]
    MetadataModule --> Access[Database Access Module]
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
| **Notification Module** | Manages real-time alert logic and publisher-subscriber events for file mutations. |
| **Long Polling Manager** | Maintains and manages thousands of concurrent long-polling connections from active clients. |
| **Offline Backup Queue** | Buffers notifications for clients that are currently offline to ensure sync upon reconnection. |
| **Metadata Cache Module** | Provides high-speed, in-memory access (e.g., Redis) for frequently accessed file metadata. |
| **Cold Storage Interface** | Manages logic for migrating blocks that haven't been accessed for months to low-cost storage tiers. |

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
    Sync[Sync Coordinator]
    Conflict[Conflict Manager]
    APIMan[API Manager]

    %% Data Layer
    DBA[Database Access Module]
    Schema[Schema Module]
    Version[Version Controller]
    Device[Device Registry]

    %% --- Uses Relationships (Static Dependencies) ---

    App --> Auth
    App --> APIMan
    App --> Block_S

    APIMan --> AuthL
    APIMan --> Valid
    APIMan --> Quota
    APIMan --> Sync
    
    Sync --> Conflict
    Sync --> Device
    Sync --> Version
    
    Block_S --> Encrypt
    Block_S --> Compr
    Block_S --> Block_M

    APIMan & Block_M & Quota & AuthL & Valid & Conflict & Device & Version --> DBA
    
    DBA --> Schema
```

#### Modules Responsibilities

| Module | Uses | Rationale for Dependency |
| :--- | :--- | :--- |
| **App Modules** | **Authentication Module** | To handle user login, credential management. |
| **App Modules** | **API Manager Module** | To perform metadata operations such as browsing folders and managing user profiles. |
| **App Modules** | **Block Server Module** | To perform data transfers by sending or receiving files. |
| **API Manager Module** | **Authorization Module** | To verify that the authenticated user has the necessary permissions to perform the requested metadata action or access shared workspaces. |
| **API Manager Module** | **Validation Module** | To trigger integrity checks and verify checksums during file metadata updates or retrieval. |
| **API Manager Module** | **Quota Manager** | To verify available storage space on the client side before initiating large file transfers. |
| **API Manager Module** | **Sync Coordinator** | To initiate the synchronization process once a metadata change has been successfully done. |
| **API Manager Module** | **Database Access Module** | To persist and retrieve user data, file hierarchies, and overall system state. |
| **Sync Coordinator** | **Conflict Manager** | To invoke version comparison logic and determine if a client-side resolution flow is required. |
| **Sync Coordinator** | **Device Registry** | To calculate which metadata updates a specific device is missing based on its last known state. |
| **Sync Coordinator** | **Version Controller** | To identify the specific file versions required to bring a device up to the current state. |
| **Block Server Module** | **Encryption Module** | To ensure all file blocks are encrypted before storage to maintain content confidentiality. |
| **Block Server Module** | **Compression Module** | To reduce the size of encrypted blocks, optimizing bandwidth and storage capacity. |
| **Block Server Module** | **Block Module** | To utilize the core logic for splitting files into chunks and managing individual block transfers. |
| **API Manager Module / Block Module / Authorization Module / Validation Module / Conflict Manager / Device Registry / Version Controller** | **Database Access Module** | To provide an abstraction layer for persisting and retrieving user data, file hierarchies, versions, and device states. |
| **Database Access Module** | Schema Module | To map logical data requests to the specific relational tables and attributes defined in the database schema. |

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
    User[Client Instance] -- "Long Polling" --> NS[Notification Service]
    User -- "HTTPS" --> LB[Load Balancer]
    LB --> API[API Server]
    API --> Cache[Metadata Cache]
    Cache --> DB[(Metadata DB)]
    API --> BS[Block Server]
    BS --> Hot[Cloud Storage - S3]
    BS --> Cold[Cold Storage - Glacier]
    NS -- "APN/FCM" --> Push[External Push Service]
```

#### Component-and-connector Responsibilities

| Component-and-Connector | Responsibilities | Architectural Style |
|-------------------------|------------------|---------------------|
| **Client Instance** | - Initiates file requests and authentication sessions. | Client-Server (Client) |
| **Load Balancer** | - Serves as the single entry point to distribute traffic across server clusters. <br> - Handles TLS termination to offload encryption tasks from backend nodes. | Load Balancer Pattern |
| **API Server** | - Manages stateless logic including user authentication and quota verification. <br> - Coordinates metadata updates with the database to ensure strong consistency. | Client-Server (Server) |
| **Block Server** | - Processes data streams by performing block-level encryption and SHA-256 validation. <br> - Manages parallel persistence of chunks to the cloud storage provider. | Pipe-and-Filter (Asynchronous) |
| **Metadata DB** | - Provides persistent, ACID-compliant storage for users, files, and block maps. <br> - Serves as the source of truth for authorization and quota enforcement. | Shared Data (RDBMS) |
| **Cloud Storage** | - Stores physical file blocks as durable, highly-available objects (e.g., Amazon S3). <br> - Triggers callbacks to signal successful persistence of file data. | Shared Data (Object Store) |
| **HTTPS/TLS Connector** | - Provides an encrypted communication pipe for all client-to-system traffic. <br> - Enforces TLS 1.3 to ensure traffic protection in transit (QAS-016). | Secure Pipe / Connector |
| **Notification Service** | Broadcasts file mutations to relevant clients via long polling or mobile push. | Publisher-Subscriber |
| **Metadata Cache** | Shields the database from peak traffic by serving "hot" metadata from memory. | Caching Pattern |
| **Cold Storage** | Provides low-cost archival (e.g., Amazon S3 Glacier) for inactive data blocks. | Tiered Storage |
| **Long Polling Connector** | Efficiently notifies clients of changes without the overhead of constant re-connection. | Manage Sampling Rate |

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

Deployment view
Notification Cluster: Distributed across multiple availability zones to maintain millions of open long-poll connections.

Cache Cluster: Replicated in-memory nodes (e.g., Redis) positioned for low-latency access by API servers.

Cold Storage Tier: Logical allocation of infrequently used data blocks to cheaper physical storage hardware.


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
| **API Interface** | `GET /files/download/{file_id}` | Retrieves the file's logical metadata and content. |
| **API Interface** | `GET /files/list_revisions` | Retrieve the version history for a specific file. |
| **Metadata DB Interface** | `SQL Queries` | Internal interface used to access the database. |
| **Permission/Quota API** | `Internal Methods` | Private service calls used to verify authorization status and available storage capacity (10 GB limit). |
| **Notification API** | `GET /notifications/subscribe` | Long-polling endpoint for clients to establish a connection and wait for file mutation events (e.g., edit, delete, or share). |
| **Cache Interface** | `Internal Key-Value` | High-speed, in-memory lookup used by API Servers to retrieve frequently accessed file metadata and user profiles, reducing load on the primary Metadata DB during peak traffic. |
| **Cold Storage API** | `Internal Migration` | Interface used to move data blocks from active cloud storage (S3) to low-cost archival storage (Glacier) based on access frequency policies. |

## 9. Design Decisions

| Driver | Decision | Rationale | Alternatives and trade-off |
|:---|:---|:---|:---|
| **US-1.1, C-1, QAS-004** | **Block-based Architecture** | Supports processing of blocks instead of files to improve throughput. ||
| **QAS-014, QAS-015, QAS-016, C-2** | **Integrity/Confidentiality** | Centralizing authentication, encryption and validation ensures consistent security across all platforms (iOS, Android, Web). | |
| **US-1.1, US-1.2, C-2** | **Relational Metadata DB** | Using a relational database with ACID properties ensures that file metadata is consistent across all user devices simultaneously. |  |
| **QAS-004, QAS-007** | **Load Balancer** | Scaling servers and splitting the entry load enhances throughput, as well as splitting the treatment in two servers, block server and API server. | **Direct Client-to-Server**: Leads to a single point of failure and poor performance. |
| **US-2.1, US-1.3, C-3** | **First-to-Process Wins** | Uses incremental version IDs to detect collisions; the first update to reach the server is accepted, ensuring a single linear history. ||
| **US-2.3** | **Workspace-based Sharing** | Decouples file possession from user accounts via logical workspaces, allowing granular "Read/Write" permission management. ||
| **US-2.2, QAS-010, C-3** | **Add Notification Service (Long Polling)** | Ideal for infrequent, server-to-client updates; minimizes network traffic compared to constant polling and supports mobile push requirements. | **WebSockets**: Suited for real-time bi-directional chat but would consume excessive server resources (open connections) for infrequent Google Drive updates. |
| **QAS-011, QAS-005, QAS-008** | **Metadata Caching Strategy** | Essential to handle 10M DAU and peak QPS (480) by serving "hot" metadata from memory, shielding the RDBMS from high-frequency read spikes. | **Vertical DB Scaling**: Cost-prohibitive and creates a single point of failure compared to a distributed caching layer. |
| **QAS-013, C-1** | **Tiered Storage (Cold Storage Migration)** | Achieves at least 50% cost reduction for inactive data by migrating blocks to archival tiers, essential for managing 500 PB of total capacity. | **Single Storage Tier**: Simpler architecture but leads to unsustainable storage costs for files that remain inactive for months or years. |
        