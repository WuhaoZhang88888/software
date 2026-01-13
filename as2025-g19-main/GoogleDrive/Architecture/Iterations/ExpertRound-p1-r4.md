# Round 4

## Step 1: Review Inputs

**Purpose of the design round**: Finalize availability and resilience mechanisms by identifying and mitigating faults across all system components. This round hardens the system against crashes and external outages. High-availability and fault-tolerance are addressed last as a comprehensive identification of potential failures requires that all primary software elements have already been defined.

**Quality attribute scenarios**:
* **QAS-001**: Availability: System crash
* **QAS-002**: Availability: Storage failure
* **QAS-003**: Availability: Notification service failure

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is to establish resilience and high-availability mechanisms across the entire system.

**Architectural Drivers to Address**
**Quality attribute scenarios**:
* **QAS-001**: Availability: System crash
* **QAS-002**: Availability: Storage failure
* **QAS-003**: Availability: Notification service failure

## Step 3: Choose One or More Elements of the System to Refine

For this step the software elements to refine will be:

### Modules
* **Load Balancer Module**: Refined to include a Secondary Load Balancer and heartbeat logic to eliminate it as a single point of failure.
* **API Module**: Refined to ensure strict statelessness across all instances for seamless traffic redirection.
* **Block Server Module**: Refined to incorporate job redistribution logic to handle server failures during file processing.
* **Metadata Database Module**: Refined to include failover orchestration logic for master-slave transitions.
* **Metadata Cache Module**: Refined to support cache replication and replacement of failed nodes.
* **Notification Service Module**: Refined to support replicated instances and client-side reconnection logic.
* **Offline Queue Store Module**: Refined to incorporate queue replication to prevent loss of pending notifications.

### Components-and-Connectors
* **Load Balancer**: Refined into a Primary/Secondary pair.
* **Metadata DB Cluster**: Refined to include failover orchestration of master-slave replicas.
* **Metadata Cache**: Refined to include replication.
* **Notification Service**: Refined to include replication.
* **Offline Backup Queue**: Refined to include replication.
* **Cloud Storage**: Refined to utilize multi-region replication.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

### Architectural Tactics
* **Heartbeat**: Used for mutual monitoring between Load Balancers.
* **Redundant spare**: Applied to Load Balancer, Metadata DB and cache, API Server, Block Server, Notification Service and Queue.
* **Maintain multiple copies of computations**
* **State Resynchronization**: Clients re-establish long-poll connections upon server failure.

### Architectural Patterns
* **Master-Slave Replication**: Used for the Metadata DB to scale reads and ensure consistency during failover.
* **Stateless Service Pattern**: Applied to API servers to allow any instance to handle any request.
* **Multi-Region Replication**: Leveraged for Cloud Storage (S3) and Offline Backup Queues.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. Software Element: Load Balancer
* **Instantiating elements**: Primary Load Balancer and Secondary Load Balancer.
* **Associating responsibilities and identifying properties**:
    * **Heartbeat Monitoring**: The primary and secondary balancers monitor each other using a periodic signal.
    * **Failover**: If the primary fails (heartbeat lost), the secondary becomes active to pick up the traffic.
* **Establish relationships between elements**: Connected to each other via a dedicated heartbeat connector.

### 2. Software Element: API Server & Block Server (Stateless Redundancy)
* **Instantiating elements**: Replicated API Server and Block Server instances.
* **Associating responsibilities and identifying properties**:
    * **Job Redistribution**: If an API server fails, the Load Balancer redirects traffic to other available instances. If a block server fails, other servers pick up unfinished or pending jobs.
* **Establish relationships between elements**: Placed behind the Load Balancer.

### 3. Software Element: Metadata DB Cluster
* **Instantiating elements**: Master DB node and multiple Slave DB nodes.
* **Associating responsibilities and identifying properties**:
    * **Master Failover**: If the master is down, one of the slaves is promoted to act as the new master, and a new slave is provisioned.
    * **Slave Failover**: If a slave is down, other slaves handle read operations while a replacement is brought up.
* **Establish relationships between elements**: Synchronous replication between master and slaves to maintain strong consistency.

### 4. Software Element: Metadata Cache
* **Instantiating elements**: Multiple replicated cache nodes.
* **Associating responsibilities and identifying properties**:
    * **Continuity**: If one node goes down, data is still accessible via other nodes. A new cache server is brought up to replace the failed one.

### 5. Software Element: Notification Service
* **Instantiating elements**: Replicated Notification Service instances.
* **Associating responsibilities and identifying properties**:
    * **Connection Recovery**: If a server goes down, lost client connections must reconnect to a different server (state resynchronization).
* **Establish relationships between elements**: Maintains connections to clients and the Message Broker.

### 6. Software Element: Offline Backup Queue
* **Instantiating elements**: Multiple replicated message queues.
* **Associating responsibilities and identifying properties**:
    * **Persistence**: Queues are replicated multiple times to prevent data loss.
    * **Re-subscription**: If a queue fails, consumers re-subscribe to the backup queue.
* **Establish relationships between elements**: Acts as the buffer for the Notification Service.

### 7. Software Element: Cloud Storage (Multi-Region)
* **Instantiating elements**: Multi-region S3 Buckets.
* **Associating responsibilities and identifying properties**:
    * **Regional Resilience**: Buckets are replicated in different regions; if files are unavailable in one region, they are fetched from another.
* **Establish relationships between elements**: Accessed by the Block Server for persistence.

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

### 1. Module Viewtype Views

#### View: Decomposition View
* **Software Elements & Responsibilities**:
    * **Infrastructure Module**: Refined to include a high-availability load balancers, caches and queuesas well as heartbeat signals.
    * **API Server Module / Block Server Module**: Refined to include a job scheduling that redistributes unfinished tasks if a node fails.
    * **Metadata Database Module**: Refined with a **Failover Manager** submodule responsible for detecting master failure and promoting a slave.
    * **Metadata Cache Module**: Refined to support node replacement logic to provision new cache servers automatically.
    * **Notification Service Module**: Refined to include reconnection management to handle mass client re-subscriptions.
    * **Offline Queue Store Module**: Refined to manage queue replication.
* **Properties**: Modules are designed to be "failure-aware," meaning they include logic to detect when a collaborator is unreachable.

### 2. Component-and-Connector Viewtype Views

#### View: High-Availability (HA) C&C View
* **Software Elements & Responsibilities**:
    * **Load Balancer Pair**: Runtime instances (Primary and Secondary) providing the entry point of the system.
    * **API/Block/Notification Cluster**: Redundant nodes that can be swapped without losing work.
    * **Sharded DB Cluster**: Replicated Master-Slave sets for each shard.
    * **Replicated Cache/Queue**: Clustered infrastructure components.
* **Connectors**:
    * **Heartbeat Connector**: Periodic signal between Load Balancers.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

In this final iteration, the architecture is evaluated to ensure it fulfills the availability and resilience requirements defined.

### Analysis of Current Design

The design is analyzed against the high-priority availability scenarios:

* **QAS-001:** * The introduction of a **Secondary Load Balancer** with a **Heartbeat** signal removes the entry point as a single point of failure. By maintaining **stateless API and Block Servers**, the system ensures that the Load Balancer can redirect traffic to any healthy peer without session loss or data corruption. **Master-Slave Promotion** and **Metadata Cache Replication** allows the system to sustain node failures by fetching data from other replicas while automatically provisioning a replacement.
* **QAS-002:** The use of **Multi-region S3 Replication** and **S3 Glacier** guards against provider-level regional outages. If a file is unavailable in one region, the system transparently fetches it from a redundant region, masking the fault from the user.
* **QAS-003:** **Replicated Notification Servers** prevent total service loss, although a server failure will drop active long-poll connections. The **Reconnection Logic** allows millions of clients to re-establish connections with healthy servers over time. The **Replicated Offline Backup Queues** ensure that notification metadata is not lost if a queue node fails, as consumers can re-subscribe to a backup.
