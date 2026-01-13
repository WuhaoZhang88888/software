# Quality Attributes / Non-Functional Requirements

## Quality Attributes

### QA-1: Availability (reliability)
- **Description**: The system must provide high availability, ensuring users can access their files even during server outages or network errors. Reliability is critical as data loss is considered unacceptable.

### QA-2: Performance
- **Description**: The system requires fast synchronization speeds to ensure a positive user experience. The system should minimize latency and preserve user bandwidth.

### QA-3: Modifiability (scalability)
- **Description**: The system must scale to handle 10 million Daily Active Users and 50 million total signed-up users. It must manage a total allocated storage of approximately 500 Petabytes and handle high volumes of traffic.

### QA-4: Security
- **Description**: The system must preserve data integrity and privacy; files in storage and communication between the client and backend must be protected. Additionally, the system must enforce strict collaborative sharing permissions, allowing users to grant or revoke access to specific registered users at any time.
