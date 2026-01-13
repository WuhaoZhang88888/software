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

## Performance Scenarios

### QAS-004

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-004 |
| **Quality Attribute** | Performance |
| **Source** | Authenticated User |
| **Stimulus** | Upload or modify a file with a period of 240 queries per second |
| **Artifact** | Google Drive System |
| **Environment** | Normal mode |
| **Response** | The files are uploaded or modified persistently |
| **Response Measure** | Latency of 3 seconds for small files (less than 500KB) and 6 seconds for big files. Throughput of 240 per second |

---

### QAS-005

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-005 |
| **Quality Attribute** | Performance |
| **Source** | Authenticated User |
| **Stimulus** | Upload or modify a file with a period of 480 queries per second |
| **Artifact** | Google Drive System |
| **Environment** | Peak mode |
| **Response** | The files are uploaded or modified persistently |
| **Response Measure** | Latency of 6 seconds for small files (less than 500KB) and 12 seconds for big files. Throughput of 480 per second |

---

### QAS-007

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-007 |
| **Quality Attribute** | Performance |
| **Source** | Authenticated User |
| **Stimulus** | Download file or list file revisions with a period of 240 queries per second |
| **Artifact** | Google Drive System |
| **Environment** | Normal mode |
| **Response** | The system retrieves the element requested |
| **Response Measure** | Latency of 3 seconds for small files (less than 500KB) and 6 seconds for big files. Throughput of 240 per second |

---

### QAS-008

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-008 |
| **Quality Attribute** | Performance |
| **Source** | Authenticated User |
| **Stimulus** | Download file or list file revisions with a period of 480 queries per second |
| **Artifact** | Google Drive System |
| **Environment** | Peak mode |
| **Response** | The system retrieves the element requested |
| **Response Measure** | Latency of 6 seconds for small files (less than 500KB) and 12 seconds for big files. Throughput of 480 per second |

---

### QAS-010

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-010 |
| **Quality Attribute** | Performance |
| **Source** | Authenticated User |
| **Stimulus** | Edit, delete, or share a file with another user |
| **Artifact** | Notification Service |
| **Environment** | Normal mode |
| **Response** | The notification informs relevant clients of the mutation |
| **Response Measure** | Latency in the order of minutes |

---

## Modifiability Scenarios

### QAS-011

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-011 |
| **Quality Attribute** | Modifiability |
| **Source** | Authenticated User |
| **Stimulus** | 10 million Daily Active Users |
| **Artifact** | Google Drive System |
| **Environment** | Runtime |
| **Response** | The system is able to handle high volumes of traffic. |
| **Response Measure** | Cost increases linearly with compute resources |

---

### QAS-013

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-013 |
| **Quality Attribute** | Modifiability |
| **Source** | Google Drive System |
| **Stimulus** | Reduce storage cost |
| **Artifact** | Storage |
| **Environment** | Runtime |
| **Response** | The system migrates infrequently used files to a lower-cost storage |
| **Response Measure** | Cost for migrated data decrease by at least 50% |

---

## Security Scenarios

### QAS-014

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-014 |
| **Quality Attribute** | Security |
| **Source** | User (authenticated or not) |
| **Stimulus** | Attempts to upload/modify a file impersonating another user |
| **Artifact** | Google Drive System |
| **Environment** | Online and fully operational |
| **Response** | User can not upload/modify the file and attack is recorded |
| **Response Measure** | 100% integrity of files is maintained, no unauthorized modifications occur |

---

### QAS-015

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-015 |
| **Quality Attribute** | Security |
| **Source** | User (authenticated or not) |
| **Stimulus** | Attempts to download a file impersonating the owner |
| **Artifact** | Google Drive System |
| **Environment** | Online and fully operational |
| **Response** | User can not download the file and attack is recorded |
| **Response Measure** | 100% confidentiality |

---

### QAS-016

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-016 |
| **Quality Attribute** | Security |
| **Source** | External unknown attacker |
| **Stimulus** | Attempt to intercept network traffic or gain direct access to the physical storage content |
| **Artifact** | Google Drive System |
| **Environment** | Online and fully operational |
| **Response** | Intercepted data is unreadable |
| **Response Measure** | 100% confidentiality |

---
