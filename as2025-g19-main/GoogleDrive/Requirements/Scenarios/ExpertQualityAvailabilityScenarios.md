# Quality Attribute Scenarios

## Availability Scenarios

### QAS-001

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Availability |
| **Source** | Internal |
| **Stimulus** | Crash of the Google Drive system |
| **Artifact** | Google Drive system |
| **Environment** | Normal operation |
| **Response** | The system detects the fault and continues to provide service |
| **Response Measure** | 99.99 availability |

---

### QAS-002

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Availability |
| **Source** | External |
| **Stimulus** | Storage server failure |
| **Artifact** | Cloud Storage Provider |
| **Environment** | Normal operation |
| **Response** | The system masks the fault and continues fetching files |
| **Response Measure** | All requested files are delivered to the user, data remains accessible, no data loss occurs |

---

### QAS-003

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Availability |
| **Source** | External |
| **Stimulus** | Notification service failure |
| **Artifact** | Notification Service |
| **Environment** | Normal operation |
| **Response** | The system ensures that users remain aware of file activities and updates |
| **Response Measure** | Collaborative information is accurately reflected to the user |

---
