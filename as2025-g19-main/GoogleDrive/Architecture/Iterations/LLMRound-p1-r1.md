# Round 1

## Step 1: Review Inputs

**Purpose of the design round**: The goal of this round is to establish the fundamental structure of the system to support core file storage and retrieval operations. This includes ensuring that security and basic performance are treated as primary concerns from the outset.

**The primary functional requirements**:
* US-1.1: File Upload: Users must be able to upload files up to 10 GB from their devices to the cloud.
* US-1.2: File Download: Users must be able to download files from the cloud to their local devices.

**The primary quality attribute (QA) scenarios**
* QAS-014 (Security: Content Integrity): Ensure no unauthorized modifications occur during upload/modify attempts.
* QAS-015 (Security: Content Confidentiality): Ensure only authorized owners can download files.
* QAS-016 (Security: Traffic and Storage Protection): Protect data in transit and at rest so intercepted data is unreadable.
* QAS-004 (Performance: Normal Upload): Handle 240 QPS with latencies between 3 and 6 seconds.
* QAS-007 (Performance: Normal Download): Handle 240 QPS with latencies between 3 and 6 seconds.

**Any constraints**:
* C-1 (Storage/Capacity): Individual files are capped at 10 GB; users have a 10 GB free quota.
* C-2 (Security/Policies): All files must be encrypted, and API communication must use HTTPS/SSL.
* C-3 (Interface/Operations): Support for Mobile (iOS/Android) and Web; requirement for simple and resumable upload mechanisms.

## Iteration 1
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is to define the high-level functional decomposition and the core communication patterns required to enable secure, performant file uploads and downloads for the Google Drive system. We will focus on the "Happy Path" for core operations while baking in the mandatory security and storage constraints defined in Step 1.

**Architectural Drivers to Address**:  
* Primary User Stories:
    * US-1.1: File Upload (supporting both simple and resumable types).
    * US-1.2: File Download.

* Quality Attribute Scenarios (QAs):
    * QAS-016: Security: Traffic and Storage Protection (HTTPS and encryption at rest).
    * QAS-004 & QAS-007: Performance: Normal Upload/Download (managing 240 QPS).

* Constraints:
    * C-1: 10 GB file size limit.
    * C-2: Mandatory encryption and HTTPS communication.
    * C-3: Support for Resumable Uploads.

## Step 3: Choose One or More Elements of the System to Refine

For this step the software elements to refine will be:

**Modules**
   -

- The Google Drive System (Global System): We will refine the system itself by decomposing it into its primary functional modules.
- File Management Module: Responsible for the logic of organizing and identifying file objects.
- Security Module: Responsible for the cross-cutting concerns of encryption and authentication.

**Components-and-Connectors**
   -

- API Gateway / Load Balancer: The entry point for all client requests (Web/Mobile) to ensure HTTPS termination and traffic distribution.
- Block Servers: Components responsible for handling the heavy lifting of file processing (chunking, compression, and encryption).
- API Servers: Stateless components that handle metadata management and user authentication.
- Metadata Storage: A persistent store for file information and user records.
- Object Storage (S3): The external physical persistence layer for actual data blocks.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
   -

- Authenticate Actors: Used to satisfy QAS-014 and QAS-015 by ensuring only authorized users can upload or access files.
- Encrypt Data: Applied to satisfy QAS-016 and C-2 for both data in transit (HTTPS/SSL) and data at rest.
- Manage Resources (Load Balancing): Used to achieve the performance requirements of QAS-004 and QAS-007 (240 QPS) by distributing traffic across multiple API servers.
- De-duplication: Employed as a tactic to manage storage capacity (C-1) by identifying and eliminating redundant data blocks before storage.
- Compression: Used to reduce bandwidth usage and improve performance during upload and download flows.

**Architectural patterns**
   -

- Client-Server: The fundamental pattern for the interaction between mobile/web clients and the cloud system.
- Microservices/Decomposition: Splitting the system into specialized services such as Block Servers for file processing and API Servers for metadata management to allow independent scaling.
- Layers Pattern: Organizing the internal logic into presentation, business, and data layers to manage complexity and modifiability.

**Reference architectures**
   -

- Cloud-based Object Storage Architecture: Utilizing a pattern similar to systems using Amazon S3 for physical persistence and a relational database for metadata management.

Given the selection between the following alternatives:

| Alternative | Pros | Cons |
|-------------|------|------|
|Alternative 1|Direct Client-to-S3 Upload,Faster upload speed as it bypasses an intermediate server; reduces load on internal infrastructure.|Logic for chunking, compression, and encryption must be implemented on all client platforms (iOS, Android, Web), increasing maintenance effort and security risks.|
|Alternative 2| Upload via Block Servers.|Centralizes heavy processing (chunking, encryption, compression); more secure as clients do not handle encryption logic.","Adds an extra hop in the network, potentially increasing latency compared to direct uploads.|

Chosen Solution: Alternative 2 (Upload via Block Servers). Rationale: Centralizing the processing logic in the Block Servers ensures consistency across all platforms and provides a more robust security posture, which is a primary concern for this round. The performance requirements (QAS-004) can still be met through scaling the Block Servers horizontally.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

In this step, we will apply the design concepts identified in Step 4 the software elements to refine chosen in Step 3 in order to create structures (module, component-and-connector, allocation):

1. Software Element: API Servers
   - Instantiating elements: These are a fleet of stateless servers positioned behind a Load Balancer.
   - Associating responsibilities and identifying properties
        - Handle user authentication and authorization (satisfying QAS-014 and QAS-015).
        - Manage file metadata (name, size, path, status) in the Metadata DB.
        - Coordinate the "Add File" flow by initiating entries in the database and updating upload status to "pending" or "uploaded".
        - Provide the API endpoints for listing file revisions.
   - Establish relationships between elements
        - Communicate with the Metadata DB for CRUD operations on file records.
        - Trigger callbacks from Cloud Storage to update file status.
   - Designing interfaces
        - POST /v1/files/upload: Initiates metadata entry and returns upload instructions.
        - GET /v1/files/download: Provides metadata and block locations for file retrieval.

2. Software Element: Block Servers
    - Instantiating elements: A specialized cluster of processing nodes dedicated to high-bandwidth data handling.
    - Associating responsibilities and identifying properties
        - Chunking: Split files into smaller blocks (essential for the 10 GB file limit in C-1).
        - Compression: Reduce block size to optimize bandwidth (QAS-004).
        - Encryption: Encrypt blocks before sending to storage (satisfying C-2 and QAS-016).
        - Upload/Download: Transfer processed blocks to and from the Cloud Storage Provider.
    - Establish relationships between elements
        - Receive raw data streams from Clients.
        - Persist encrypted blocks into Amazon S3 (Cloud Storage).
    - Designing interfaces
        - Internal streaming interface for processing data chunks.
        - Resumable upload state management to satisfy C-3.


3. Software Element: Metadata Database (DB)
    - Instantiating elements: A relational database (RDBMS) to ensure strong consistency.
    - Associating responsibilities and identifying properties
        - Store schema-based information for User, File, Block, and Device.
        - Maintain Strong Consistency for file versions, ensuring users always see the latest data.
    - Establish relationships between elements
        - Provides data to API Servers for metadata requests.
    - Designing interfaces
        - SQL-based interface for complex queries and transactional updates.

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

1. Module viewtype views:
   - View- Decomposition View: The system is decomposed into functional modules to manage complexity and satisfy the primary functional requirements (US-1.1, US-1.2).
    - Decision- Client App (Web/Mobile): Manages user interface and initiates upload/download requests.
    - Decision- API Services: Handles non-data-intensive tasks like authentication (QAS-014, QAS-015), metadata management, and user profile updates.
    - Decision- Block Services: Performs heavy data processing, including chunking (for 10GB limit), compression, and encryption (C-2, QAS-016).
    - Decision- Metadata DB Module: Encapsulates data access logic for the relational metadata store.

2. Component-and-connector viewtype views:
    - View- Global C&C View: This view shows the runtime interaction between components to satisfy performance (QAS-004, QAS-007) and security requirements.
    - Decision- Load Balancer: Distributes incoming HTTPS traffic to API and Block servers (QAS-004, QAS-007).
    - Decision- API Servers (Stateless): Scalable compute nodes for metadata and authorization.
    - Decision- Block Servers: Active processing units that stream data chunks to Cloud Storage.
    - Decision- S3 Storage (External): The persistent object store for encrypted file blocks.
    - Decision- Metadata DB: The "Source of Truth" for file status and versions, ensuring strong consistency (C-2).

3. Allocation viewtype views:
    - View- Deployment View: This view maps software elements to physical/cloud infrastructure to ensure reliability and scalability.
    - Decision- Regional API/Block Clusters: Deployed in multiple zones to ensure availability and performance.
    - Decision- Master-Slave DB Replication: Ensures data durability and supports read scaling.
    - Decision- Cross-Region S3 Replication: Protects against regional storage outages (QAS-002).

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### Review of Iteration Goal and Achievement
The primary goal of this round was to establish a fundamental structure for secure and performant file uploads and downloads.

* **Core Functionality**: **US-1.1 (File Upload)** and **US-1.2 (File Download)** are successfully addressed through the separation of **API Servers** (metadata management) and **Block Servers** (data processing).
* **Security Compliance**: **C-2 (Encryption and HTTPS)** and quality scenarios **QAS-014**, **QAS-015**, and **QAS-016** are satisfied by enforcing HTTPS at the Load Balancer, authenticating users at the API layer, and centralizing encryption/compression in the Block Servers before data reaches physical storage.
* **Performance Targets**: **QAS-004 (Normal Upload)** and **QAS-007 (Normal Download)** are managed through horizontal scaling of stateless API and Block Servers, supported by a Load Balancer to handle the targeted 240 QPS.
* **Operational Constraints**: **C-1 (10 GB limits)** and **C-3 (Simple and Resumable uploads)** are addressed via the chunking logic in Block Servers and persistent status tracking in the Metadata DB.


### Design Analysis and Adjustments
* **Consistency**: The selection of a relational database (RDBMS) for metadata ensures the **strong consistency** mandated by **C-2** and facilitates ACID-compliant updates for file versions.
* **Scalability**: Decoupling the database and storage from the web servers removes single points of failure and allows for the independent scaling of compute and storage resources to meet future growth.
* **Operational Risks**: While centralizing processing in Block Servers ensures consistency, these components could become a performance bottleneck under peak traffic; Round 3 is specifically planned to address peak and overload performance scenarios.

## Iteration 2
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is to refine the internal logic of the Block Servers and the interaction between the Client and API Servers to explicitly address data integrity, confidentiality, and the mechanics of resumable uploads.

**Architectural Drivers to Address**
* Primary User Stories:
    * US-1.1: File Upload (focusing on the Resumable Upload mechanism and Chunking).
    * US-1.2: File Download (focusing on Block Retrieval and file reconstruction).

* Quality Attribute Scenarios (QAs):
    * QAS-014: Security: Content Integrity (preventing unauthorized modification).
    * QAS-015: Security: Content Confidentiality (ensuring only owners can download).
    * QAS-016: Security: Traffic and Storage Protection (encryption logic).

* Constraints:
    * C-2: Strong consistency requirement and encryption policies.
    * C-3: Simple and resumable upload mechanisms.

## Step 3: Choose One or More Elements of the System to Refine

In this second iteration of Round 1, we move from the high-level system decomposition to refining the specific internal structures and protocols that govern how data is processed, stored, and protected. The focus shifts to the detailed design of the data processing pipeline and the metadata schema.

The following software elements are selected for refinement:

**Modules**
   -

- Block Services Module: This module will be refined to include the logic for file splitting (chunking), delta sync preparation, compression algorithms, and encryption routines.
- Metadata DB Schema: We will refine the data models for the `File_version` and `Block` tables to ensure they support strong consistency and provide a reliable map for file reconstruction.
- Client Upload/Download Manager: Refinement of the client-side logic responsible for managing the three-step resumable upload process and handling chunked downloads.

**Components-and-Connectors**
   -

- Block Servers: These components are refined to handle the runtime streaming of data blocks, managing temporary state for resumable uploads, and interfacing with the Cloud Storage provider.
- API Servers (Security Logic): Refinement of the middleware responsible for token-based authentication and authorization checks to satisfy integrity and confidentiality requirements.
- Metadata Cache: Introduction of a caching layer to store frequently accessed file metadata, reducing latency for the download flow.


## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
   -

- Integrity Verification (Checksums): Each file block will be assigned a unique hash value (e.g., SHA-256) stored in the metadata database to ensure content integrity.
- Encrypt Data (AES-256): To satisfy C-2 and QAS-016, we will use strong encryption for blocks at rest within the Block Servers before they are sent to S3.
- Resumable Upload Protocol: A state-based tactic where the server tracks uploaded bytes, allowing clients to resume from the last successful offset.
- Data De-duplication: At the block level, identical blocks (identified by hash) are stored only once to optimize storage capacity (C-1).
- Delta Sync: To optimize bandwidth and performance (QAS-004), the system will identify and upload only modified blocks of a file rather than the entire object.

**Architectural patterns**
   -

- 
- Broker Pattern: The API Server acts as a broker for the initial resumable upload request, providing the client with a specific endpoint (URL) for the Block Server.
- Pipe and Filter: The Block Server processes data through a sequence of filters: Chunking → Compression → Encryption → Storage.
- Master-Slave Replication: Applied to the Metadata DB to ensure that data remains accessible for download flows (US-1.2) even if the primary node fails.

We evaluated the placement of the chunking and encryption logic:

| Alternative | Pros | Cons |
| :--- | :--- | :--- |
| Alternative 1: Client-Side Chunking/Encryption | Reduces server CPU load; enhances "Zero-Knowledge" security posture. | Requires implementing complex logic on Web, iOS, and Android; client-side encryption is error-prone and harder to audit. |
| Alternative 2: Server-Side (Block Server) Processing | Centralized logic simplifies client development; ensures consistent compression and encryption standards across all devices. | Increases computational load on our infrastructure and increases network hop latency. |

Chosen Solution: Alternative 2 (Server-Side Processing via Block Servers).  
Rationale: Centralizing these complex operations ensures that security policies (C-2) and content integrity (QAS-014) are applied consistently regardless of the client platform. The 10 GB file limit (C-1) is more reliably managed through server-side chunking.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

1. Software Element: Block Servers (Refined)
   - Instantiating elements: These are realized as a set of processing nodes that implement a Pipe and Filter pattern for data ingestion.
   - Associating responsibilities and identifying properties
        - File Splitting (Chunking): Divide large files (up to 10 GB) into smaller, manageable blocks for storage.
        - Compression: Apply compression to blocks to optimize network bandwidth and storage efficiency.
        - Encryption: Use AES-256 to encrypt each block individually before it is persisted, satisfying security policies for data at rest.
        - Checksum Generation: Calculate a unique hash (e.g., SHA-256) for each block to ensure Content Integrity.
        - Resumable State Management: Maintain the offset and state of active uploads to allow clients to resume after interruptions.
   - Establish relationships between elements
        - Streams processed blocks directly to the Cloud Storage Provider (S3).
        - Sends block hash values and order information to the API Servers to update the Metadata DB.
   - Designing interfaces
        - `POST /v1/blocks/upload`: Streaming interface for accepting data chunks with an `upload_id` and `offset` for resumable logic.

2. Software Element: Metadata Database (Refined Schema)
    - Instantiating elements: A relational database schema designed to support file versioning and block-level mapping.
    - Associating responsibilities and identifying properties
        - File Table: Stores the latest file metadata and the overall `upload_status` ("pending", "uploaded").
        - File_version Table: Maintains a read-only history of file versions to support recovery and track changes.
        - Block Table: Stores the unique hash and the specific order of blocks required to reconstruct a file version.
        - Strong Consistency: Natively supports ACID properties to ensure all clients see the same file state simultaneously.
    - Establish relationships between elements
        - Integrated with **API Servers** for transactional updates during the upload completion callback.
    - Designing interfaces
        - Internal SQL schema defined with foreign key constraints between `File_version` and `Block` tables.

3. Software Element: API Servers (Security & Coordination)
    - Instantiating elements: Stateless compute nodes that enforce access control logic.
    - Associating responsibilities and identifying properties
        - **Authentication**: Validate user credentials via HTTPS/SSL before any file operation.
        - **Authorization**: Ensure the authenticated user has "owner" or "editor" permissions for a specific `file_id` (satisfying **QAS-015**).
        - **Upload Coordination**: Provide the client with the initial `resumable_url` and final status updates.
    - Establish relationships between elements
        - Validates device information against the `Device` table to ensure authorized access.
    - Designing interfaces
        - `POST /v1/files/upload?uploadType=resumable`: Initial request to retrieve the session URL.
        - `GET /v1/files/list_revisions`: Returns the history stored in the `File_version` table.

## Step 6: Sketch Views and Record Design Decisions

1. Module viewtype views:
   - View - Decomposition View: This view details the internal logic of the processing pipeline and the data structure required for file reconstruction.
   - Decision- Block Services Module: Implements the "Pipe and Filter" logic, containing sub-modules for Chunking (splitting 10GB files), Compression, AES-256 Encryption, and SHA-256 Checksum generation.
   - Decision- Metadata DB Schema: Organized into relational tables—`User`, `File`, `File_version` (read-only history), and `Block` (mapping hashes to file versions)—to support strong consistency.
   - Decision- Client Upload/Download Manager: Contains the logic to handle the three-step resumable upload protocol and the assembly of blocks upon download.

2. Component-and-connector viewtype views:
    - View - Resumable Upload & Integrity C&C View: This view illustrates the runtime interactions during a secure, resumable file upload.
    - Decision- API Server (Broker): Authenticates the user and provides a session-specific resumable URL for the Block Server.
    - Decision- Block Server (Processor): Receives data streams, manages the `upload_id` offset for interruptions, and executes the processing filters (Compress -> Encrypt -> Checksum).
    - Decision- Metadata Cache: Stores block hashes and file metadata to speed up subsequent download requests and de-duplication checks.
    - Decision- Cloud Storage (S3): Acts as the passive recipient of encrypted blocks from the Block Server.

3. Allocation viewtype views:
    - View - Deployment View (Refined)
    - Decision- Block Server Clusters: Deployed in high-compute instances to handle the CPU-intensive encryption and compression tasks for 10 GB file objects.
    - Decision- Relational DB Cluster: Deployed with a Master node for writes and Synchronous Slaves for reads to ensure the strong consistency required by C-2.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

In this final step of the second iteration, we evaluate the refined architectural design against the specific drivers related to data integrity, confidentiality, and resumable operations.

### Review of Iteration Goal and Achievement
The goal of this iteration was to refine the Block Servers and Metadata Schema to explicitly address security and operational efficiency for large files.

* Content Integrity (QAS-014): Achieved by implementing SHA-256 Checksums at the block level. Each block’s hash is stored in the metadata database, allowing the system to verify data hasn't been modified or corrupted.
* Content Confidentiality (QAS-015, QAS-016): Ensured through AES-256 Server-Side Encryption within the Block Servers. This ensures data is unreadable both in transit (via HTTPS) and at rest in S3.
* Resumable Uploads (C-3): The design now includes a specific 3-step protocol (retrieve URL, upload data, monitor/resume state) managed by the Block Servers and API Servers.
* Storage Efficiency (C-1): Refinement of thBlock Tab and the use oDe-duplicati anCompressi tactics help manage the 500 PB capacity and 10 GB user limits.
### Design Analysis and Adjustments
* Strong Consistency (C-2): The refinement of the Metadata DB schema (including `File_version` and `Block` tables) ensures that all devices see a consistent view of the file system. Relational ACID properties prevent conflicts during the status update from "pending" to "uploaded".
* Risk Mitigation: By choosing Server-Side Processing, we eliminated the risk of implementation inconsistencies across Mobile and Web platforms.
* Performance Trade-off: The inclusion of encryption and compression at the Block Server level increases CPU usage, but this is managed by horizontal scaling of the Block Server cluster to meet the 240 QPS target.

**Next Steps**
Round 1 is now complete. The fundamental structure for secure, consistent, and performant file handling is established. We are ready to move to Round 2, which focuses on Synchronization and Consistency (Cross-Device Sync and Collaborative Sharing).
