# User Stories

## User Stories by Epic

### Epic 1: File Storage and Management

#### US-1.1: Secure File Upload
**As a** User  
**I want to** upload files of any format up to 10 GB  
**So that** I can store my documents and media securely in the cloud.

**Acceptance Criteria:**
* The system supports both simple upload for small files and resumable upload for large files.
* Each file is split into blocks, compressed, and encrypted by block servers before storage.
* Files must be stored in encrypted form within the cloud storage system.

---

#### US-1.2: File Retrieval and Downloading
**As a** User  
**I want to** download my stored files to any of my devices  
**So that** I can access my data whenever I am online.

**Acceptance Criteria:**
* The client must first fetch metadata from API servers to identify necessary file blocks.
* Block servers must retrieve and join blocks in the correct order to reconstruct the file.
* Downloads must be supported across web and mobile platforms.

---

#### US-1.3: File Revision History
**As a** User  
**I want to** see and access previous versions of my files  
**So that** I can recover data from accidental edits or track changes over time.

**Acceptance Criteria:**
* The system provides a list of revisions through the `list_revisions` API.
* Existing file versions are stored as read-only to ensure history integrity.
* An intelligent backup strategy is applied, such as setting a version limit or moving old versions to cold storage.

---

### Epic 2: Synchronization and Notifications

#### US-2.1: Cross-Device Synchronization
**As a** Multi-device User  
**I want to** have my files automatically synced across all my logged-in devices  
**So that** I always have the most recent version of my work available.

**Acceptance Criteria:**
* The system employs delta sync to transfer only modified blocks instead of entire files.
* Strong consistency is maintained to ensure files are not shown differently across different clients.
* The metadata database is updated to reflect the "uploaded" status once a sync is complete.

---

#### US-2.2: Real-time File Notifications
**As a** User  
**I want to** receive a notification when a file is edited, deleted, or shared with me  
**So that** I can stay informed of important updates from collaborators.

**Acceptance Criteria:**
* The Notification Service uses long polling to push updates to online clients.
* File changes for offline users are stored in an offline backup queue for later synchronization.
* Notifications are triggered immediately following a metadata update in the database.

---

#### US-2.3: Collaborative File Sharing
**As a** User  
**I want to** share my files with friends, family, and coworkers  
**So that** we can collaborate on documents and media together.

**Acceptance Criteria:**
* Shared files must be accessible to invited users within their respective namespaces.
* The system must detect sync conflicts and present both versions for the user to resolve.
* All sharing actions require user authentication and are protected via HTTPS.

---
