# Round Plan

## Rationale

**Round 1** - **Fundamental System Structure**: It addresses the core business value of a cloud storage service: the ability to upload and download files while meeting security and basic performance. At the end of first round, system is basic but works.
**Round 2** - **Synchronization and Consistency**: It addresses synchronization and collaboration of a cloud storage service. It focuses on maintaining consistency across devices and users.  
**Round 3** - **Utility Features and System Optimization**: It addresses secondary feature to enhance the user experience (not critical for initial operation). It simultaneously addresses the system's stability under extreme operational stress and optimizes for long-term storage sustainability.  
**Round 4** - **Global Availability and Resilience**: It hardens the system against crashes, external outages, and malicious attacks. High-availability and fault-tolerance are addressed last as a comprehensive identification of potential failures requires that all primary software elements have already been defined.

## Round 1

**Goal**: Establish the fundamental structure of the system to support core file storage and retrieval operations while ensuring that security and basic performance are treated as main concerns.

**Drivers to Address**:
- User Stories
  - **US-1.1**: File Upload
  - **US-1.2**: File Download

- Quality Attribute Scenarios
  - **QAS-014**: Security: Content Integrity
  - **QAS-015**: Security: Content Confidentiality
  - **QAS-016**: Security: Traffic and Storage Protection
  - **QAS-004**: Performance: Normal Upload
  - **QAS-007**: Performance: Normal Download

- Constraints
  - **C-1**: Storage and Capacity Boundaries (10 GB user limit / 10 GB file limit)
  - **C-2**: Security and Data Policies (Encryption / HTTPS)
  - **C-3**: Interface and Operational Constraints (Applications / Uploads)


## Round 2

**Goal**: Establish the synchronization and collaboration backbone of the system. This round focuses on ensuring that data remains consistent across multiple devices and users.

**Drivers to Address**:

- User Stories
    - **US-2.1**: Cross-Device Synchronization
    - **US-2.3**: Collaborative File Sharing
    - **US-1.3**: File Revision History

- Constraints
    - **C-2**: Security and Data Policies (Strong consistency)
    - **C-3**: Interface and Operational Constraints (Sync conflict management / Traffic usage)


## Round 3

**Goal**: Establish non-prioritary functionalities of notifications. This round optimizes the system for extreme operational conditions and economic sustainability, it focuses on ensuring the architecture remains stable during peak periods.

**Drivers to Address**:

- User Stories
    - **US-2.2**: Real-time File Notifications

- Quality Attribute Scenarios
    - **QAS-010**: Performance: Normal Notification
    - **QAS-005**: Performance: Peak Upload
    - **QAS-008**: Performance: Peak Download
    - **QAS-011**: Modifiability: Capacity Handling
    - **QAS-013**: Modifiability: Cost Reduction
- Constraints
    - **C-1**: Storage and Capacity Boundaries (500 PB of storage / 10 million DAU)
    - **C-2**: Security and Data Policies (Strong consistency)

## Round 4

**Goal**: Finalize availability and resilience mechanisms by identifying and mitigating faults across all system components.

**Drivers to Address**:

- Quality Attribute Scenarios
    - **QAS-001**: Availability: System crash
    - **QAS-002**: Availability: Storage failure
    - **QAS-003**: Availability: Notification service failure

## Notes

1. Staged User Story Implementation: User Stories are divided into three distinct rounds because they do not share the same priority level; while US-1.1, 1.2, 2.1, and 2.3 are core P1 requirements, features like version history (US-1.3) and notifications (US-2.2) are P2. This approach allows us to integrate features progressively while focusing on the most relevant quality attributes for each stage.
2. Foundational Security: Security scenarios concerning content integrity and confidentiality (QAS-014, 015, 016) are prioritized in Round 1 because protection must be effective. In contrast, availability is addressed in Round 4, as it involves infrastructure-level resilience that protects the fully-defined system.
3. Scale Before Peak Performance: The plan focuses on system scale, modifiability and peak performance in Round 3. This ensures the architecture is structurally capable of handling massive growth and fine-tuning performance under extreme traffic surges.
