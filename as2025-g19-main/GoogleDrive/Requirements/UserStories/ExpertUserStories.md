# User Stories

## User Stories by Epic

### Epic 1: File Storage and Management

#### US-1.1: File Upload
**As a** Registered User  
**I want to** upload files (documents, photos, videos) up to 10 GB from my device to the cloud.  
**So that** I can store documents and media outside of my device.

**Acceptance Criteria:**
* Files and all their information are stored correctly.
* Users can drag and drop files to initiate an upload.
* All file formats are supported by the system.
* The system rejects any file larger than 10 GB.
* Users can upload files from any of their registered devices.
* Users can organize their files in a hierarchical directory structure with folders.

---

#### US-1.2: File Download
**As a** Registered User  
**I want to** download my files from the cloud storage to my local device.  
**So that** I can access, view and edit the content of my files.

**Acceptance Criteria:**
* Downloaded files maintain their format and content.
* Files can be downloaded by allowed users to any of their registered devices.
* The downloaded file is the latest version.

---

#### US-1.3: File Revision History
**As a** Registered User   
**I want to** view a list of previous versions of any of my files.  
**So that** I can track changes and recover an older version.

**Acceptance Criteria:**
* The system provides an accurate history of file changes and versions.
* Users can recover and restore a specific previous version of a file.

---

### Epic 2: Synchronization and Notifications

#### US-2.1: Cross-Device Synchronization
**As a** Multi-device Registered User  
**I want to** have all my files (added or edited) automatically synced across all my devices (computer, smartphone, tablet).  
**So that** I can access the most up-to-date version of my files regardless of the device I am using.

**Acceptance Criteria:**
* All registered devices are synchronized.
* Synchronization conflicts are handled.
* The system manages updates correctly for both online and offline states. 

---

#### US-2.2: Real-time File Notifications
**As a** Registered User   
**I want to** receive a notification when a file is edited, deleted, or shared with me.  
**So that** I am aware of activities and updates from collaborators.

**Acceptance Criteria:**
* The system sends a notification when an owned file is modified/deleted or when a new file is shared.
* Notifications include the name of the concerned file and the user who performed the action.
* Mobile devices receive push notifications even if the app is not active.

---

#### US-2.3: Collaborative File Sharing
**As a** Registered User   
**I want to** share my files with any other registered user.  
**So that** we can collaborate on documents and media together.

**Acceptance Criteria:**
* Users can grant access permissions (view or edit) to specific registered users.
* Users can revoke access permissions at any time.
* Shared files are only accessible by users who have been explicitly granted permission.

---
