# System Overview

Project: YouTube Clone Backend

Version: 1.0

---

# 1. Overview

The YouTube Clone Backend is a distributed, event-driven microservice application responsible for handling video sharing, user management, media processing, search, recommendations, notifications, analytics, and streaming metadata.

The system follows Domain-Driven Design (DDD) principles by separating business capabilities into independent services. Each service owns its data, business rules, and APIs.

The architecture is designed to:

- Scale horizontally
- Support independent deployments
- Minimize service coupling
- Process long-running tasks asynchronously
- Handle millions of users and videos
- Remain cloud-native

---

# 2. Business Domains

The system is divided into the following domains.

## Identity Domain

Responsible for user identity.

Contains:

- Registration
- Login
- JWT
- Refresh Tokens
- Password Management
- Email Verification

Service:

Auth Service

---

## User Domain

Responsible for profile information.

Contains:

- Username
- Avatar
- Banner
- Bio
- Preferences

Service:

User Service

---

## Channel Domain

Represents creators.

Contains:

- Channel Information
- Subscriber Count
- Channel Branding

Service:

Channel Service

---

## Video Domain

Responsible for video metadata.

Contains:

- Title
- Description
- Visibility
- Tags
- Category
- Processing Status

Service:

Video Service

---

## Media Processing Domain

Responsible for uploaded media.

Contains:

- Upload
- Encoding
- Thumbnail Generation

Services:

Upload Service

Encoding Service

Thumbnail Service

---

## Social Domain

Contains social interactions.

Features:

Comments

Likes

Subscriptions

Services:

Comment Service

Like Service

Subscription Service

---

## Discovery Domain

Responsible for helping users discover content.

Contains:

Search

Trending

Recommendations

Feed

Services:

Search Service

Recommendation Service

Feed Service

---

## Library Domain

Responsible for personal collections.

Contains:

Playlists

Watch Later

History

Services:

Playlist Service

History Service

---

## Communication Domain

Responsible for notifying users.

Contains:

Push Notifications

Emails

WebSocket Notifications

Service:

Notification Service

---

## Analytics Domain

Responsible for metrics.

Contains:

Views

Watch Time

Retention

CTR

Reports

Service:

Analytics Service

---

# 3. User Journey

## Guest

Guest

↓

Search

↓

Watch Public Videos

↓

Register

---

## Registered User

Login

↓

Browse Feed

↓

Watch Video

↓

Comment

↓

Like

↓

Subscribe

↓

History Updated

↓

Recommendation Updated

---

## Creator

Login

↓

Upload Video

↓

Processing

↓

Encoding

↓

Thumbnail Generation

↓

Published

↓

Subscribers Notified

---

## Administrator

Review Reports

↓

Moderate Content

↓

Suspend User

↓

Delete Videos

---

# 4. External Systems

The backend communicates with several infrastructure components.

## PostgreSQL

Purpose

Primary relational database.

Used by

Auth

User

Video

Comment

Playlist

Subscription

---

## Redis

Purpose

Caching

Rate Limiting

Temporary Storage

Session Cache

---

## MinIO

Purpose

Object Storage

Stores

Videos

Thumbnails

Images

---

## Kafka

Purpose

Asynchronous communication.

Examples

Video Uploaded

Comment Created

Notification Requested

Analytics Events

---

## OpenSearch

Purpose

Search Index

Indexes

Videos

Channels

Users

---

## Prometheus

Collects

Metrics

Latency

Memory

CPU

---

## Grafana

Visualizes

Metrics

Dashboards

Alerts

---

## ELK Stack

Responsible for

Centralized Logging

---

## OpenTelemetry

Responsible for

Distributed Tracing

---

# 5. Core Business Flows

## Upload Video

Creator

↓

Upload Service

↓

Object Storage

↓

Kafka Event

↓

Encoding

↓

Thumbnail

↓

Video Published

↓

Search Updated

↓

Subscribers Notified

---

## Watch Video

User

↓

Gateway

↓

Video Service

↓

Metadata

↓

Object Storage/CDN

↓

Analytics Event

↓

History Event

↓

Recommendation Event

---

## Search

User

↓

Gateway

↓

Search Service

↓

OpenSearch

↓

Results

---

## Subscribe

User

↓

Subscription Service

↓

Database

↓

Notification Event

---

## Comment

User

↓

Comment Service

↓

Database

↓

Comment Created Event

↓

Notification

↓

Analytics

---

# 6. High-Level Architecture

                        Client
                           │
                    Load Balancer
                           │
                     API Gateway
                           │
        ┌────────────────────────────────┐
        │                                │
        │      Business Services         │
        │                                │
        └────────────────────────────────┘
                           │
                        Kafka
                           │
          Background Workers
                           │
                    Infrastructure

---

# 7. Service Categories

## API Services

Receive HTTP Requests.

Examples

Auth

Video

Comment

Playlist

---

## Worker Services

Consume Kafka Events.

Examples

Encoding

Thumbnail

Search Index

Recommendation

Analytics

Notification

---

## Infrastructure Services

Redis

Kafka

MinIO

OpenSearch

PostgreSQL

---

# 8. Guiding Principles

The system follows these architectural principles.

## Single Responsibility

Each service owns one business capability.

---

## Database per Service

No shared database.

---

## Event Driven

Services communicate asynchronously whenever possible.

---

## Stateless APIs

API services remain stateless.

---

## Independent Deployment

Each service can be deployed independently.

---

## Fault Isolation

Failure of one service should not stop the platform.

---

## Scalability

Services scale independently based on workload.

---

## Observability

Every service exposes:

- Metrics
- Logs
- Traces
- Health Checks

---

# 9. Future Expansion

The architecture allows future addition of:

- Live Streaming
- Shorts
- AI Recommendations
- Content Moderation AI
- Multi-Region Deployment
- Video Transcoding Farm
- Monetization
- DRM
- Premium Membership

without redesigning the core architecture.