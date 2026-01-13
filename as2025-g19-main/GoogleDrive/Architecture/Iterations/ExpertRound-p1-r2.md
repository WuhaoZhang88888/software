# Round 2

## Step 1: Review Inputs

**Purpose of the design round**: 
Establish the synchronization and collaboration backbone of the system. This round focuses on ensuring data remains consistent across multiple devices and users.

**The primary functional requirements**:
* US-2.1: Cross-Device Synchronization
* US-2.3: Collaborative File Sharing
* US-1.3: File Revision History

**Any constraints**:
* C-2: Security and Data Policies (Strong consistency)
* C-3: Interface and Operational Constraints (Sync conflict management)

## Iteration 1
## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is to define the logic and metadata structures required to support cross-device synchronization and collaborative sharing. We will focus on how the system detects changes and manages sync conflicts while maintaining a strict version history and managing concurrent edit conflicts.

**Architectural Drivers to Address**
* **User Stories**:
    * US-2.1: Cross-Device Synchronization
    * US-2.3: Collaborative File Sharing
    * US-1.3: File Revision History
* **Constraints**:
    * C-2: Security and Data Policies (Strong consistency)
    * C-3: Interface and Operational Constraints (Sync conflict management/Traffic usage)

## Step 3: Choose One or More Elements of the System to Refine

In this iteration, we refine the existing metadata management and communication elements to support change propagation and access control logic. We are moving from a system that simply stores files to one that actively orchestrates state across multiple clients.

For this step the software elements to refine will be:

**Modules**
* **Metadata Database Module**: This is the primary module for refinement. We will refine its internal schema to handle device-specific tracking, file sharing and version history, required for synchronization and sharing.
* **Authorization Module**: Needs refinement to manage granular "Read/Write" permissions for shared files among multiple users.
* **Client App Module**: We are refining the clients to handle file, sharing, local sync logic and conflict detection.
* **API Module**: We are refining this module to include the coordination logic for file sharing, versioning, and managing synchronization conflicts.

**Components-and-Connectors**
* **API Server**: This component will be refined to incorporate the logic for conflict detection.
* **Metadata DB**: Refined to provide a strongly consistent view of file versions and shared workspace permissions.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
* **Authorize Actors**: Specifically refining the access control logic to handle collaborative sharing permissions (Read/Edit).
* **Split module**: Move non-cohesive responsibilities into separate modules.
* **Maintain Multiple Copies of data**: We will store previous states of files rather than overwriting them, thus managing versions. This is not the exact copy but it is new versions of a same file.

**Architectural patterns**
* **Optimistic Locking**: To manage Sync Conflict Management, we apply the "First Version Wins" strategy. When a user attempts to save a file, the server compares the client's original version ID with the current server version ID.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. Software Element: Client App Module
The client-side module is refined to handle the user-facing logic for collaborative features and the resolution of synchronization conflicts.

* **Instantiating elements**:
    * **Module View**: The user interface is updated to include file sharing, version history requests, and sync conflict resolution.
* **Associating responsibilities and identifying properties**:
    * The UI is responsible for presenting both the local copy and the server version to the user when a conflict is detected, allowing for manual merging or overriding.
* **Establish relationships between elements**:
    * The updated UI components rely on the **API Server Module** to pull version lists and metadata for conflict comparison.
* **Designing interfaces**:
    * **User Interface**: Visual prompts for manual merge or file version restoration.

### 2. Software Element: API Server Module
This element is refined to act as the primary orchestrator for the "First-to-Process Wins" conflict strategy and collaborative metadata management.

* **Instantiating elements**:
    **Module View**: Refined to include **Sync Coordinator** and **Conflict Manager** for synchronisation and conflict purposes
* **Associating responsibilities and identifying properties**:
    * **Optimistic Locking**: The Conflict Manager compares version IDs; if a mismatch is detected (indicating a conflict), it rejects the update and informs the client.
    * **Request Processing**: The API Manager ensures that metadata operations remain stateless and consistent.
* **Establish relationships between elements**:
    * The **Sync Coordinator** uses the **Metadata Database Module** to get metadata.
* **Designing interfaces**:
    * **Revision API**: GET /files/list_revisions to retrieve the version history for a specific file.

### 3. Software Element: Metadata Database Module
The internal structure of the database is refined to handle complex relationships between users, multiple devices, and file versions.

* **Instantiating elements**:
    **Module View**: Schema in refined to include File_version, Workspace and Device tables. **Authorization module** can manage granular "Read/Write" permissions within shared workspaces. A sub-module that generates and manages incremental version IDs for every file entry is needed: **Version Controller module**: .
* **Associating responsibilities and identifying properties**:
    * **Revision Integrity**: The `File_version` table ensures that history is preserved and that metadata remains consistent for recovery.
    * **Strong Consistency**: Relational database properties (ACID) are used to ensure all devices see the same metadata state simultaneously.
* **Establish relationships between elements**:
    * A **File** record points to multiple **File_version** records in a one-to-many relationship.
    * **Workspaces** link **Users** to sets of **Files**, enabling collaborative sharing across different accounts.

## Step 6: Sketch Views and Record Design Decisions

In this step, we sketch the refined views and record the architectural decisions to preserve the results of the synchronization and collaboration logic design.

### 1. Module Viewtype Views
#### View: Decomposition View
* **Software Elements & Responsibilities**:
    * **API Module**: Coordinates metadata and synchronization logic.
        * **Sync Coordinator**: Orchestrates synchronisation of devices after changes.
        * **Conflict Manager**: Contains the logic to detect version mismatches and trigger the client-side resolution flow.
        * **API Manager**: Logic that processes metadata requests, manages user profiles, and maintains the state/coordination for resumable uploads.
    * **Metadata Database Module**: Manages the persistent state of the system.
        * **Version Controller**: Manages incremental version IDs to ensure sequential file history.
        * **Authorization Module**: Evaluates granular "Read/Write" permissions for shared workspaces.
        * **Device Registry**: Manage user device states.
* **Relationships**: This view uses **is-part-of** relationships to show how existing modules are refined into specialized sub-modules for state and permission management.
* **Properties**: Sub-modules are functionally cohesive.

#### View: Uses View

* **Software Elements & Responsibilities**:
    * **Sync Coordinator**: Uses the **Version Controller** and **Device Registry** to calculate which metadata updates a specific device is missing.
    * **Conflict Manager**: Uses the **Version Controller** to compare local and server versions during a commit attempt.
    * **Authorization Module**: Uses the workspaces to verify file visibility within a user's specific folder hierarchy.
* **Relationships**: This view uses **depends-on** relationships, showing that the Sync logic depends on the versioning and device state maintained in the Data layer.
* **Properties**: Dependencies are directed toward the Metadata Database Module, reinforcing it as the single source of truth.

#### View: Data Model View

The following relational structures are added or refined within the **Metadata Database Module** to support synchronization, cross-device tracking, and granular collaborative sharing:
| Table | Attributes | Relationship / Purpose |
| :--- | :--- | :--- |
| **Workspace** | `Workspace_ID (PK)`, `User_ID (FK)`, `Is_Shared`, `Created_At` | File sharing between users metadata. |
| **File** | `File_ID (PK)`, `Workspace_ID (FK)`,`Version_Id (FK)`, `File_Name`, `File_Size`, `Relative_Path`, `Is_Directory`, `Checksum`,`Last_Modified`,`Created_At` | Logical file record including version management. |
| **Device** | `Device_ID (PK)`, `User_ID (FK)`, `Last_Logged_In_At` | Tracks registered devices to coordinate synchronization across a user's ecosystem. |
| **File_version** | `Version_Id (PK)`, `File_ID (FK)`, `Device_ID (FK)`, `Version_Number`, `Last_Modified` |

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### 1. Analysis of the Current Design

* **Cross-Device Synchronization (US-2.1)**:
    * The introduction of the **Device Registry** and **Device Table** allows the system to track the specific state of each device in a user's ecosystem.
    * By using the **Sync Coordinator** to calculate missing updates based on the **Version Controller**, the system ensures all registered devices can eventually reach a consistent state.
* **Collaborative File Sharing (US-2.3)**:
    * Refining the **Authorization Module** to manage **Workspaces** allows the system to grant granular "Read/Write" permissions to multiple users for the same set of files.
    * The **Workspace Table** acts as a logical container that decouples physical storage from user-specific access, facilitating secure collaboration.
* **File Revision History (US-1.3)**:
    * The **File_version** table provides a dedicated, immutable record of every file mutation.
    * The **Version Controller** ensures that every change results in an incremental `Version_Number`, allowing users to accurately track and restore previous states.
* **Sync Conflict Management (C-3)**:
    * The **Conflict Manager** implements an optimistic locking strategy which means first version wins.
    * By comparing the client’s original version ID against the server’s current version via the **Version Controller**, the system effectively identifies mismatches and triggers the necessary client-side resolution flow.
* **Strong Consistency (C-2)**:
    * Centralizing all version and metadata management in a relational **Metadata Database Module** ensures that ACID properties protect the integrity of the state.
    * This architecture reinforces the database as the single source of truth, preventing divergent file states across devices.
