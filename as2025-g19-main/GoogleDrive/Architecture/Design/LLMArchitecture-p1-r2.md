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
   - [xxx]
9. [Design Decisions](#9-design-decisions)
   - [xxx]

## 1. Introduction

This document describes the architecture for the Google Drive system, updated to include the synchronization backbone and the sharding strategy required for global scale. It focuses on the transition from a foundational structure to a distributed, collaborative platform.

## 2. Context Diagram

The context diagram illustrates the boundaries of the Google Drive system and its interactions with external actors, defining the system's scope without detailing internal workings.

```mermaid
graph TD
    subgraph "Case Study System"
        System[Google Drive System]
    end

    User[Registered User]
    Storage[Cloud Storage Provider]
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
| QAS-002 | Availability: Storage unavailable | **P1** | **P3** |
| QAS-003 | Availability: Push notification service unavailable | **P3** | **P3** |
| QAS-004 | Performance: Normal Upload | **P1** | **P1** |
| QAS-005 | Performance: Peak Upload | **P2** | **P2** |
| QAS-006 | Performance: Overload Upload | **P3** | **P2** |
| QAS-007 | Performance: Normal Download | **P1** | **P1** |
| QAS-008 | Performance: Peak Download | **P2** | **P2** |
| QAS-009 | Performance: Overload Download | **P3** | **P2** |
| QAS-010 | Performance: Normal Notification | **P2** | **P3** |
| QAS-011 | Modifiability: Capacity Expansion | **P2** | **P1** |
| QAS-012 | Modifiability: Storage Expansion | **P2** | **P1** |
| QAS-013 | Modifiability: Cost Reduction | **P2** | **P2** |
| QAS-014 | Security: Content Integrity | **P1** | **P1** |
| QAS-015 | Security: Content Confidentiality | **P1** | **P1** |
| QAS-016 | Security: Traffic and Storage Protection | **P1** | **P1** |
| QAS-017 | Security: Denial of Service | **P2** | **P3** |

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
    
    System --> ClientAPIs[Client APIs Module]
    System --> TransferManager[File Transfer Manager]
    System --> MetadataModule[Metadata Database Module]
    System --> QueueModule[Offline Queue Module]
    
    ClientAPIs --> SyncResolver[Sync Conflict Resolver]
    ClientAPIs --> ShareAPI[Sharing API Submodule]
    
    MetadataModule --> ShardingLogic[Sharding Logic Submodule]
    MetadataModule --> PartitionedAccess[Partitioned Data Access]
    MetadataModule --> PermissionMgr[Collaborative Permission Resolver]
    
    QueueModule --> EventPersistence[Event Persistence Logic]
```

#### Modules Responsibilities

| Module | Responsibilities |
| :--- | :--- |
| **Client APIs Module** | • Acts as the primary interface for users to interact with the system via web or mobile.<br>• Translates user actions into structured API requests for the backend. |
| **Android App Module** | • Manages native interactions and file system access specific to the Android operating system.<br> |
| **iOS App Module** | • Manages native interactions and file system access specific to iOS.<br> |
| **Web App Module** | • Manages browser-based interactions, including drag-and-drop file selection and web-specific session state. |
| **Authentication Module** | • Verifies user credentials and issues secure session tokens (e.g., JWT) to gate-keep system access. |
| **File Transfer Manager** | • Coordinates the high-bandwidth movement of data between clients and storage.<br>• Manages the lifecycle of an upload or download operation. |
| **Block Manager** | • Handles the "chunking" of files into 8 MB blocks to support parallelism and resumable uploads.<br>• Tracks the state of individual blocks to identify and resume interrupted transfers. |
| **Encryption Module** | • Encrypts data at rest by ciphering file blocks before they are sent to the storage provider.<br>• Manages decryption during the download process for authorized users. |
| **Validation Module** | • Generates SHA-256 cryptographic hashes during upload to create a digital "fingerprint" for each block.<br>• Verifies block integrity during download by comparing newly calculated hashes against stored metadata. |
| **Metadata Database Module** | • Manages the logical file hierarchy, version history, and pointers to physical block locations in storage.<br>• Ensures strong consistency for all file metadata operations. |
| **Quota Manager** | • Tracks the 10 GB per-user storage limit and performs pre-flight checks before authorizing new uploads.<br>• Updates the total storage consumption per user upon successful file persistence. |
| **Authorization Logic Module** | • Authorize allowed actors by mapping user IDs to specific file access levels (Read/Write).<br>• Validates permissions before allowing the File Transfer Manager to access block-level data. |
| **Database Access Module** | • Defines the relational structures (tables, indexes, and constraints) required for persistent metadata storage.<br>• Provides the "Registry Interface" for internal modules to interact with the database. |
| Module | Responsibilities |
| **Sync Conflict Resolver** | - Implements "First Writer Wins" logic to manage simultaneous updates to the same file. <br> - Presents both local and server copies to the user when a conflict occurs to allow manual merging or overriding. |
| **Sharding Logic Submodule** | - Determines the target database shard based on `user_id % n` to distribute metadata load across multiple storage servers. <br> - Addresses immediate capacity problems by horizontally scaling the metadata database. |
| **Collaborative Permission Resolver** | - Manages complex "Read/Write" access lists for shared files across different users. <br> - Interfaces with the Metadata DB to verify user rights before allowing file synchronization or editing. |
| **Event Persistence Logic** | - Manages the storage of synchronization events in the Offline Backup Queue for disconnected clients. <br> - Ensures that once an offline client reconnects, it can pull all missed file mutations to maintain a consistent state. |

### Other Module Views

### Uses View

```mermaid
graph TD
    %% Modules
    Android[Android App Module]
    iOS[iOS App Module]
    Web[Web App Module]
    Auth[Authentication Module]
    Transfer[File Transfer Manager]
    Block[Block Manager]
    Encrypt[Encryption Module]
    Valid[Validation Module]
    Quota[Quota Manager]
    AuthLogic[Authorization Logic Module]
    Schema[Database Access Module]

    %% Client Layer
    Android & iOS & Web --> Auth
    Android & iOS & Web --> Transfer
    Android & iOS & Web --> Quota

    %% Transfer Orchestration
    Transfer --> Valid
    Transfer --> Block
    Transfer --> Quota

    %% Block-Level Logic
    Block --> Encrypt

    %% Data Persistence & Rules
    Block & Valid & Quota & AuthLogic --> Schema
    
    %% Permission Verification
    Valid --> AuthLogic
```

#### Modules Responsibilities

| Module | Uses | Rationale for Dependency |
| :--- | :--- | :--- |
| **Client Apps (iOS/Android/Web)** | **Authentication Module** | To verify user identity and establish a secure session (JWT) before any file operations are permitted. |
| **File Transfer Manager** | **Validation Module** | To initiate the SHA-256 hashing process, ensuring the file's integrity is verified against metadata before or during transfer. |
| **File Transfer Manager** | **Block Manager** | To delegate the high-level task of breaking down files into 8 MB chunks to support parallelism and resumable logic. |
| **File Transfer Manager** | **Quota Manager** | To perform a pre-flight check and real-time updates of the user's 10 GB storage limit. |
| **Block Manager** | **Encryption Module** | To ensure that every individual chunk is encrypted (AES-256) at the block level before physical persistence. |
| **Block Manager** | **Database Access Module** | To record the index, status, and physical storage pointers for each individual block in the database. |
| **Validation Module** | **Authorization Logic Module** | To verify the requester has appropriate permissions before retrieving block-level checksums for integrity verification. |
| **Authorization Logic Module** | **Database Access Module** | To query permissions and access control lists stored within the relational metadata structure. |
| **Quota Manager** | **Database Access Module** | To interact with the persistence layer to query and update the total storage consumption per user ID. |

### Data Model View

```mermaid
erDiagram
    USER ||--o{ PERMISSIONS : "has"
    USER ||--|| QUOTA_MANAGEMENT : "owns"
    
    FILE ||--o{ PERMISSIONS : "governed_by"
    FILE ||--o{ FILE_VERSION : "contains"
    FILE ||--|| FILE_SECURITY : "protects"
    
    FILE_VERSION ||--o{ BLOCK : "comprised_of"

    USER {
        int user_id PK
        string username
        string hashed_password
    }

    FILE {
        int file_id PK
        string file_name
        int total_size
        string global_status "'pending', 'uploaded'"
    }

    PERMISSIONS {
        int file_id FK
        int user_id FK
        string access_level "'read', 'write'"
    }

    QUOTA_MANAGEMENT {
        int user_id PK, FK
        long current_used
        long max_limit "10 GB Default"
    }

    FILE_SECURITY {
        int file_id PK, FK
        string sha256_hash "Content Fingerprint"
    }

    BLOCK {
        int block_id PK
        int version_id FK
        int index_number
        string block_checksum
        long size "8 MB Default"
    }
```
#### Modules Responsibilities

| Table | Responsibilities |
| :--- | :--- |
| **USER** | - Stores unique identity markers and credentials (hashed passwords) for system access. <br> - Serves as the primary anchor for authentication and user-specific device mapping. |
| **FILE** | - Maintains the high-level logical state of a user's content, including name and total byte count. <br> - Tracks the global lifecycle status (e.g., 'pending' or 'uploaded') to coordinate system-wide visibility. |
| **PERMISSIONS** | - Enforces access control by mapping specific users to specific files with defined access levels (read/write). <br> - Acts as the source of truth for the **Authorization Logic Module** to prevent unauthorized data access. |
| **QUOTA_MANAGEMENT** | - Monitors and limits storage consumption to ensure compliance with the **10 GB** per-user free space policy. <br> - Provides real-time capacity data to the **Quota Manager** during pre-flight upload checks. |
| **FILE_SECURITY** | - Stores the master SHA-256 content fingerprint used to verify the integrity of the entire logical file. <br> - Supports the Validation Module in detecting tampering or corruption across the logical file. |
| **BLOCK** | - Stores metadata for individual 8 MB chunks, including their sequence order and physical integrity checksum. <br> - Facilitates parallel transfers and resumable upload logic by tracking the status of discrete file fragments. |

## 5. Views of the component-and-connector viewtype

### Component-and-connector view

```mermaid
graph LR
    Client[Client Instance]
    LB[Load Balancer]
    AS[API Server]
    OBQ[Offline Backup Queue]
    
    subgraph "Metadata DB Cluster"
        Shard1[(Shard 1)]
        Shard2[(Shard 2)]
        ShardN[(Shard N)]
    end

    Client -- "HTTPS/TLS" --> LB
    LB -- "REST API" --> AS
    AS -- "Sync Event" --> OBQ
    AS -- "Sharded Query (ACID)" --> Shard1 & Shard2 & ShardN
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
| **Metadata DB Shards** | • Provide ACID-compliant storage for partitioned metadata to ensure strong consistency. ||
| **Offline Backup Queue** | • Persists metadata change events for users who are currently offline. ||

### Other component-and-connector views

### Pipe-and-filter view

```mermaid
graph LR
    Start((Block Data)) --> AuthF[Auth/Quota Filter]
    AuthF --> ValF[Validation Filter: SHA-256]
    ValF --> EncF[Encryption Filter: AES]
    EncF --> End((Cloud Storage))
```

#### Pipe-and-filter Responsibilities

| Filter | Responsibilities |
|-------------------------|------------------|
| **Auth/Quota Filter** | - Acts as the first gate in the pipeline to verify the validity of the user's session token. <br> - Consults the **Quota Manager** to ensure the incoming block will not exceed the user's 10 GB limit. |
| **Validation Filter** | - Generates a SHA-256 cryptographic hash for each 8 MB block as it streams through the pipe. <br> - Stores this "fingerprint" in the **BLOCK** table via the **Schema** to support future integrity checks. |
| **Encryption Filter** | - Applies AES-256 encryption to the data block to satisfy the "Content Confidentiality" driver (QAS-015). <br> - Ensures that raw data is never written to the **Cloud Storage** provider in an unencrypted state. |
| **Pipe (Connector)** | - Serves as the high-bandwidth data stream that moves bytes from one filter to the next. <br> - Manages the buffering of data to ensure consistent throughput during peak operations. |

## 6. Views of the allocation viewtype

### Deployment view


Metadata Shards: Distributed across independent relational database instances to enable horizontal scaling.

Offline Queue: Deployed as a replicated cluster to ensure synchronization data is not lost during server outages.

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
|:---|:---|:---|
| **Auth Interface** | `POST /v1/auth/login` | Verifies user credentials and returns a JWT session token for subsequent requests. |
| **Auth Interface** | `GET /v1/auth/validate` | Validates the current session token to ensure the user is still authorized. |
| **Transfer API** | `POST /v1/files/upload?type=resumable` | Initiates a resumable upload session and returns a unique session URL. |
| **Transfer API** | `PUT /v1/files/upload/{session_id}` | Streams an 8 MB block of data to the Block Manager for processing. |
| **Transfer API** | `GET /v1/files/download/{file_id}` | Retrieves file metadata and a map of block pointers for file reassembly. |
| **Permission/Quota API** | `canAccess(userID, fileID)` | Internal method used by the Authorization Logic Module to verify file-level permissions. |
| **Permission/Quota API** | `hasSufficientQuota(userID, size)` | Internal method used by the Quota Manager to perform pre-flight capacity checks. |
| **Registry Interface** | `SQL Queries` | Standardized methods for interacting with the relational schema within the Metadata Database Module. |
| **Sync API** | `POST /v1/files/sync` | Handles state synchronization and conflict detection to ensure cross-device consistency. |
| **Sharing API** | `POST /v1/files/{id}/share` | Manages collaborative permissions and access control lists (ACLs) for registered users. |
| **Shard Proxy** | `getShard(user_id)` | Internal interface for routing metadata requests to the appropriate database shard using `user_id % n` logic. |

## 9. Design Decisions

| Driver | Decision | Rationale | Alternatives and trade-off |
|:---|:---|:---|:---|
| **US-1.1, C-1, QAS-004** | **Block-based (Chunking) Architecture** | Dividing files into 8 MB chunks enables parallel transfers, reduces retry overhead, and supports resumability for 10 GB files. | **Monolithic Streaming**: Simpler to implement but highly unreliable for large files over unstable network connections. |
| **QAS-014, QAS-015, QAS-016** | **Security Intermediary (Backend Encryption)** | Centralizing encryption and hashing on the server ensures consistent security enforcement across all platforms (iOS, Android, Web). | **Client-side Processing**: Reduces server CPU load but introduces extreme complexity and potential vulnerabilities across multiple client codebases. |
| **C-2 (Strong Consistency)** | **Relational Metadata DB (RDBMS)** | Using an RDBMS with ACID properties ensures that file metadata is synchronized and consistent across all user devices simultaneously. | **NoSQL Database**: Offers better horizontal scaling but struggles to provide the strict consistency required for file state synchronization. |
| **QAS-011, QAS-012, C-1** | **Cloud-based Object Storage (S3)** | Offloading physical byte storage to a provider like S3 allows the system to scale to 500 PB without managing physical hardware. | **Self-managed Distributed FS**: Provides more control but requires significant operational overhead to maintain durability and availability at petabyte scale. |
| **QAS-004, QAS-007, C-3** | **Load Balancer Entry Point** | Using a Load Balancer to distribute traffic prevents CPU-heavy tasks like encryption from bottlenecking a single API server. | **Direct Client-to-Server**: Leads to uneven load distribution and single points of failure for specific user sessions. |
| **C-1, QAS-011** | **Horizontal Database Sharding** | Partitioning metadata by `user_id` (e.g., `user_id % n`) allows the system to support 10 million Daily Active Users (DAU) and 500 PB of metadata without hitting a single-node bottleneck. |
| **C-2, C-3** | **First Writer Wins Strategy** | Ensures strong consistency by processing the first received version and notifying subsequent writers of sync conflicts, preventing accidental data overwrites. |
| **US-2.1** | **Offline Backup Queue** | Provides a reliability mechanism that stores synchronization events for clients that are offline, ensuring they receive all updates upon reconnection. |
| **QAS-012** | **Relational ACID Shards** | Using RDBMS shards ensures that metadata operations remain atomic, consistent, isolated, and durable (ACID) even as the system scales horizontally. |
