# Architectural Constraints

## C-1: Storage and Capacity Boundaries
* The system must handle a total storage capacity of 500 Petabytes.
* Individual file objects are restricted to a maximum size of 10 GB.
* Each user is restricted to a 10 GB free space quota.

## C-2: Security and Data Policies
* All files stored within the system must be encrypted.
* All API communication must be secured via HTTPS/SSL.
* The system must enforce a strong consistency.

## C-3: Interface and Operational Constraints
* The architecture must provide native support for Mobile (iOS/Android) and Web applications.
* The system is required to provide both simple and resumable upload mechanisms.
* The system is mandated to manage synchronization conflicts when multiple updates occur.
* The system must minimize traffic usage.
