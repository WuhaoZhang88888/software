# Architecture Document

## Table of Contents

1. [Introduction](#1-introduction)
2. [Context Diagram](#2-context-diagram)
3. [Architectural Drivers](#3-architectural-drivers)
   - [User Story Priorities](#user-story-priorities)
   - [Quality Attribute Scenario Priorities](#quality-attribute-scenario-priorities)
   - [Architectural Constraints](#architectural-constraints)
4. [Views of the module viewtype](#4-views-of-the-module-viewtype)
5. [Views of the component-and-connector viewtype](#5-views-of-the-component-and-connector-viewtype)
6. [Views of the allocation viewtype](#6-views-of-the-allocation-viewtype)
7. [Sequence Diagrams](#7-sequence-diagrams)
8. [Interfaces](#8-interfaces)
9. [Design Decisions](#9-design-decisions)

---

## 1. Introduction

This document provides a comprehensive architectural description of the Google Drive system, a cloud-based file storage and synchronization service. It serves as a blueprint for the system's design, detailing how the architecture addresses core functional requirements such as file uploading, downloading, and cross-device synchronization, while adhering to critical quality attributes like high availability, security, and scalability. This initial version focuses on the foundational structure required for the first round of development.
---

## 2. Context Diagram

The following context diagram illustrates the boundaries of the Google Drive system and its interactions with external actors, including registered users and third-party services for storage and messaging.

```mermaid
graph TD
    subgraph "Case Study System"
        System[Google Drive System]
    end

    User[Registered User]
    Storage[Cloud Storage Provider-Object/Cold]
    PushService[Push Notification Service-APN/FCM]

    User <-->|Uploads, downloads and manages files| System
    System <-->|Stores, retrieves ans archives data| Storage
    System -->|Sends mobile push notifications| PushService
```

### External Actors

| Actor | Description |
|-------|-------------|
| **Registered User** | Individuals who interact with the system via web browsers or mobile applications to upload, download, and manage files. |
| **Cloud Storage Provider** | Entity responsible for the physical persistence of data objects and cold archives. |
| **Push Notification Service** | Third-party services (APN for iOS or FCM for Android) used to deliver real-time alerts to mobile devices. |

---

## 3. Architectural Drivers

### User Story Priorities

| ID | User Story Name | Feature ID | Priority |
|----|----------------|------------|----------|
| US-1.1 | File Upload | Epic 1 | **P1** |
| US-1.2 | File Download | Epic 1 | **P1** |
| US-2.1 | Cross-Device Synchronization | Epic 2 | **P1** |
| US-2.3 | Collaborative File Sharing | Epic 2 | **P1** |
| US-1.3 | File Revision History | Epic 1 | **P2** |
| US-2.2 | Real-time File Notifications | Epic 2 | **P2** |

### Quality Attribute Scenario Priorities

| ID | Scenario Name | Business Priority | Technical Priority |
|----|---------------|-------------------|-------------------|
| QAS-001 | Availability: System crash | High | **P1** |
| QAS-002 | Availability: Storage unavailable | High | **P1** |
| QAS-004 | Performance: Normal Upload | High | **P1** |
| QAS-007 | Performance: Normal Download | High | **P1** |
| QAS-011 | Modifiability: Capacity Expansion | High | **P1** |
| QAS-012 | Modifiability: Storage Expansion | High | **P1** |
| QAS-014 | Security: Content Integrity | High | **P1** |
| QAS-015 | Security: Content Confidentiality | High | **P1** |
| QAS-016 | Security: Traffic and Storage Protection | High | **P1** |
| QAS-006 | Performance: Overload Upload | Medium | **P2** |
| QAS-017 | Security: Denial of Service | Medium | **P2** |
| QAS-010 | Performance: Normal Notification | Medium | **P2** |
| QAS-003 | Availability: Push Service Unavailable | Low | **P3** |

### Architectural Constraints

| ID | Constraint | Priority |
|----|------------|----------|
| C-1 | Handle 500 Petabytes of storage, 10 GB individual file limit, and 10 million DAU. | High |
| C-2 | Mandatory encryption for all files, HTTPS/SSL for all APIs, and enforcement of strong consistency. | High |
| C-3 | Native support for iOS, Android, and Web; support for resumable uploads; sync conflict management. | High |

---

## 4. Views of the module viewtype

### Decomposition View


#### Modules Responsibilities

| Module | Responsibilities |
|--------|------------------|
| | |

---

## 5. Views of the component-and-connector viewtype

### Component-and-connector view


#### Component-and-connector Responsibilities

| Component-and-Connector | Responsibilities | Architectural Style |
|-------------------------|------------------|---------------------|
| | | |

---

## 6. Views of the allocation viewtype

### Deployment view

 %% Placeholder for deployment allocation

---

## 7. Sequence Diagrams

### High Priority User Stories (Round 1)

#### US-1.1: File Upload

#### US-1.2: File Download

---

## 8. Interfaces


---

## 9. Design Decisions

| Driver | Decision | Rationale | Alternatives and trade-off |
|--------|----------|-----------|----------------------------|
| | | | |
