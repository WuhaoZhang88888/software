# Quality Attribute Scenarios

## Performance Scenarios

### QAS-001

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Performance |
| **Source** | Registered User |
| **Stimulus** | User uploads or modifies a file of any format up to 10 GB |
| **Artifact** | Block Servers and Cloud Storage |
| **Environment** | Normal operations with a 1:1 read-to-write ratio and 10M DAU |
| **Response** | The system utilizes delta sync to transfer only modified blocks and applies compression to reduce data size |
| **Response Measure** | Minimization of network bandwidth usage and high synchronization speed to ensure positive user experience |

---

### QAS-002

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Performance |
| **Source** | Registered User |
| **Stimulus** | User requests a file download or list of file revisions |
| **Artifact** | API Servers, Metadata Cache, and Metadata Database |
| **Environment** | Peak traffic periods (approximately 480 Peak QPS) |
| **Response** | The system retrieves file metadata from the Metadata Cache to avoid direct database hits |
| **Response Measure** | Metadata retrieval latency is minimized to facilitate fast file reconstruction from blocks |

---

### QAS-003

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Performance |
| **Source** | Internal System / Collaborator |
| **Stimulus** | A file is edited, deleted, or shared with another user |
| **Artifact** | Notification Service (Long Polling) |
| **Environment** | Multiple devices (mobile, web) connected concurrently |
| **Response** | The Notification Service informs relevant clients of the mutation via established long poll connections |
| **Response Measure** | Notifications are delivered in near real-time to trigger immediate background synchronization |

---
