# Round 1

## Step 1: Review Inputs

**Purpose of the design round**: Establish the fundamental structure of the system to support core file storage and retrieval operations while ensuring that security and basic performance are treated as main concerns.

**The primary functional requirements**:
* US-1.1: File Upload
* US-1.2: File Download

**The primary quality attribute (QA) scenarios**
* QAS-014: Security: Content Integrity
* QAS-015: Security: Content Confidentiality
* QAS-016: Security: Protection
* QAS-004: Performance: Normal Upload
* QAS-007: Performance: Normal Download

**Any constraints**:
* C-1: Storage and Capacity Boundaries
* C-2: Security and Data Policies
* C-3: Interface and Operational Constraints

## Iteration 1
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this first iteration is to define the high-level functional structure of the Google Drive system. We will identify the primary modules and components required to support the end-to-end flow of uploading and downloading files.

**Architectural Drivers to Address**
* **User Stories**:
    * US-1.1: File Upload
    * US-1.2: File Download
* **Constraints**:
    * **C-1**: Storage and Capacity Boundaries (10 GB file limit).
    * **C-3**: Interface and Operational Constraints (support Web/Mobile).

## Step 3: Choose One or More Elements of the System to Refine

Since this is the first iteration of the system, we begin by selecting the highest-level element—the system itself—for decomposition. This allows us to break the system down into the primary functional areas identified in our goals.

For this step the software elements to refine will be:

**Modules** 
* **Google Drive System**: This is the top-level module representing the entire application that we will now decompose into functional sub-modules.

**Components-and-Connectors**
* **Google Drive System**: At the runtime level, this represents the single logical entity that interacts with Users and the Storage.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
* **Split module**: Move non-cohesive responsibilities into separate modules.

**Architectural patterns**
* **Layers Pattern**: Organize the system into a clear hierarchy, separating user interaction, business logic, and persistence.
* **Client-Server Pattern**: Establish the foundation for mobile/web clients to talk to a centralized backend.

**Reference architectures**
* **Web Application Reference Architecture**: We will utilize a multi-tier reference model to provide a proven structure for scalable web and mobile backends.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. Software Element: Client Apps (Mobile/Web)
This element serves as the primary interface for users to interact with the Google Drive system, handling platform-specific presentation and initial logic.

* **Instantiating elements**:
    * **Module View**: This element decomposes into the **iOS App Module**, **Android App Module**, and **Web Application Module**.
    * **C&C View**: This represents the **Client App** (Mobile and Web) instances running on user-owned hardware.
* **Associating responsibilities and identifying properties**:
    * Provides the user interface for core features such as file browsing, selection, and drag-and-drop uploads.
    * Manages local device interactions, including file system access and native file picking.
* **Establish relationships between elements**:
    * Depends on the **Metadata Database** to populate the file explorer and get user infromation.
    * Communicates with the system via the **API Server** which is the entrypoint for ingestion and retrieval.
* **Designing interfaces**:
    * **User Interface (UI)**: The visual layer for user-system communication.

### 2. Software Element: API Server
As an intermediary, this element manages the requests of clients. It is the entrypoint for lifting data between clients and storage.

* **Instantiating elements**:
    * **Module View**: Sub-divided into a **File Manager**.
    * **C&C View**: Runtime instance of the **API server** executing on backend servers.
* **Associating responsibilities and identifying properties**:
    * Enforces the **10 GB individual file size limit** (C-1) and validates file types.
* **Establish relationships between elements**:
    * Acts as the **Intermediary** between **Client App** and the external **Cloud Storage Provider**.
* **Designing interfaces**:
    * Rest API: RESTful endpoints for communication with backend.
        * POST /v1/files/upload?type=simple
        * GET /v1/files/download/{file_id}

### 3. Software Element: Metadata Database
This element applies the **Cloud-based Object Storage Architecture** by separating file descriptions from file content.

* **Instantiating elements**:
    * **Module View**: Code modules responsible for managing the files include **Schema Module** and **Database Access Module**.
    * **C&C View**: A relational **Metadata Database** configured for persistent data management.
* **Associating responsibilities and identifying properties**:
    * Ensures strong consistency for all metadata operations.
    * Stores and indexes file and user information.
    * Maintains the logical integrity of the hierarchical directory structure.
* **Establish relationships between elements**:
    * Provides file metadata and hierarchical info to **Client Apps** for display and permission verification.
* **Designing interfaces**:
    * SQL queries

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

### 1. Module Viewtype Views
#### View: Decomposition View

* **Software Elements & Responsibilities**:
    * **Google Drive System**: The top-level system representing the complete application.
    * **Client App Module**: Manages platform-specific logic and user interface interactions.
        * **IOS App Module**: Specifically manages native interactions for iOS .
        * **Android App Module**: Specifically manages native interactions for Android.
        * **Web App Module**: Specifically manages native interactions for web browser.
    * **API Server**: Entrypoint of the system. Ingests user requests, serving as the intermediary to the storage provider.
        * **File Manager**: Specialized logic for handling file management.
    * **Metadata Database Module**: Manages user and file metadata.
        * **Schema Module**: Relational database schema defining tables and relations.
        * **Database Access Module**: Interface to obtain information from the database
* **Relationships**: This view uses **is-part-of** relationships, showing how the top-level system is refined into specialized functional units.
* **Properties**: Modules are logically separated to ensure that changes in platform-specific UI do not negatively impact core transfer logic.

#### View: Uses View

* **Software Elements & Responsibilities**:
    * **IOS/Android/Web App Module**: These modules use the backend services and database to perform any action.
    * **File Manager**: This module uses the Metadata Database Module to update file status.
    * **Metadata Database Module**: A foundational layer used by all other modules to store user and file information.
* **Relationships**: This view uses **depends-on** (or "uses") relationships to define the hierarchy of execution.
* **Properties**: The dependency graph is designed to be **acyclic** to ensure that the system remains testable and maintainable.

### 2. Component-and-Connector Viewtype Views

#### View: Top-Level C&C View
* **Software Elements & Responsibilities**:
    * **Client App**: As many instances as active users. Running application on user devices (web or mobile) that initiate transfers and metadata queries.
    * **API Server**: Instance acting as the Intermediary to process streams, enforce the 10 GB limit, and manage sessions.
    * **Metadata DB**: Persistent relational store.
    * **Storage**: External entity providing storage.
    * Connectors are not yet defined
* **Relationships**: Request-response interactions between clients and the backend; persistence interactions between the backend and data stores.
* **Properties**: The backend service acts as a stateless intermediary.
* **Architectural Styles**: **Client-Server**.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### 1. Analysis of the Current Design

* **Functionality (US-1.1, US-1.2)**: The decomposition into a **Client App**, **API Server** and **Metadata Database** successfully establishes a clear data path for both uploading and downloading content.
* **Constraints (C-1, C-3)**: 
    * The **File Manager** sub-module addresses the **10 GB file limit** requirements.
    * The **Client App** adresses into mobile and web applications.

Thus, the requirements for this first iteration are successfully implemented.


## Iteration 2 
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is to improve the system by introducing security mechanisms and refining the file transfer logic to support integrity and confidentiality.

**Architectural Drivers to Address**
* **Quality Attribute Scenarios**:
    * QAS-014: Content Integrity
    * QAS-015: Content Confidentiality
    * QAS-016: Traffic and Storage Protection
* **Constraints**:
    * C-1: Storage and Capacity Boundaries (10 GB user limit)
    * C-2: Security and Data Policies (Encryption / HTTPS)

## Step 3: Choose One or More Elements of the System to Refine

In this iteration, we refine the existing elements to integrate security controls (Authentication, Integrity, and Confidentiality).

For this step the software elements to refine will be:

**Modules**
* **Client App Module**: We are refining this module to incorporate authentication logic. This ensures that the apps can securely verify user identity before any file operations occur.
* **API Server**: We are refining this to handle content integrity and confidentiality as well as traffic protection and quota limitation.
* **Metadata Database Module**: We are improving the internal data structures to include security-related properties.

**Components-and-Connectors**
* **API Server**: This component is refined to act as a security intermediary, executing integrity verification and encryption.
* **Metadata DB**: We are refining this component to support new relational properties required for security.
* **Connectors (Client-to-System)**: We are refining the existing communication links to strictly enforce **HTTPS/TLS**, satisfying the requirement for traffic protection.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
* **Authenticate Actors**: This tactic is used to verify the identity of a user. It is essential to prevent unauthorized access to the system.
* **Authorize Actors**: This tactic ensures that an authenticated user has the necessary permissions to perform a specific action (like reading or writing a file). It is critical for maintaining integrity confidentiality at the resource level.
* **Encrypt Data (In Transit)**: This tactic protects data while it is moving across the network. It is required to satisfy traffic protection.
* **Encrypt Data (At Rest)**: This tactic renders stored data unreadable to unauthorized parties. It addresses storage protection, ensuring that even if physical storage is accessed, the content remains confidential.
* **Verify Integrity**: This tactic uses mathematical checksum to ensure that data has not been modified. It is the primary defense for content integrity during the ingestion and retrieval process.

**Architectural patterns**
* **Authenticator Pattern**: This pattern provides a centralized mechanism for identity verification, ensuring consistent security logic across different client types (Mobile/Web).
* **Pipe and Filter Pattern**: This pattern allows us to organize data processing as a sequence of independent steps. This is useful for security as it enables us to apply hashing and encryption in a predictable, modular sequence.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. Software Element: Client App Module
We are refining this module to incorporate identity management. It now relies on a specialized module for credential verification.

* **Instantiating elements**:
    * **Module View**: Refined to include an **Authentication Module** that serves the other sub-modules.
* **Associating responsibilities and identifying properties**:
    * **Authentication Module**: Responsible for verifying user credentials. Ensures that every request forwarded to the backend contains a valid identity token.
* **Establish relationships between elements**:
    * The **Authentication Module** is "used by" the **IOS**, **Android**, and **Web App** modules to gate-keep user access.
* **Designing interfaces**:
    * **Authentication Interface**: Method to login.

### 2. Software Element: API Server
This element is refined to propose security operations. We are adding wrapping modules for encryption and integrity verification.

* **Instantiating elements**:
    * **Module View**: Refined to include an **Encryption Module** and a **Validation Module**.
    * **C&C View**: These modules wrap the core transfer logic, acting as filters in the data path.
* **Associating responsibilities and identifying properties**:
    * **Encryption Module**: Handles **Encryption at Rest** by applying encryption to files before they are sent to the storage provider.
    * **Validation Module**: Responsible for **Integrity Verification** by generating a checksum during upload and verifying it during download to detect tampering.
* **Establish relationships between elements**:
    * The **Validation Module** communicates with the **Metadata Database** to store and retrieve file checksums.

## 3. Software Element: Metadata Database Module
We refine the internal structure of this module to handle "Authorize Actors" through relations and enforce the 10 GB user limit.

* **Instantiating elements**:
    * **Module View**: Refined to include **Authorization Module** that links an user to its files wia a workspace and a **Quota Manager**.
    * **C&C View**: A refined Metadata DB schema with specific tables for access control and storage quotas.
* **Associating responsibilities and identifying properties**:
    * **Authorization Module**: Manages the user possession of files using a workspace. It verifies if a User ID has access to a specific File ID.
    * **Quota Manager**: Tracks the sum of file sizes for each User ID. It verifies that a new upload will not exceed the 10 GB total limit per user before authorizing the file upload to proceed.
* **Establish relationships between elements**:
    * Provides both authorization and quota status to the **API Server** before it allows a download or upload to proceed.

### 4. Software Element: Connectors (Client-to-System)
* **Instantiating elements**: **HTTPS/TLS Connectors**.
* **Associating responsibilities**: Responsible for **Encryption in Transit**. All communication between the client modules and the backend must be encrypted.
* **Properties**: Strict enforcement of TLS 1.3 or higher.

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

### 1. Module Views

#### View: Decomposition View
This view defines the new modules that interact with the existing system:

* **Authentication Module**: Centralizes identity verification logic to ensure a single source of truth for both Mobile and Web platforms.
* **Encryption Module**: Encapsulates the logic for encryption and decryption of files.
* **Validation Module**: Manages the generation and verification of checksum for integrity checks.
* **Quota Manager**: Contains the business logic for calculating storage usage and enforcing the 10 GB per-user limit.
* **Authorization Module**: Contains the logic for file possession.

#### View: Uses View
This view defines how the new modules interact with each other and the existing system:

* **API Server** **uses** the **Authentication Module** to establish secure sessions before any file operations are permitted.
* **API Server** **uses** the **Quota Manager** to perform a check before initiating an upload.
* **API Server** **uses** the **Encryption Module** to protect file data bytes before they are persisted to external cloud storage.
* **API Server** **uses** the **Validation Module** to sign the file during upload and verify it during download for integrity purpose.
* **Validation Module** **uses** the **Metadata Database Module** to store and retrieve checksum for specific file versions.
* **Quota Manager** **uses** the **Metadata Database Module** to query and update the total storage consumption per user ID.

#### View: Data Model View
The following relational structures are added to the **Schema Module** to support authorization and quota enforcement:
| Table | Attributes | Relationship / Purpose |
| :--- | :--- | :--- |
| **User** | `User_ID (PK)`, `Username`, `Hashed_Password`, `Created_At` | Core users identity storage for authentication. |
| **Workspace** | `Workspace_ID (PK)`, `User_ID (FK)`, `Created_At` | User file space. |
| **File** | `File_ID (PK)`, `Workspace_ID (FK)`, `File_Name`, `File_Size`, `Relative_Path`, `Is_Directory`,`Checksum`,`Last_Modified`,`Created_At` | Logical file record and physical location pointer. |
| **Quota_Management** | `User_ID (FK)`, `Current_Used`, `Max_Limit` | One-to-One mapping to enforce the 10 GB limit. |

### 2. Component-and-Connector Viewtype Views

#### View: Top-Level C&C
* **Secure Connectors**: All connectors between **Client App** instances and the **API Server** are now strictly defined as **HTTPS/SSL**. This ensures that all traffic is protected in transit.
* **Internal Connectors**: Secure links are present between the **API Server** and the **Metadata DB**.

#### View: Pipe and Filter View
* **Filters**:
    1.  **Auth/Quota Filter**: The first filter verifies session validity and remaining 10 GB capacity.
    2.  **Validation Filter**: The middle gate generates/verifies the checksum.
    3.  **Encryption Filter**: The final gate handles ciphering/deciphering.
* **Pipes**: Secure data streams (Connectors) moving bytes from one operation to the next.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### 1. Analysis of the Current Design
* **Security: Content Integrity (QAS-014)**
    * **Analysis**: The **Validation Module** (acting as a filter in the pipeline) calculates a checksum during every upload. By storing this in the `File` table, the system creates a permanent "fingerprint." During download, the filter recalculates the hash and compares it against the stored value. If they differ, the system identifies the integrity breach and halts the transfer.
* **Security: Confidentiality (QAS-015)**
    * **Analysis**: The **Authentication Module** provides verified user identities before the **API Server** is authorized to begin data streaming.
* **Security: Protection in Transit and At Rest (QAS-016 & C-2)**
    * **Analysis**: For transit, all **Connectors** are strictly defined as HTTPS/TLS 1.3, making interception effectively impossible. For storage, the **Encryption Module** ensures that even if the physical cloud storage provider is compromised, the raw data remains unreadable.
* **Capacity: 10 GB User Limit (C-1)**
    * **Analysis**: The **Quota Manager** provides a centralized point of enforcement. By querying the `Quota_Management`, the system prevents transfers from starting if the file will exceed the miximum space.


## Iteration 3
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is to focus on the efficiency of the data movement, it will make the system performant in normal operations.

**Architectural Drivers to Address**
* **Quality Attribute Scenarios**:
    * QAS-004: Performance: Normal Upload
    * QAS-007: Performance: Normal Download
* **Constraints**:
    * C-3: Interface and Operational Constraints (simple/resumable uploads)

## Step 3: Choose One or More Elements of the System to Refine

To achieve the performance goals up to 10 GB files, we must refine the elements responsible for data movement. We are transitioning the architecture from a monolithic byte-stream to a block-based byte-stream.

For this step the software elements to refine will be:

**Modules**
* **API Server:** This module is updated to manage files in a block logic and resumable uploads.
* **Metadata Database Module:** The internal schema is expanded to handle block-Level tracking, allowing the system to identify and follow blocks.

**Components-and-Connectors**
* **API Server:** It no longer waits for a full 10 GB file to arrive in resumable upload mode; instead, it processes parts as they come in.
* **Metadata Database Module:** Supports new block logic tables.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
* **Split module**: Move non-cohesive responsibilities into separate modules.
* **Use an Intermediary**: Manage the state of resumable uploads and 10 GB limits through an intermediary before reaching final storage.
* **Maintain multiple Copies of Computations:** By introducing multiple servers behind a load balancer, we distribute the CPU-heavy tasks of encryption and hashing across several machines, preventing any single server from becoming a bottleneck.

**Architectural patterns**
* **Load Balancer Pattern:** Acts as the entry point to distribute incoming multi-part HTTP requests across a pool of servers.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. Software Element: API Server
* **Instantiating elements**:
    * **Block Server**: Element responsible of the logic of chunking files into 4 MB pieces. It takes the place of the file manager. It is composed of the **Block Module**, **Encryption Module** and the **Compression Module**. 
        * **Block Module**: Sub-module dedicated to splitting, sending blocks to storage and updating blocks metadate.
        * **Compression Module**: Sub-module dedicated to block compression.
    * **API Server**: It manages user authentication, user profile and metadata updates. This is the treatment module of the incoming requests. It is capable of managing resumable uploads.
* **Associating responsibilities and identifying properties**:
    * The **Block Server** is in charge of dividing files into a series of identifiable blocks, encryption them, compression them, and sending to storage.
* **Establish relationships between elements**:
    * The manager receives files from the client and sends them to the storage after division, encryption and compression.
    * Once the file is uploaded, cloud storage triggers upload completion callback. API Servers will then update the **Metadata DB** status for every successful block received.
* **Designing interfaces**:
    * Rest API: RESTful endpoints for communication with backend.
        * POST /v1/files/upload?type=resumable

### 2. Software Element: Google Drive System
* **Instantiating elements**:
    * **Load Balancer**: Entry point for incoming requests to API Server.
    * **API Server**: Multiple instances of our server running in parallel. Primarily, the main parent was named API server, now we'll name it only API Module. It's childs are API server and Block server.
    * **Block Server**: Multiple instances of our server running in parallel.
* **Associating responsibilities and identifying properties**:
    * **Distribution**: The Load Balancer routes incoming requests to the server with the lowest current load.
    * **Block Server**: Each block server treat files into blocks.
* **Establish relationships between elements**:
    * **Client → Load Balancer**: The user's device only communicates with the Load Balancer.
    * **Load Balancer → Request/Block Servers**: The LB directs traffic to the available server nodes.

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

### 1. Module Viewtype Views

#### View: Decomposition View
* **Block Server Module**: Parent module of the block treatment of files.
* **Block Module**: It is responsible of splitting files into blocks and sending the encrypted and compressed blocks to the storage.
* **Compression Module**: It is responsible with compressing encrypted blocks before they are sent to storage.
* **API Server Module**: It is the core logic of request treatment comprising user authentication, user profile management or metadata updates.
* **API Module**:New parent name of **API server module** and **Block server module**
* **Load Balancer Module**: It contains the code of the load balancers above block servers and API servers.

#### View: Uses View
This view defines how the new modules interact with each other and the existing system:
* **API Server Module** uses the **Metadata Database Module** to query and update the blocks status.
* **Block Module**, **Encryption Module** and **Compression Module** work as a pipeline processing blocks

#### View: Data Model View
The following relational structures are added to the **Metadata Database Module** to support authorization and quota enforcement:
| Table | Attributes | Relationship / Purpose |
| :--- | :--- | :--- |
|**Block**|`Block_ID (PK)`|`File_ID (FK)`|`Index_Number`|`Block_checksum`|`Size`| One-to-Many mapping allows tracking of individual chunks

### 2. Component-and-Connector Viewtype Views

#### View: Top-Level C&C
* **Load Balancer**: An unified entry point that intercepts incoming HTTPS requests and distributes them to the least-congested Server instance.
* **Block Server**: Multiple instances of the server that process blocks.
* **API Server**: Multiple instances of the server that process requests.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### 1. Analysis of the Current Design

The current design successfully shifts the system from a monolithic, high-risk streaming model to a block architecture. By integrating Load Balancers, the system eliminates the CPU bottlenecks previously caused by a single API server attempting process all requests. Dividing the API Server into two distinct servers, one for blocks and the other for metadata is also reducing bottlenecks. Resumable upload is also now available. The horizontal scaling allows multiples servers to work in parallel, meeting the performance goals.
