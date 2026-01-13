# System Context

## Diagram

```mermaid
graph TD
    subgraph "Case Study System"
        System[Google Drive System]
    end

    User[Registered User]
    Storage[Cloud Storage Provider-S3]
    PushService[Push Notification Service-APN/FCM]

    User <-->|Upload, download and manage files| System
    System <-->|Store and retrieve data| Storage
    System -->|Send push notifications| PushService
```

## External Actors

| Actor | Description |
|-------|-------------|
| **Registered User** | Individuals who interact with the system via web browsers or mobile applications to upload, download, and manage files. They expect cross-device synchronization and real-time notifications. |
| **Cloud Storage Provider** | Entity responsible for the physical persistence of data. |
| **Push Notification Service** | Third-party services (such as Apple Push Notification service for IOS or Firebase Cloud Messaging for Android) used to deliver real-time alerts to mobile devices. |
