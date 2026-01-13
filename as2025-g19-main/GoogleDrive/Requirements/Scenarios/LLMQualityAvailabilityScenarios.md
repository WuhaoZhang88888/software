# Quality Attribute Scenarios

## Availability Scenarios

### QAS-001

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Availability |
| **Source** | Internal to the system |
| **Stimulus** | A web server or API server instance fails or crashes |
| **Artifact** | API Servers / Load Balancer |
| **Environment** | Normal operation |
| **Response** | The Load Balancer detects the failure via heartbeat, stops routing traffic to the failed instance, and redirects requests to healthy API servers |
| **Response Measure** | 100% of user requests are processed by remaining servers with no perceived downtime for the Registered User |

---

### QAS-002

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Availability |
| **Source** | External Cloud Storage Provider |
| **Stimulus** | A storage bucket or regional server in the primary cloud storage region becomes unavailable |
| **Artifact** | Cloud Storage (Amazon S3) |
| **Environment** | Normal operation |
| **Response** | The system automatically fetches requested files/blocks from a replicated S3 bucket in a different geographical region |
| **Response Measure** | Requested files are delivered to the user; data remains accessible and zero data loss occurs |

---

### QAS-003

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Availability |
| **Source** | Registered User |
| **Stimulus** | User attempts to sync files while experiencing a network error or intermittent connection |
| **Artifact** | Cross-Device Synchronization / Notification Service |
| **Environment** | Offline or unstable network state |
| **Response** | The system manages updates correctly for the offline state and saves change notifications to the offline backup queue |
| **Response Measure** | Changes are successfully queued and automatically synchronized once the client regains a stable connection |

---

### QAS-004

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-004 |
| **Quality Attribute** | Availability |
| **Source** | Internal System |
| **Stimulus** | The primary Metadata Database (Master) fails |
| **Artifact** | Metadata Database |
| **Environment** | Normal operation |
| **Response** | The system promotes one of the database slaves to act as the new master and brings up a new slave node to maintain replication |
| **Response Measure** | Database write operations are restored within the defined failover time window, and data integrity is maintained |

---
