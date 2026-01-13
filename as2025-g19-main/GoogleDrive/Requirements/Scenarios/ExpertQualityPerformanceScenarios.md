# Quality Attribute Scenarios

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
