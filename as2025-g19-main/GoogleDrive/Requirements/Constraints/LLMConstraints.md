# Architectural Constraints

## C-1: Storage and Capacity Limits
* The system must support a maximum individual file size of **10 GB**.
* The infrastructure must be designed to handle a total allocated space of **500 Petabytes** for 50 million users.
* Users must be restricted to a **10 GB free space** quota.

## C-2: Security and Compliance
* All files stored within the system **must be encrypted**.
* All API communication must be secured using **HTTPS** and Secure Sockets Layer (SSL) to protect data transfer.
* The system must support **user authentication** for all API access.

## C-3: Operational and Scale Requirements
* The architecture must support a scale of **10 million Daily Active Users (DAU)**.
* The system must ensure **strong consistency** to prevent files from being shown differently by different clients simultaneously.
* Data durability and availability must be maintained through **geographical replication** (e.g., using S3 same-region and cross-region replication).
