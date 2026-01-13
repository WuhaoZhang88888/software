# Quality Attribute Scenarios

## Security Scenarios

### QAS-001

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Security |
| **Source** | Registered User |
| **Stimulus** | Attempts to upload a file to the cloud storage |
| **Artifact** | Communication Channel / API Server |
| **Environment** | Normal Operation |
| **Response** | The system enforces HTTPS and SSL to encrypt the data during transit between the client and backend servers |
| **Response Measure** | 100% of data transfers are encrypted; unauthorized interception yields unreadable data |

---

### QAS-002

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Security |
| **Source** | External Actor / System |
| **Stimulus** | A file is successfully uploaded and reaches the storage system |
| **Artifact** | Cloud Storage (S3 / Block Server) |
| **Environment** | Normal Operation |
| **Response** | The block server encrypts each block before it is sent to cloud storage for persistence |
| **Response Measure** | All files stored "at rest" are encrypted according to the security requirement |

---

### QAS-003

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Security |
| **Source** | Registered User |
| **Stimulus** | Requests access to a file shared by another user or attempts to download a file |
| **Artifact** | API Server / Metadata Database |
| **Environment** | Normal Operation |
| **Response** | The system authenticates the user and verifies collaborative sharing permissions before granting access |
| **Response Measure** | Access is granted only to users with explicit "view" or "edit" permissions; access is denied immediately if permissions are revoked |

---

### QAS-004

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-004 |
| **Quality Attribute** | Security |
| **Source** | Unauthorized User / Hacker |
| **Stimulus** | Attempts to manipulate or access file blocks directly on the client-side or storage |
| **Artifact** | Block Server / Cloud Storage |
| **Environment** | Under Attack |
| **Response** | The system centralizes chunking and encryption logic in the block servers rather than the client to prevent manipulation |
| **Response Measure** | Data integrity is maintained; unauthorized client-side modifications do not compromise the encrypted blocks in the cloud |

---
