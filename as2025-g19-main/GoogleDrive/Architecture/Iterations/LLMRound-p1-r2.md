# Round 2

## Step 1: Review Inputs

**Purpose of the design round**: 
Establish the synchronization and collaboration backbone of the system, scaling the architecture to support massive daily traffic (10M DAU) and petabyte-scale storage (500 PB) while ensuring strong data consistency across devices.

**The primary functional requirements**:
* **US-2.1: Cross-Device Synchronization**: Automatically sync files across all registered devices (computer, smartphone, tablet).
* **US-2.3: Collaborative File Sharing**: Share files with other registered users and manage permissions (view/edit).

**The primary quality attribute (QA) scenarios**:
* **QAS-011: Modifiability (Capacity Expansion)**: The system must add processing capacity to handle an increase from 10 million to 15 million DAU with linear cost.
* **QAS-012: Modifiability (Storage Expansion)**: The system must expand storage space when requirements exceed the 500 Petabyte allocation.

**Any constraints**:
* **C-1: Storage and Capacity Boundaries**: Support 500 Petabytes total storage and 10 million DAU.
* **C-2: Security and Data Policies**: The system must enforce strong consistency.
* **C-3: Interface and Operational Constraints**: Manage synchronization conflicts when multiple updates occur.

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**
The goal of this iteration is to design the mechanisms for seamless cross-device synchronization and collaborative file sharing while ensuring the system architecture can scale horizontally to support massive increases in users and storage volume. This includes establishing a strategy for data sharding to maintain strong consistency at a petabyte scale.

**Architectural Drivers to Address**
* **US-2.1**: Cross-Device Synchronization.
* **US-2.3**: Collaborative File Sharing.
* **QAS-011**: Modifiability: Capacity Expansion (Scaling DAU).
* **QAS-012**: Modifiability: Storage Expansion (Scaling beyond 500 PB).
* **C-1**: Storage and Capacity Boundaries (500 PB / 10M DAU).
* **C-2**: Security and Data Policies (Strong consistency).
* **C-3**: Interface and Operational Constraints (Sync conflict management).

## Step 3: Choose One or More Elements of the System to Refine

For this step, the software elements to refine will be:

**Modules**
   - **Metadata Database Module**: Needs refinement to support collaborative sharing logic and sharding strategies to handle massive scale.
   - **Authorization Logic Module**: Needs refinement to manage granular "Read/Write" permissions for shared files among multiple users.
   - **Client APIs Module**: Needs refinement to support synchronization endpoints and conflict detection.

**Components-and-Connectors**
   - **Metadata DB (Component)**: Needs to be transitioned from a single instance to a sharded/replicated cluster to satisfy scalability and consistency drivers.
   - **API Server (Component)**: Needs logic for managing synchronization heartbeats and conflict resolution.
   - **Offline Backup Queue (New Component)**: To be introduced to handle synchronization for clients that are currently offline.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
   - **Data Sharding**: Partition the metadata database based on `user_id` to distribute load and handle 50M+ users and 500 PB of metadata scale.
   - **Master-Slave Replication**: Use database replication to ensure high availability and offload read requests for sharing permissions.
   - **First Writer Wins**: Implement a conflict resolution strategy where the first version processed by the server is accepted, and subsequent updates receive a conflict status.

**Architectural patterns**
   - **Database Sharding Pattern**: To address modifiability (capacity expansion) and storage expansion.
   - **Broker Pattern**: To manage interactions between API servers and sharded database instances.
   - **Proxy Pattern**: Use of a metadata cache to speed up retrieval of frequently accessed file metadata.

**Reference architectures**
   - **Cloud-Native Data Persistence**: Leveraging managed relational databases that support horizontal scaling and ACID compliance for strong consistency.

Given the selection between the following alternatives:

- **Alternative 1: Single Global Database**
  - **Pros**: Easy to implement; absolute strong consistency is trivial.
  - **Cons**: Becomes a massive single point of failure; cannot scale to 10M DAU or 500 PB storage capacity (fails C-1 and QAS-011).
- **Alternative 2: Sharded Relational Database (Selected)**
  - **Strengths**: Enables horizontal scaling (QAS-011); handles petabyte-scale metadata (QAS-012); maintains ACID properties for strong consistency (C-2).
  - **Weaknesses**: Increased complexity in application logic; cross-shard queries (e.g., for shared files) require careful management.
  - **Opportunities**: Ability to scale linearly with user growth.
  - **Threats**: If the shard key (`user_id`) is not evenly distributed, "hot shards" could impact performance.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

In this step, we will apply the design concepts identified in Step 4 to the software elements to refine chosen in Step 3 in order to create structures (module, component-and-connector, allocation).

### 1. Software Element: Metadata Database Cluster
* **Instantiating elements**:
    * Deployment of a sharded Relational Database Management System (RDBMS) where data is partitioned across multiple nodes.
* **Associating responsibilities and identifying properties**:
    * **Data Partitioning**: Each database shard is responsible for the metadata (files, blocks, versions) of a specific subset of users based on a shard key like `user_id % 4`.
    * **Strong Consistency**: Each shard maintains ACID properties to ensure that file updates are atomic and consistent across all of a user's devices.
    * **Permission Mapping**: Stores the `PERMISSIONS` table to facilitate collaborative sharing by mapping `file_id` and `user_id` to access levels.
* **Establish relationships between elements**:
    * Connected to the **API Server** via a database middleware or broker that routes queries to the correct shard based on the `user_id`.
    * Interacts with the **Metadata Cache** to provide fast read access for frequently requested file metadata.
* **Designing interfaces**:
    * **Shard Proxy Interface**: An internal interface that accepts a `user_id` and a query, then routes the request to the appropriate physical shard.

### 2. Software Element: API Server (Synchronization & Sharing Logic)
* **Instantiating elements**:
    * Specialized logic within the API Server fleet to handle concurrent updates and permission checks.
* **Associating responsibilities and identifying properties**:
    * **Conflict Resolution**: Implements the "First Writer Wins" strategy; it accepts the first valid update and marks subsequent simultaneous updates as conflicts.
    * **Sharing Orchestration**: When a file is shared, it updates the `PERMISSIONS` table and notifies the Notification Service.
    * **Offline Handling**: Routes synchronization tasks to the **Offline Backup Queue** for users who are not currently connected.
* **Establish relationships between elements**:
    * Queries the **Authorization Logic Module** to verify if a user has 'write' access before processing a sync request.
    * Interacts with the **Load Balancer** to receive incoming sync and share requests from mobile and web clients.
* **Designing interfaces**:
    * **Sync API**: `POST /v1/files/sync` – Accepts device state and returns the latest metadata changes or a conflict notification.
    * **Sharing API**: `POST /v1/files/{file_id}/share` – Accepts a list of user IDs and permission levels (Read/Write).

### 3. Software Element: Offline Backup Queue
* **Instantiating elements**:
    * A distributed, highly available message queue system (e.g., replicated Kafka or RabbitMQ).
* **Associating responsibilities and identifying properties**:
    * **Persistence of Sync Events**: Stores metadata change events for users who are offline.
    * **Reliability**: Queues are replicated multiple times to ensure no sync data is lost during server failures.
* **Establish relationships between elements**:
    * Populated by the **API Server** when an update occurs for a file with offline collaborators.
    * Consumed by the **Notification Service** to deliver pending updates once the client returns online.
* **Designing interfaces**:
    * **Enqueue Interface**: Internal method to push a `SyncEvent` containing `user_id`, `file_id`, and `version_id`.

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions to preserve the results of the previous steps, focusing on scaling, synchronization, and collaborative sharing.

### 1. Module viewtype views:

* **View (Refined Decomposition)**:
    * The **Metadata Database Module** is refined into a **Sharding Logic Submodule** and a **Partitioned Data Access Module** to handle the distribution of metadata across shards.
    * The **Authorization Logic Module** is extended to include a **Collaborative Permission Resolver** to manage the mapping of multiple users to shared files.
    * A new **Sync Conflict Resolver** module is added to the **Client APIs Module** to handle "First Writer Wins" logic.
* **Decision (Sharding Strategy)**:
    * **Driver**: C-1 (500 PB capacity), QAS-011 (Capacity Expansion).
    * **Chosen Solution**: Horizontal sharding by `user_id`.
    * **Rationale**: Distributes the massive metadata load across independent database nodes, preventing single points of failure and allowing linear scaling.
    * **Trade-offs**: Increases the complexity of cross-user sharing queries, which now require a lookup across shards.

### 2. Component-and-connector viewtype views:

* **View (Sharded Runtime Architecture)**:
    * **LB** connects to a fleet of **API Servers**.
    * **API Servers** connect to a **Metadata DB Cluster** (comprising multiple shards).
    * A new **Offline Backup Queue** component sits between the **API Server** and the **Notification Service** (to be detailed in Round 3) to hold events for disconnected clients.
    
* **Decision (Sync Conflict Resolution)**:
    * **Driver**: C-3 (Manage sync conflicts), US-2.1 (Cross-device synchronization).
    * **Chosen Solution**: "First Writer Wins" with server-side timestamping.
    * **Rationale**: Ensures strong consistency (C-2) by providing a single point of truth for the "current" version, while conflict notifications allow users to manually merge changes if needed.

### 3. Allocation viewtype views:

* **View (Deployment)**:
    * Database shards are allocated to separate physical/virtual database instances to ensure hardware-level isolation for scalability.
    * The **Offline Backup Queue** is deployed as a replicated cluster across different availability zones to meet high availability requirements.
* **Decision (Relational ACID Compliance)**:
    * **Driver**: C-2 (Strong consistency).
    * **Chosen Solution**: Deployment on RDBMS shards (e.g., MySQL or PostgreSQL).
    * **Rationale**: Natively supports ACID transactions required for managing the integrity of file version histories and synchronization states.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose
In this step, we evaluate the current architectural state against the goals established for Round 2.

### Analysis of Iteration Goals
* **Cross-Device Synchronization**: The introduction of the "First Writer Wins" strategy and the Offline Backup Queue ensures that device states can be synchronized effectively, even when users move between online and offline states.
* **Collaborative File Sharing**: Refining the Metadata Database to include permissions mapping and the Authorization Logic Module allows for granular read/write control among multiple registered users.
* **Massive Scaling**: Transitioning to a sharded Relational Database architecture based on `user_id` directly addresses the requirement to support 10 million DAU and 500 PB of metadata capacity.
* **Strong Consistency**: By utilizing RDBMS shards with ACID compliance, the system maintains a single source of truth for file versions, fulfilling the mandate for strong consistency.

### Review of Design Purpose
The design iterations in this round have established the structural backbone for synchronization and collaboration. The architecture is now capable of horizontal expansion to handle the projected traffic and storage volume.
