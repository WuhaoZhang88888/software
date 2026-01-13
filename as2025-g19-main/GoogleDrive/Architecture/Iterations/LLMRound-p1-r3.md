# Round 3

## Step 1: Review Inputs

**Purpose of the design round**: 
* Establish non-priority functionalities for notifications. 
* Optimize the system for extreme operational conditions and economic sustainability.
* Ensure the architecture remains stable during peak periods.

**The primary functional requirements**:
* **US-2.2: Real-time File Notifications**: As a Registered User, I want to receive a notification when a file is edited, deleted, or shared with me so that I am aware of activities and updates from collaborators.

**The primary quality attribute (QA) scenarios**:
* **QAS-010 (Performance)**: Edit, delete, or share a file with another user results in a notification with a latency measure in the order of minutes.
* **QAS-005 (Performance)**: Upload or modify a file during peak mode (480 QPS) with a latency of 6 seconds for small files and 12 seconds for big files.
* **QAS-008 (Performance)**: Download file or list file revisions during peak mode (480 QPS) with a latency of 6 seconds for small files and 12 seconds for big files.
* **QAS-011 (Modifiability)**: System must handle 10 million Daily Active Users (DAU) where cost increases linearly with compute resources.
* **QAS-013 (Modifiability)**: Reduce storage cost by migrating infrequently used files to lower-cost storage, decreasing cost for migrated data by at least 50%.

**Any constraints**:
* **C-1: Storage and Capacity Boundaries**: Handle 500 PB total storage, 10 GB file limits, and 10 GB per-user quotas.
* **C-2: Security and Data Policies**: Enforce strong consistency.
* **C-3: Interface and Operational Constraints**: Support Mobile (iOS/Android) push services and minimize traffic usage.

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**
* The goal of this iteration is to design the notification subsystem and implement storage optimization strategies to handle massive scale and reduce operational costs.

**Architectural Drivers to Address**
* **User Stories**:
    * **US-2.2**: Real-time File Notifications.
* **Quality Attribute Scenarios**:
    * **QAS-010**: Performance: Normal Notification (order of minutes latency).
    * **QAS-005**: Performance: Peak Upload (480 QPS).
    * **QAS-008**: Performance: Peak Download (480 QPS).
    * **QAS-011**: Modifiability: Capacity Handling (10M DAU).
    * **QAS-013**: Modifiability: Cost Reduction (Cold storage migration).
* **Constraints**:
    * **C-1**: Storage and Capacity Boundaries (500 PB / 10 GB limits).
    * **C-2**: Security and Data Policies (Strong consistency).
    * **C-3**: Interface and Operational Constraints (Mobile Push / Minimize traffic).

## Step 3: Choose One or More Elements of the System to Refine

For this step, the software elements to refine will be the existing system itself to incorporate high-scale components and specialized services for notification and optimization.

**Modules**
   * **Notification Module**: To be refined into a dedicated service for managing real-time alerts.
   * **API Module**: To be refined to include logic for cold storage management.
   * **Client App Module**: To be refined to handle long-polling and push notification reception.
   * **Metadata Database Module**: To be refined to include metadata caching for high-traffic scenarios.

**Components-and-Connectors**
   * **Notification Service**: A new component acting as a publisher/subscriber system.
   * **Offline Backup Queue**: A new component to store notification info for offline clients.
   * **Metadata Cache**: A new component to optimize retrieval speeds during peak traffic.
   * **Cold Storage**: A new external storage tier for infrequently used data.
   * **Long Polling Connector**: To be established between the Client and Notification Service.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
   * **Resource Demand Management (Performance)**: Use of **Metadata Cache** to reduce the load on the Metadata DB during peak traffic (QAS-005, QAS-008).
   * **Manage Sampling Rate (Performance)**: Use of **Long Polling** in the Notification Service to minimize unnecessary network traffic and overhead compared to constant polling (C-3).
   * **Reduce Storage Cost (Modifiability)**: Moving infrequently used data to **Cold Storage** (e.g., Amazon S3 Glacier) to achieve at least 50% cost reduction for that data (QAS-013).
   * **Increase Efficiency (Modifiability)**: **De-duplicate data blocks** by eliminating redundant blocks across accounts using hash values (C-1).

**Architectural patterns**
   * **Publisher-Subscriber**: To implement the **Notification Service**, ensuring that file mutations (edits/shares) are broadcast to all relevant and authorized client devices (US-2.2).
   * **Caching Pattern**: Implementing a **Metadata Cache** layer to store frequently accessed file information, ensuring high-speed retrieval during surges (QAS-011).
   * **Tiered Storage Pattern**: Segregating data into "Hot" (S3) and "Cold" (Glacier) tiers based on access frequency to optimize economic sustainability (QAS-013).

**Reference architectures**
   * **Cloud-Native Storage Architecture**: Leveraging managed services for pub/sub (e.g., SNS/SQS) and hierarchical storage to meet the 500 PB scale (C-1).

---

**Given the selection between the following alternatives:**

* **Alternative 1: WebSockets for Notifications**
    * **Pros**: Real-time bi-directional communication; lower latency than long polling.
    * **Cons**: Maintains many open connections, consuming significant server resources; Google Drive notifications are infrequent and not bi-directional, making this "overkill".
* **Alternative 2: Long Polling for Notifications**
    * **Pros**: Easier to implement on various platforms; handles infrequent, non-bi-directional notifications efficiently; less resource-intensive for the specific Google Drive use case.
    * **Cons**: Slightly higher latency than WebSockets.
* **Selection**: **Alternative 2 (Long Polling)** is chosen because communication is not bi-directional and notifications are infrequent, aligning with the goal to minimize traffic usage (C-3).

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

In this step, we apply the design concepts from Step 4 to create the necessary structures for notifications and high-scale performance.

1. **Software Element: Notification Service**
   * **Instantiating elements**: Create a specialized service dedicated to handling real-time push events and long-polling connections.
   * **Associating responsibilities and identifying properties**:
     * Maintains active long-poll connections from online clients.
     * Triggers mobile push notifications via APN/FCM when metadata changes occur.
     * Acts as a publisher-subscriber hub for file mutation events.
   * **Establish relationships between elements**: Receives triggers from the **API Server** after successful metadata updates and sends signals to **Client Instances**.
   * **Designing interfaces**:
     * `GET /notifications/subscribe`: Long-polling endpoint for clients to wait for changes.

2. **Software Element: Metadata Cache**
   * **Instantiating elements**: Deploy an in-memory caching layer (e.g., Redis) between the API Servers and the Metadata DB.
   * **Associating responsibilities and identifying properties**:
     * Stores frequently accessed metadata (hot data) to reduce DB read latency.
     * Supports high QPS during peak traffic modes (480 QPS).
   * **Establish relationships between elements**: API Servers check the cache before querying the Metadata DB; writes to the DB trigger cache invalidation.
   * **Designing interfaces**: Internal key-value lookups based on `file_id` or `user_id`.

3. **Software Element: Cold Storage**
   * **Instantiating elements**: Integrate a low-cost storage tier like Amazon S3 Glacier.
   * **Associating responsibilities and identifying properties**:
     * Stores blocks that have not been accessed for a long period (inactive data).
     * Ensures at least a 50% reduction in storage costs for migrated data.
   * **Establish relationships between elements**: The **Block Server** or a background migration job moves data from S3 to Cold Storage.
   * **Designing interfaces**: Internal migration API to move data between "Hot" and "Cold" buckets.

4. **Software Element: Offline Backup Queue**
   * **Instantiating elements**: Implement a persistent message queue.
   * **Associating responsibilities and identifying properties**:
     * Buffers notifications for clients that are currently offline.
     * Delivers queued updates immediately once the client establishes a connection.
   * **Establish relationships between elements**: Receives messages from the Notification Service when a recipient is unreachable.

## Step 6: Sketch Views and Record Design Decisions

In this step, we update the architectural views to incorporate the notification service, caching, and storage optimization strategies.

### 1. Module viewtype views:

**View: Updated Decomposition View**
* **Notification Module**: New module responsible for publisher-subscriber logic and managing push alerts.
* **Metadata Cache Module**: New module providing high-speed in-memory access to hot metadata.
* **Cold Storage Interface**: Module logic within the API/Block server to handle migration to low-cost storage.
* **Offline Queue Module**: Manages notification buffering for disconnected devices.

**Decision: Add Notification Service**
* **Driver**: US-2.2 (Real-time notifications), QAS-010 (Notification latency).
* **Chosen Solution**: Implementation of a dedicated Notification Service using Long Polling.
* **Rationale**: Long polling is ideal for infrequent, server-to-client notifications while minimizing traffic compared to WebSockets in this specific use case.
* **Trade-offs**: Higher latency than WebSockets, but lower server overhead for millions of dormant connections.

### 2. Component-and-connector viewtype views:

**View: System C&C View (Updated)**
* **Component: Notification Service**: Manages long-polling sessions and APN/FCM triggers.
* **Component: Metadata Cache**: Placed between API Servers and Metadata DB.
* **Component: Cold Storage (Glacier)**: Added as an external data sink for inactive blocks.
* **Connector: Long Polling**: Encrypted HTTP connection between Client and Notification Service.

**Decision: Metadata Caching Strategy**
* **Driver**: QAS-011 (10M DAU), QAS-005/QAS-008 (Peak Performance).
* **Chosen Solution**: In-memory Metadata Cache (e.g., Redis).
* **Rationale**: Reduces Metadata DB read pressure by serving hot file info from RAM, essential for meeting peak QPS requirements.
* **Trade-offs**: Complexity in maintaining cache-database consistency; requires "Invalidate on Write" strategy.

### 3. Allocation viewtype views:

**View: Deployment View (Updated)**
* **Notification Cluster**: Distributed nodes to handle millions of long-poll connections.
* **Cache Cluster**: Replicated in-memory nodes for high availability.
* **Cold Storage Tier**: Logical allocation of data to cheaper geographical regions/tiers.

**Decision: Tiered Storage Migration**
* **Driver**: QAS-013 (Reduce storage cost by 50%).
* **Chosen Solution**: Automated migration to Cold Storage (e.g., S3 Glacier).
* **Rationale**: Significantly reduces the 500 PB storage footprint cost for data that hasn't been accessed for months.
* **Trade-offs**: Retrieval from cold storage is not instantaneous (latency increase for old files).

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

In this final step of the iteration, we evaluate the design against the established goals for scale, notifications, and cost optimization.

### Analysis of Iteration Goal Achievement
* **US-2.2 (Real-time Notifications)**: Addressed through the instantiation of the **Notification Service** using the **Publisher-Subscriber** pattern and **Long Polling** to inform clients of file mutations.
* **QAS-010 (Notification Performance)**: Long polling ensures that notifications are delivered with latency in the order of minutes, meeting the requirement for non-bi-directional, infrequent updates.
* **QAS-005 & QAS-008 (Peak Performance)**: The addition of the **Metadata Cache** (Resource Demand Management tactic) allows the system to handle 480 QPS by serving hot data from memory, shielding the Metadata DB from direct load during surges.
* **QAS-011 (Capacity Handling)**: Scalability for 10 million DAU is supported by the stateless nature of the **API Servers** and the load distribution provided by the **Load Balancer**.
* **QAS-013 (Cost Reduction)**: The implementation of the **Tiered Storage Pattern** (migrating data to **Cold Storage**) directly addresses the 50% cost reduction goal for inactive data blocks.
* **C-3 (Traffic Minimization)**: **Delta Sync** (only transferring modified blocks) and **Compression** tactics are applied to minimize network bandwidth usage.

### Review of Design Purpose
* The design now includes a robust mechanism for synchronization awareness and the infrastructure required to sustain a global, multi-petabyte file storage service economically.
* The combination of **Strong Consistency** (via RDBMS) and **High Availability** (via service replication and caching) ensures a reliable user experience under extreme load.
