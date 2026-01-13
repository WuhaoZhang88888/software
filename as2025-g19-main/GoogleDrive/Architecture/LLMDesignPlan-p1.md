# Round Plan

## Rational

The design plan follows the **Attribute-Driven Design (ADD)** methodology, prioritizing architectural drivers based on their impact on business value and system stability. 

* **Round 1** focuses on the **Fundamental System Structure**. It addresses the core business value of a cloud storage service: the ability to upload and download files while meeting basic security and capacity constraints.
* **Round 2** addresses **Synchronization and Consistency**. After the basic storage paths are defined, the design focuses on cross-device synchronization and notification mechanisms, which are critical for the user experience in a drive-like application.
* **Round 3** handles **Scalability and Optimization**. This round ensures the architecture can sustain the massive 10 million DAU and 500 Petabyte storage requirements while managing costs through intelligent storage strategies.
* **Round 4** focuses on **Global Availability and Resilience**. High-availability tactics and fault-tolerance measures are addressed last, as a comprehensive identification of potential failures requires that all primary software elements have already been defined.

---

## Round 1

**Goal**: Establish the fundamental structural decomposition of the system to support core file storage and retrieval operations while ensuring data integrity and confidentiality.

**Drivers to Address**:

* **User Stories**
    * **US-1.1**: File Upload (P1)
    * **US-1.2**: File Download (P1)
* **Quality Attribute Scenarios**
    * **QAS-004**: Performance: Normal Upload
    * **QAS-007**: Performance: Normal Download
    * **QAS-014**: Security: Content Integrity
    * **QAS-015**: Security: Content Confidentiality
    * **QAS-016**: Security: Traffic and Storage Protection
* **Constraints**
    * **C-1**: Storage and Capacity Boundaries (500 PB total / 10 GB file limit)
    * **C-2**: Security and Data Policies (Encryption at rest / HTTPS)

---

## Round 2

**Goal**: Design the metadata management, cross-device synchronization logic, and real-time notification pathways.

**Drivers to Address**:

* **User Stories**
    * **US-1.3**: File Revision History (P2)
    * **US-2.1**: Cross-Device Synchronization (P1)
    * **US-2.2**: Real-time File Notifications (P2)
    * **US-2.3**: Collaborative File Sharing (P1)
* **Quality Attribute Scenarios**
    * **QAS-010**: Performance: Normal Notification (Fast Sync)
* **Constraints**
    * **C-3**: Interface and Operational Constraints (Sync conflict management)
    * **C-2**: Strong Consistency Requirement

---

## Round 3

**Goal**: Refine the system to handle peak traffic loads and implement data lifecycle management for cost efficiency.

**Drivers to Address**:

* **Quality Attribute Scenarios**
    * **QAS-005**: Performance: Peak Upload
    * **QAS-008**: Performance: Peak Download
    * **QAS-011**: Modifiability: Capacity Expansion (DAU Growth)
    * **QAS-012**: Modifiability: Storage Expansion
    * **QAS-013**: Modifiability: Cost Reduction (Cold Storage Migration)

---

## Round 4

**Goal**: Finalize availability and resilience mechanisms by identifying and mitigating faults across all system components.

**Drivers to Address**:

* **Quality Attribute Scenarios**
    * **QAS-001**: Availability: System crash detection/recovery
    * **QAS-002**: Availability: Storage server failure masking
    * **QAS-003**: Availability: Push notification service unavailability
    * **QAS-006**: Performance: Overload Upload
    * **QAS-009**: Performance: Overload Download
    * **QAS-017**: Security: Denial of Service resistance

---

## Notes

1.  **Business Value Priority**: Core file operations (Upload/Download) and basic security are prioritized in Round 1 to ensure the system delivers its primary value as early as possible.
2.  **Scalability Integration**: Round 3 addresses modifiability and capacity to ensure the architecture supports the massive 500 Petabyte scale requirement.
3.  **Late Availability Mapping**: As identified in the instructions, full availability (Round 4) can only be addressed once all components (API servers, metadata DB, block servers) are structurally identified to map all potential failure points.