# Quality Attribute Scenarios

## Modifiability Scenarios

### QAS-001

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Modifiability (Scalability) |
| **Source** | Internal System Monitoring |
| **Stimulus** | Daily Active Users (DAU) increases from 10 million to 20 million |
| **Artifact** | API Servers and Load Balancer |
| **Environment** | Normal Operations |
| **Response** | The system horizontally scales by adding more stateless API server instances to the pool |
| **Response Measure** | System maintains the peak QPS (calculated at 480 for 10M DAU) without increasing average latency or encountering downtime |

---

### QAS-002

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Modifiability (Scalability) |
| **Source** | Registered User |
| **Stimulus** | Total system storage requirements exceed the current 500 Petabyte allocation |
| **Artifact** | Metadata Database and Cloud Storage |
| **Environment** | Normal Operations |
| **Response** | The system adds new S3 buckets and applies database sharding (e.g., user_id % n) to distribute the metadata load |
| **Response Measure** | New storage is integrated and metadata is sharded without data loss or service interruption to existing users |

---

### QAS-003

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Modifiability |
| **Source** | Developer |
| **Stimulus** | Requirement to add a Desktop Application (Windows/macOS) in addition to Web and Mobile |
| **Artifact** | API Servers (System Interface) |
| **Environment** | Design Time |
| **Response** | The existing RESTful APIs (upload, download, list_revisions) are reused by the new client with no changes to the backend business logic |
| **Response Measure** | Integration is completed within 2 person-months and does not require changes to existing mobile or web client flows |

---

### QAS-004: Optimizing Block Processing Logic

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-004 |
| **Quality Attribute** | Modifiability |
| **Source** | Developer |
| **Stimulus** | The encryption or compression algorithm used by Block Servers needs to be updated to a more efficient version |
| **Artifact** | Block Servers |
| **Environment** | Development / Deployment |
| **Response** | The block server logic is modified to support the new algorithm while maintaining backward compatibility for existing blocks stored in S3 |
| **Response Measure** | Change is localized to the Block Server component; no changes are required to the Metadata Database schema or Notification Service |

--- 
