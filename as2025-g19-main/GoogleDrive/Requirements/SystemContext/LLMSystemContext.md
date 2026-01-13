# System Context

## Diagram

```mermaid
graph TD
    subgraph "Case Study System"
        System[Google Drive Storage System]
    end

    subgraph "External Actors"
        User[Registered User]
        S3[Amazon S3 Cloud Storage]
        PushService[Push Notification Service]
    end

    User <-->|Uploads/Downloads/Sync| System
    System <-->|Stores/Retrieves Blocks| S3
    System -->|Triggers Notifications| PushService
    PushService -->|Delivers Push Alerts| User
```

## External Actors

| Actor | Description |
|-------|-------------|
| **Registered User** | Individuals who interact with the system via web browsers or mobile applications to upload, download, and manage files. They expect cross-device synchronization and real-time notifications. |
| **Push Notification Service** | External platform-specific services (like Apple Push Notification service or Firebase Cloud Messaging) used to deliver real-time alerts to mobile devices when files are edited or shared. |
| **Amazon S3 Cloud Storage** | An external object storage service used by the system for durable and scalable file storage. It provides regional and cross-regional replication to ensure data reliability. |
