# Round 4

## Step 1: Review Inputs

In this step, I am reviewing the architectural drivers specifically allocated for the final hardening of the system's resilience and availability.

### Purpose of the Design Round
To finalize availability and resilience mechanisms by identifying and mitigating faults across all system components, ensuring the system remains operational during internal or external failures.

### Primary Functional Requirements (User Stories)
* **Progressive Integration Check:** While no new User Stories are introduced in this round, the focus is on ensuring that all previously implemented features (File Upload, Download, Sync, and Sharing) remain available under failure conditions.

### Primary Quality Attribute (QA) Scenario Priorities
* **QAS-001: Availability (System Crash):** The system detects a crash of the Google Drive system and continues to provide service with 99.99% availability.
* **QAS-002: Availability (Storage Failure):** The system masks a Cloud Storage Provider failure and continues fetching files without data loss.
* **QAS-003: Availability (Notification Service Failure):** The system ensures users remain aware of file activities even if the primary Notification Service fails.

### Architectural Constraints
* **C-2: Security and Data Policies:** The system must continue to enforce strong consistency and encryption even during failover or recovery procedures.
* **Failure Handling Requirements:** Design strategies must address failures in Load Balancers, Block Servers, Cloud Storage, and Database nodes as defined in the case study.

## Step 2: Establish Goal for the Iteration by Selecting Drivers

In this iteration, we focus on transforming the existing architecture into a resilient, fault-tolerant system. We select drivers that represent the most critical failure modes identified in the case study and architectural requirements.

### Iteration Goal
The goal of this iteration is to design and integrate availability mechanisms—such as redundancy, health monitoring, and automated failover—to ensure the system remains operational despite component crashes or external provider outages.

### Architectural Drivers to Address

**Primary Quality Attribute Scenarios:**
* **QAS-001 (Availability):** Handle system crashes with 99.99% availability by detecting faults and maintaining service.
* **QAS-002 (Availability):** Mask Cloud Storage Provider (S3) failures to ensure continuous file access and zero data loss.
* **QAS-003 (Availability):** Maintain user awareness of collaborative activities even during a Notification Service failure.

**Relevant Constraints & Concerns:**
* **Failure Handling Strategies:** Implement the specific recovery patterns mentioned in the case study for Load Balancers, Block Servers, and Database masters/slaves.
* **C-2 (Security & Policy):** Ensure that availability mechanisms do not compromise strong consistency or data encryption.

---

## Step 3: Choose One or More Elements of the System to Refine

To achieve 99.99% availability (QAS-001) and handle specific component failures (QAS-002, QAS-003), we must refine the elements that govern traffic distribution, data processing, and state management.

### Elements to Refine

**Modules**
* **Infra::Load Balancer Module**: Refine to include health checks and secondary failover logic.
* **API Module (API Server & Block Server)**: Refine to ensure statelessness and task redistribution.
* **Metadata Database Module**: Refine the Sharding and Database Access modules to handle Master-Slave failover.
* **Notification Service Module**: Refine the Subscription Manager and Long Polling Handler to manage mass client reconnections.

**Components-and-Connectors**
* **Load Balancer (LB)**: Transition from a single instance to a redundant pair (Primary/Secondary).
* **Metadata DB Cluster**: Refine the connection between API/Block servers and the database to support automatic promotion of slave nodes.
* **S3 Standard Connector**: Refine the interaction with the Cloud Storage Provider to utilize cross-region replication.
* **Heartbeat Connector**: Introduce a new connector type for monitoring health between redundant components.

**Allocation Elements**
* **Deployment Nodes**: Ensure that redundant server instances (API, Block, NS) are distributed across different availability zones or regions to mitigate localized data center outages.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will select design concepts that provide the necessary resilience to satisfy QAS-001, QAS-002, and QAS-003.

### Architectural Tactics

**Availability Tactics**
* **Monitor (Heartbeat):** Used between the Primary and Secondary Load Balancers to detect failures instantly.
* **Redundancy (Active-Passive / Warm Spare):** Applied to the Load Balancer and Metadata DB Master to ensure a backup is ready to take over.
* **Redundancy (Active-Active):** Applied to API Servers and Block Servers; if one instance fails, the Load Balancer redistributes traffic to the remaining healthy instances.
* **Exception Handling:** Used within the Block Server and Notification Service to gracefully manage failed uploads or lost long-poll connections.
* **Transaction Recovery:** Applied to the Metadata DB to ensure ACID properties and strong consistency are maintained after a failover.

### Architectural Patterns

* **Failover Pattern:** A primary-backup strategy where a secondary node (Load Balancer or DB Slave) is promoted upon failure detection.
* **Stateless Service Pattern:** API and Block servers are designed to be stateless, allowing any instance to pick up unfinished jobs if another fails.
* **Data Replication Pattern:** S3 Cross-Region Replication (CRR) and DB Master-Slave replication to ensure data survives provider or node outages.

### Selection of Design Concepts: Alternatives and Trade-offs

| Concept | Pros | Cons |
| :--- | :--- | :--- |
| **Active-Passive (Warm Spare) for DB** | Ensures strong consistency; simpler to manage than Multi-Master. | Brief downtime during slave promotion (failover latency). |
| **Active-Active for API Servers** | High utilization; near-instant traffic redistribution; improves performance (QAS-004). | Requires a sophisticated Load Balancer to perform health checks. |
| **S3 Cross-Region Replication** | Protects against total regional disaster (QAS-002). | Increased storage cost and minor latency in data replication. |

**Decision:** We will adopt **Heartbeat monitoring** for the Load Balancer, **Active-Active redundancy** for application servers (API/Block), and **Master-Slave replication** for the Metadata Database to balance strong consistency with high availability.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

In this step, we apply the availability tactics and redundancy patterns to our system elements to eliminate single points of failure and meet QAS-001, QAS-002, and QAS-003.

### 1. Load Balancer (LB) Tier
* **Instantiating Elements**: We transform the single Load Balancer into a redundant pair consisting of a **Primary LB** and a **Secondary LB**.
* **Associating Responsibilities**: 
    * **Primary LB**: Handles all incoming HTTPS traffic from Web and Mobile clients.
    * **Secondary LB**: Monitors the Primary LB via a **Heartbeat**; it remains in a "warm" state, ready to take over the virtual IP address if the primary fails.
* **Relationships**: The two LBs share a heartbeat connector. The LB connects to multiple instances of API and Block servers.
* **Interfaces**: No changes to external REST/Binary interfaces, but a new internal **Heartbeat API** is established between LBs.

### 2. API & Block Server Tier (Active-Active)
* **Instantiating Elements**: We instantiate multiple stateless instances of **API Servers** and **Block Servers** across different Availability Zones.
* **Associating Responsibilities**: 
    * **Load Balancer**: Performs continuous health checks on each server instance.
    * **Server Instances**: Process requests independently. If an instance crashes, it stops responding to health checks, and the LB removes it from the rotation.
* **Relationships**: API/Block servers maintain stateless connections to the Metadata Cache and Metadata DB.
* **Interfaces**: Servers must provide a `/health` endpoint for the Load Balancer to query status.

### 3. Metadata Database Cluster (Master-Slave)
* **Instantiating Elements**: For each database shard, we instantiate one **Master DB node** and at least one **Slave DB node**.
* **Associating Responsibilities**: 
    * **Master Node**: Handles all write operations to ensure strong consistency.
    * **Slave Node**: Handles read operations and acts as a failover target. It continuously replicates data from the Master.
* **Relationships**: Master and Slave nodes utilize a replication stream. If the Master fails, a Slave is promoted to Master.
* **Interfaces**: The **Database Access Module** must be configured with logic to route writes to the current Master and reads to Slaves.

### 4. Cloud Storage (S3) Integration
* **Instantiating Elements**: Configure **S3 Cross-Region Replication (CRR)**.
* **Associating Responsibilities**: 
    * **Primary Region**: Serves standard upload/download requests.
    * **Secondary Region**: Asynchronously receives replicated blocks. The Block Server can failover to this region if the primary S3 bucket is unreachable.
* **Relationships**: Managed by the Cloud Storage Provider; the system relies on provider-level SLA for masking faults.
* **Interfaces**: Use the **S3 API** with multi-region endpoint support.

### 5. Notification Service Resilience
* **Instantiating Elements**: Multiple **Notification Service Instances** and a replicated **Offline Backup Queue**.
* **Associating Responsibilities**: 
    * **NS Instances**: If one fails, clients automatically reconnect to another instance using the long-polling protocol.
    * **Offline Queue**: Replicated multiple times to ensure pending notifications are not lost during a node crash.
* **Relationships**: Instances subscribe to the Message Broker.
* **Interfaces**: Client-side **Notification Listener** must implement exponential backoff for reconnections.

## Step 6: Sketch Views and Record Design Decisions

In this final design iteration, we preserve the structural changes made to ensure the system meets its 99.99% availability target and handles various failure modes.

### 1. Component-and-Connector (C&C) View: High Availability Tiering
This view illustrates the redundant components and the heartbeat/failover mechanisms implemented to satisfy **QAS-001** and **QAS-002**.

* **Software Elements & Responsibilities:**
    * **Primary/Secondary LB:** The Primary LB handles all incoming HTTPS traffic, while the Secondary LB monitors the primary via a heartbeat to take over if it fails.
    * **API/Block Server Instances (Active-Active):** Stateless compute nodes that process metadata and file streams; the Load Balancer redistributes traffic if an instance fails.
    * **Metadata DB (Master/Slave):** Provides persistent, ACID-compliant storage; if the Master fails, a Slave is promoted to act as the new Master.
    * **S3 Standard/Glacier:** Durable object storage that uses cross-region replication to guard against data loss and ensure availability.

* **Relationships:**
    * **Heartbeat Connector:** Established between Load Balancers for immediate failure detection.
    * **Replication Stream:** Connects Master and Slave DB nodes to maintain strong consistency and data durability.

* **Architectural Styles:**
    * **Active-Passive (Warm Spare):** Applied to the Load Balancer pair and Database Master/Slave shards.
    * **Active-Active:** Applied to the API and Block Server tiers to ensure horizontal scalability and fault tolerance.

### 2. Allocation View: Deployment (Multi-Zone/Multi-Region)
This view shows how software elements are distributed across physical infrastructure to mitigate localized outages.

* **Deployment Mapping:**
    * **Compute Instances:** API, Block, and Notification Service instances are distributed across multiple Availability Zones to prevent single points of failure.
    * **Database Nodes:** The Master node is placed in one zone, with Slaves in a different zone for geographical redundancy.
    * **Storage:** Files are replicated in two separate geographical regions via S3.

---

### Record of Design Decisions

| Driver | Chosen Solution | Rationale | Trade-offs |
| :--- | :--- | :--- | :--- |
| **QAS-001** (System Crash) | **Heartbeat & Failover** | Monitors health between redundant Load Balancers; promotes the secondary LB if the primary fails to maintain 99.99% availability. | Brief failover latency during the IP address transition. |
| **QAS-001** (Server Crash) | **Active-Active Stateless Servers** | Distributes traffic to multiple instances; the Load Balancer removes failing instances from rotation automatically. | Requires stateless service design and continuous health check monitoring. |
| **QAS-002** (Storage Failure) | **S3 Cross-Region Replication** | Ensures data remains accessible and no data loss occurs even if a cloud storage region fails. | Increased storage costs and minor replication latency. |
| **QAS-003** (Notification Failure) | **Replicated Offline Queues** | Ensures mutation events are saved in multiple queues so clients can sync changes once back online. | Complexity in managing re-subscriptions if a queue node fails. |
| **C-2** (Strong Consistency) | **Master-Slave DB Promotion** | Promotes a slave to master to ensure the system continues providing strong consistency without manual intervention. | Write operations may experience a brief pause during the election of a new master. |

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

In this final step of the round, we analyze the current state of the architecture against the availability and resilience drivers to ensure the design purpose has been achieved.

### Analysis of Current Design

* **QAS-001 (System Crash):** The implementation of **Heartbeat** monitoring between redundant **Load Balancers** and the use of **Active-Passive failover** ensures the system's entry point maintains 99.99% availability by detecting and masking faults.
* **QAS-001 (Server Failure):** By utilizing **Active-Active stateless instances** for API and Block Servers, the system can lose nodes without service interruption, as the Load Balancer redistributes traffic to healthy instances.
* **QAS-002 (Storage Failure):** The integration of **Amazon S3 with Cross-Region Replication (CRR)** ensures that data remains accessible and zero data loss occurs even during regional outages or provider-level failures.
* **QAS-003 (Notification Service Failure):** Replicating the **Offline Backup Queue** protects mutation events, ensuring collaborators remain aware of updates even if primary notification nodes crash.
* **Strong Consistency (C-2):** The **Master-Slave promotion** strategy for the Metadata DB ensures that even during a failover, a single write-master is maintained to prevent data corruption or inconsistent views across devices.

### Review of Iteration Goal and Achievement of Design Purpose

| Design Purpose | Status | Evidence |
| :--- | :--- | :--- |
| **Establish 99.99% Availability** | **Completely Addressed** | Redundancy and monitoring are implemented at every tier (LB, App Servers, DB, Storage). |
| **Mask Storage Failures** | **Completely Addressed** | S3 cross-region replication and multi-region endpoints are integrated into the Block Server logic. |
| **Ensure Notification Persistence** | **Completely Addressed** | Replicated Offline Backup Queues protect mutation event data during service outages. |
| **Maintain System Security** | **Completely Addressed** | Redundancy mechanisms operate without compromising HTTPS/TLS or data-at-rest encryption. |
