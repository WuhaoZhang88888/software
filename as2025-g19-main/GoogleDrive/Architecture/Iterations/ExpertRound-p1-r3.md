# Round 3

## Step 1: Review Inputs

**Purpose of the design round**: Establish the notification infrastructure and optimize the system for extreme operational scale and economic sustainability. This round ensures the architecture remains stable during peak traffic surges and manages long-term storage costs.

**User Stories**:
* US-2.2: Real-time File Notifications

**Quality attribute scenarios**:
* QAS-010: Normal Notification
* QAS-005: Peak Upload
* QAS-008: Peak Download
* QAS-011: Capacity Handling
* QAS-013: Cost reduction

**Any constraints**:
* C-1: Storage and Capacity Boundaries
* C-2: Security and Data Policies


## Iteration 1
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this first iteration is to design the notification infrastructure to support real-time user updates.

**Architectural Drivers to Address**
* **User Stories**:
* US-2.2: Real-time File Notifications

**Quality attribute scenarios**:
* QAS-010: Normal Notification

## Step 3: Choose One or More Elements of the System to Refine

For this step the software elements to refine will be:

**Modules**
* **Google Drive System**: The top-level system will be refined to incorporate the high-level orchestration of real-time notifications.
* **API Server Module**: This module will be refined to act as the trigger for notifications whenever file mutations (edit, delete, share) are processed.
* **Client App Module**: This module will be refined to handle the client-side logic for establishing long-polling connections and processing incoming alerts.

**Components-and-Connectors**
* **Google Drive System**: This high-level component will be refined to include the infrastructure necessary for maintaining persistent connections.
* **API Server Instance**: This runtime component will be refined to produce notifications after successful metadata updates.
* **HTTPS/TLS Connector**: The existing connector will be refined to support the long-polling interaction style required for server-to-client updates.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**: 
 * **Split module**: Move non-cohesive responsibilities into separate modules. Notifications are not yet treated, we create some element to manage them.
 * **Limit Event Response**: If a client is offline and cannot pull the latest file changes, a queue stores the info so changes will be synced when the client is online.

**Architectural patterns**
- **Publisher-Subscriber pattern**: To decouple the API servers (producers of events) from the notification service and the clients (consumers).

Given the selection between the following alternatives:

- **Alternative 1: WebSockets**
    - **SWOT analysis**:
        - **Strengths**: Bi-directional, real-time, low latency.
        - **Weaknesses**: Complex to scale; resource-heavy for maintaining 10 million DAU connections; unnecessary for infrequent, one-way notification bursts.
- **Alternative 2: Long Polling**
    - **SWOT analysis**:
        - **Strengths**: Suited for one-way communication (server to client); handles infrequent updates efficiently; easier to implement over standard HTTPS/TLS; more cost-effective for the specific stimulus of "infrequent bursts".
        - **Weaknesses**: Higher latency than WebSockets.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. Software Element: API Server
* **Instantiating elements**: Refine API modules to be able to publish events for edited, deleted, shared or added files.
* **Associating responsibilities and identifying properties**:
    * The API Server now acts as a Publisher in the Pub/Sub pattern.
    * Whenever a file mutation (upload, edit, delete, share) is successfully committed to the **Metadata DB**, the API Server must publish an event.
* **Establish relationships between elements**: Linked to the **Notification Service** via the sub/pub system.

### 2. Software Element: Notification Service
* **Instantiating elements**: **Notification Service**, **Subscription Manager**, and **Long Polling Handler**.
* **Associating responsibilities and identifying properties**:
    * **Subscription Manager**: Tracks active **Long Polling** connections associated with specific `user_id` and `device_id`.
    * **Long Polling Handler**: Maintains open HTTPS connections with clients, sending a response only when an event occurs or a timeout is reached.
* **Establish relationships between elements**: Consumes events from the API Servers and routes them to the correct active client connections.

### 3. Software Element: Offline Backup Queue
* **Instantiating elements**: **Message Queue**.
* **Associating responsibilities and identifying properties**:
    * Implements the **Limit Event Response** tactic.
    * Stores notification metadata for users/devices that are currently unreachable (offline).

### 4. Software Element: Client App Module
* **Instantiating elements**: **Notification Listener**.
* **Associating responsibilities and identifying properties**:
    * Responsible for establishing and immediately renewing the **Long Polling** connection.
    * Triggers the metadata sync flow upon receiving a notification.

### 5. Software Element: Metadata DB
* **Instantiating elements**: Update the **DEVICE** table.
* **Associating responsibilities and identifying properties**:
    * Add `Push_id` property to the **DEVICE** table to support mobile push notification routing (FCM/APNS) for background alerts.

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

### 1. Module Viewtype Views

#### View: Decomposition View
* **Software Elements & Responsibilities**:
    * **Google Drive System**: Top-level system representing the complete application.
        * **Notification Service**: A new high-level module responsible for managing the delivery of real-time alerts to clients.
            * **Notification Dispatcher**: The active element that subscribes to the message broker, receives mutation events, and orchestrates delivery.
            * **Subscription Manager**: Submodule that maps authenticated users to their active long-polling connection instances.
            * **Long Polling Handler**: Manages the lifecycle of held HTTPS connections, sending a response when the Dispatcher provides an alert.
            * **Offline Queu Manager**: Submodule containing the logic for enqueuing missed alerts into the persistent store and dequeuing them upon client reconnection.
        * **API Module**: Refined to incorporate notification triggering.
            * **API Manager**: Now responsible for publishing a mutation event to the message broker after successful metadata updates in the DB.
        * **Infrastructure Module**: Centralizes shared technical elements.
            * **Message Broker**: Used for internal event routing between the API and Notification modules.
            * **Offline Queue Store**: Physical persistence layer (SQL or NoSQL) for storing pending notifications.
        * **Client App Module**: Manages platform-specific logic and user interface interactions.
            * **Notification Listener**: A submodule in the client app responsible for establishing, maintaining, and immediately renewing the notification channel.
* **Relationships**: This view uses **is-part-of** relationships, establishing the **Notification Service** as a standalone service to facilitate independent horizontal scaling.
* **Properties**: The notification logic is decoupled from core file transfer to prevent real-time alert overhead from impacting upload/download throughput.

#### View: Uses View
* **Software Elements & Responsibilities**:
    * **Notification Listener**: Uses the **Notification Service** (via the **Long Polling Handler**) to establish and maintain a persistent update channel.
    * **API Manager**: Uses the **Message Broker** to publish events whenever a file mutation is successfully persisted.
    * **Notification Dispatcher**: Uses the **Message Broker** to subscribe to mutation events.
    * **Notification Dispatcher**: Uses the **Subscription Manager** to determine if a target user has an active connection.
    * **Notification Dispatcher**: Uses the **Long Polling Handler** to push data to active clients and the **Offline Queue Manager** to handle disconnected users.
    * **Offline Queue Manager**: Uses the **Offline Queue Store** to persist and retrieve missed notifications.
* **Relationships**: This view uses **depends-on** relationships to define the execution hierarchy.
* **Properties**: The use of the **Message Broker** creates an asynchronous boundary, ensuring the **API Module** remains unblocked even if the **Notification Service** experiences high latency.

#### View: Data Model View
* **Software Elements & Responsibilities**:
    * **DEVICE Table**: Add a **Push_id** attribute to store unique identifiers for mobile push services (FCM/APNS).
* **Properties**: **Push_id** allows the system to bridge to external mobile push providers.

### 2. Component-and-Connector Viewtype Views

#### View: Notification C&C View
* **Software Elements & Responsibilities**:
    * **Client Instance**: The running application that initiates and renews the long-held HTTPS connection.
    * **Notification Service**: The active runtime component that coordinates internal event consumption and external delivery.
    * **Message Broker **: The Pub/Sub "Pipe" that decouples API servers from the notification infrastructure.
    * **Long Polling Connector**: A specialized connector type that holds the response open, enforcing specific timeout properties.
* **Relationships**: Request-response interactions between the client and the **Long Polling Handler**; publish-subscribe interactions between the **API Server** and the **Dispatcher**.
* **Architectural Styles**: **Publisher-Subscriber** (Internal) and **Client-Server** with **Long Polling** (External).

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### Analysis of Current Design

* **US-2.2**: The design successfully provides a complete path for notifications, from the **API Manager** triggering an event via the **Message Broker** to the **Notification Dispatcher** delivering it through the **Long Polling Handler**.
* **QAS-010**: The use of an internal **Message Broker** ensures fast event propagation. The **Long Polling Handler** allows for immediate server-to-client pushes.


## Iteration 2
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is optimize the system for massive scale and cost-efficiency. We aim to ensure the architecture handles peak traffic loads and implements a tiered storage strategy to manage 500 PB of data economically.

**Architectural Drivers to Address**
**Quality attribute scenarios**:
* QAS-005: Peak Upload
* QAS-008: Peak Download
* QAS-011: Capacity Handling
* QAS-013: Cost reduction

**Constraints**:
* C-1: Storage and Capacity Boundaries
* C-2: Security and Data Policies

## Step 3: Choose One or More Elements of the System to Refine

For this step the software elements to refine will be:

**Modules**
* **Block Server Module**: Refined to implement **Delta Sync** logic, ensuring only modified file chunks are processed and transmitted.
* **Metadata Database Module**: To be refined for handling peak metadata traffic and strong consistency.

**Components-and-Connectors**
* **Storage**: Location where block files are stored. We choose to use an external cloud storage provider. Refined to incorporate lifecycle policies and movement to cold storage.
* **Metadata DB**: Refined to support sharding or replication strategies necessary for massive usage.
* **Block Server**: Refined to handle delta sync.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

### Architectural Tactics
* **Maintain Multiple Copies of Data**: Using **Amazon S3** with same-region and cross-region replication for storage part. About **Metadata Database**, replication and sharding as well as cache enable good consistency

### Architectural Patterns
* **Master-Slave Replication**: Used for the **Metadata DB** to ensure strong consistency for writes while scaling read performance.
* **Database Sharding**: Partitioning the metadata database to handle 10 million DAU and 500 PB of metadata.

### Selection of Alternatives (SWOT Analysis)

**Alternative 1: Block-Level De-duplication**
* **Strengths**: Extremely effective at saving space by storing only one instance of identical blocks across the entire system.
* **Weaknesses**: Increased metadata complexity; the system must maintain a global hash map of all blocks to ensure versions point to the correct shared data.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

In this step, we will apply the design concepts identified in Step 4 the software elements to refine chosen in Step 3 in order to create structures (module, component-and-connector, allocation):

### 1. Software Element: Block Server
* **Instantiating elements**: Refine the **Block Server Module** to support delta sync. When a file is modified, only modified blocks are synced instead of the whole file, only modified blocks are transferred to cloud storage.
* **Establish relationships between elements**: Blocks flow sequentially through the sub-components before being sent to Cloud Storage.

### 2. Software Element: Metadata DB Cluster
* **Instantiating elements**: Instantiate a **Master-Slave** cluster with **Database Sharding** logic.
* **Associating responsibilities and identifying properties**:
    * **Master Node**: Handles all metadata writes and updates to ensure **Strong Consistency**.
    * **Slave Nodes**: Handle read queries to scale throughput for 10M DAU.
    * **Sharding Logic**: Partitions data based with consistent hashing across multiple physical database instances.
* **Establish relationships between elements**: Synchronous replication between Master and Slaves.

### 3. Software Element: Metadata Cache
* **Instantiating elements**: Instantiate a cache.
* **Associating responsibilities and identifying properties**:
    * Stores regularly used metadata to offload the database during peak loads.
    * Implements **cache invalidation** on database writes to maintain consistency.
* **Establish relationships between elements**: API Servers check the Cache before querying the DB Slaves.

### 4. Software Element: Cloud Storage
* **Instantiating elements**: Use of **Amazon S3 Standard** and **Amazon S3 Glacier**.
* **Associating responsibilities and identifying properties**:
    * **S3 Standard**: High-performance storage for frequently accessed "active" files.
    * **S3 Glacier**: Low-cost **Cold Storage** for infrequently used data, achieving **QAS-013** cost goals.
* **Establish relationships between elements**: Lifecycle policies trigger the migration from Standard to Glacier.

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

### 1. Module Viewtype Views

#### View: Decomposition View
* **Software Elements & Responsibilities**:
    * **Metadata Database Module**: Refined to handle 10M DAU and 500 PB of metadata.
        * **Sharding Manager**: Implements **Consistent Hashing** to distribute user metadata across multiple database instances.
        * **DB Access Module**: Refined to handle master-slave accesses
        * **Metadata Cache Module**: In-memory storage to offload the database and provide low-latency access to frequently used metadata.
* **Relationships**: This view uses **is-part-of** relationships to refine the internal logic of the storage and metadata layers.
* **Properties**: This decomposition ensures the system meets Capacity and Cost Reduction by isolating data based on access patterns.

#### View: Uses View
* **Software Elements & Responsibilities**:
    * **API Server**: Uses the **Metadata Cache** for fast lookups; if a cache miss occurs, it uses the **Metadata DB Slaves**.
    * **API Server**: Uses the **Metadata DB Master** for all write operations to maintain consistency.
    * **Metadata DB Master**: Uses the **Metadata Cache** to trigger **Cache Invalidation** after successful writes.
* **Relationships**: This view uses **depends-on** relationships to define the retrieval and update flows.
* **Properties**: The dependency chain is designed to minimize database load during peak periods.

### 2. Component-and-Connector Viewtype Views

#### View: Top-Level C&C
* **Software Elements & Responsibilities**:
    * **Metadata Cache**: Runtime component providing fast responses for hot data.
    * **DB Master/Slave Cluster**: Runtime instances managing the sharded metadata state.
    * **S3 Standard**: High-performance tier for active files.
    * **S3 Glacier**: Cost-optimized cold storage for inactive files.
* **Architectural Styles**: **Master-Slave** and **Sharded Data** for data consistency.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### Analysis of Current Design

* **QAS-005, QAS-008**: The implementation of a **Metadata Cache** and **Master-Slave Replication** significantly offloads the database. By serving "hot" metadata and distributing read requests across slave replicas, the system can sustain the peak load without degrading response times.
* **QAS-011 & C-1**: **Database Sharding** via consistent hashing provides a clear horizontal scaling path. This allows the metadata layer to grow linearly across multiple physical instances, accommodating the 500 PB storage footprint and 10 million DAU without hitting the vertical limits of a single database engine.
* **QAS-013**: The use of **S3 Standard** and **S3 Glacier** directly addresses the cost driver. Moving infrequently accessed data to cold storage allows for reduction in storage costs for a significant portion of the 500 PB data volume.
* **C-2**: The **Master-Slave** pattern ensures **Strong Consistency** by directing all write operations to a single master per shard. This prevents synchronization conflicts and ensures that the metadata state remains accurate across all user devices.
* **C-3**: The **Delta Sync** strategy in the Block Server ensures that only modified blocks are transferred. This minimizes egress/ingress traffic costs and reduces the processing load on servers during synchronization.
