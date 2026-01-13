# Quality Attribute Scenarios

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
| **Response Measure** | 100% integrity of files is maintained; no unauthorized modifications occur |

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
