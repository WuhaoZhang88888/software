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
 
 This document provides a comprehensive architectural description of the Google Drive system, a cloud-based file storage and synchronization service. It serves as a blueprint for the platform's design and evolution. The document emphasizes the primary architectural drivers: user stories, quality attribute scenarios, and architectural constraints. In addition to these drivers, the document incorporates structures through module, component-and-connector (C&C) and allocation viewtypes views to illustrate the code organization, runtime behavior and physical environment of the system. These drivers and views work in tandem to represent the complete architecture of the project.
 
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
    Client[Client App Web/Mobile]
    API_S[API Services Module]
    Block_S[Block Services Module]
    Meta_DB[Metadata DB Module]

    Client --> API_S
    Client --> Block_S
    API_S --> Meta_DB
    Block_S --> Meta_DB
 ```
 
 #### Modules Responsibilities
 
 | Module | Responsibilities |
 |--------|------------------|
 | Client App (Web/Mobile) | Manages user interface, initiates requests, and handles the three-step resumable upload protocol. |
 | API Services Module | Handles authentication, authorization, metadata management, and coordinates upload flows. |
 | Block Services Module | Implements "Pipe and Filter"" logic: Chunking (splitting 10GB files), Compression, AES-256 Encryption, and SHA-256 Checksum generation. |
 | Metadata DB Module | Encapsulates access to relational tables (User, File, File_version, Block) to support strong consistency. |

 ### Other Module Views
 
 ## 5. Views of the component-and-connector viewtype
 
 ### Component-and-connector view
 
 ```mermaid
graph TD
    LB[Load Balancer]
    API[API Server]
    Block[Block Server]
    Cache[Metadata Cache]
    DB[(Metadata DB)]
    S3[Cloud Storage S3]

    LB -->|HTTPS| API
    LB -->|HTTPS| Block
    API <--> Cache
    API <--> DB
    Block <--> Cache
    Block --> S3
 ```
 
 #### Component-and-connector Responsibilities
 
 | Component-and-Connector | Responsibilities | Architectural Style |
 |-------------------------|------------------|---------------------|
 | Load Balancer | Distributes HTTPS traffic to API and Block servers | Load Balancer |
 | API Server (Broker) |Authenticates users, provides resumable URLs, and manages metadata.  | Broker |
 | Block Server | Processes data filters (Compress -> Encrypt -> Checksum) and manages upload offsets. | Pipe and Filter |
 | Metadata Cache | Stores block hashes and metadata to reduce latency for downloads and de-duplication | Client-Cache |
 | Metadata DB | Serves as the source of truth for file versions and block maps with strong consistency | Shared Data |

 ### Other component-and-connector views
 
 ## 6. Views of the allocation viewtype
 
 ### Deployment view
 

 
 #### Deployment
 
 | Software Element | Required | Environmental element | Provided |
 |------------------|----------|-----------------------|----------|
 | Block Servers | CPU-intensive | High-compute instance clusters | Data processing pipeline |
 | API Servers | Stateless | Regional scalable compute clusters | Coordination and Security |
 | Metadata DB | ACID support | Relational DB Cluster (Master-Slave) | Strong Consistency |
 | File Blocks | Durable | Amazon S3 | Physical Object Storage |
 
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
 
- POST /v1/files/upload?uploadType=resumable: API to initiate metadata entry and retrieve a session URL.
- POST /v1/blocks/upload: Streaming interface for accepting data chunks with upload_id and offset.
- GET /v1/files/download: Provides metadata and block locations for file retrieval.
- GET /v1/files/list_revisions: Returns read-only history from the File_version table.

 ## 9. Design Decisions
 
 | Driver | Decision | Rationale | Alternatives and trade-off |
 |--------|----------|-----------|----------------------------|
 | -      | -        | -         | -                          |
 | -      | -        | -         | -                          |
 