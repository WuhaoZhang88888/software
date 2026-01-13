# Quality Attributes / Non-Functional Requirements

## Quality Attributes

### QA-1: Availability (Reliability)
- **Description**: Reliability is critical for this storage system, as data loss is considered unacceptable. The system must maintain high availability, ensuring users can access their files even during server outages or network errors. This is supported by using Amazon S3 for multi-regional replication and ensuring the metadata database and load balancers have redundant failover mechanisms.

### QA-2: Performance (Efficiency)
- **Description**: The system requires fast synchronization speeds to ensure a positive user experience. To minimize latency and preserve user bandwidth—especially for those on mobile data plans—the architecture utilizes delta sync (transferring only modified blocks) and data compression. Real-time notifications via long polling ensure clients are promptly informed of file mutations.

### QA-3: Scalability
- **Description**: The architecture must support a massive scale, including 10 million Daily Active Users (DAU) and 50 million total signed-up users. The design handles this volume through the use of horizontal scaling for API and block servers, metadata database sharding (e.g., based on `user_id`), and leveraging the inherent scalability of Amazon S3 for object storage.

### QA-4: Security
- **Description**: Data integrity and privacy are paramount; all files must be encrypted while in storage. All communication between the client (web or mobile) and the backend servers is protected via HTTPS/SSL. Additionally, the system must enforce strict collaborative sharing permissions, allowing users to grant or revoke "view" or "edit" access to specific registered users.