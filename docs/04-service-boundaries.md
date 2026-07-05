# Principles

Each service:

- Owns one business capability
- Owns its own database
- Exposes its own API
- Publishes events
- Consumes events
- Can be deployed independently

---

# 1. API Gateway

## Responsibility

Entry point for all client requests.

## Owns

Nothing.

## Responsibilities

- Route requests
- Validate JWT
- Rate limiting
- Request logging
- Correlation ID
- Response aggregation (if needed)

## Database

None

## Publishes

None

## Consumes

None

## Dependencies

- Auth Service
- All API Services

---

# 2. Auth Service

## Responsibility

Identity and authentication.

## Owns

- User credentials
- Passwords
- Tokens

## Database

auth_db

## Tables

- users
- refresh_tokens
- email_verifications
- password_resets

## REST APIs

POST /register

POST /login

POST /refresh

POST /logout

POST /verify-email

POST /forgot-password

POST /reset-password

## Publishes

user.created

user.deleted

## Consumes

None

---

# 3. User Service

## Responsibility

User profile management.

## Owns

- Username
- Avatar
- Banner
- Bio
- Preferences

## Database

user_db

## Tables

- profiles

## REST APIs

GET /users/{id}

PATCH /users/{id}

DELETE /users/{id}

## Publishes

user.updated

## Consumes

user.created

---

# 4. Channel Service

## Responsibility

Creator channels.

## Owns

- Channel information
- Branding
- Subscriber count

## Database

channel_db

## Tables

- channels

## REST APIs

POST /channels

GET /channels/{id}

PATCH /channels/{id}

DELETE /channels/{id}

## Publishes

channel.created

channel.updated

## Consumes

subscription.created

subscription.deleted

---

# 5. Video Service

## Responsibility

Video metadata.

## Owns

- Title
- Description
- Tags
- Visibility
- Duration
- Processing status
- Thumbnail URL

## Does NOT own

Video files.

## Database

video_db

## Tables

- videos

## REST APIs

POST /videos

GET /videos/{id}

PATCH /videos/{id}

DELETE /videos/{id}

GET /channels/{id}/videos

## Publishes

video.created

video.deleted

video.published

## Consumes

video.encoded

thumbnail.created

---

# 6. Upload Service

## Responsibility

Uploading files.

## Owns

Upload lifecycle only.

## Database

None

## Storage

MinIO / S3

## REST APIs

POST /uploads

GET /uploads/{id}

## Publishes

video.uploaded

## Consumes

None

---

# 7. Encoding Service

## Responsibility

Video transcoding.

## Owns

Nothing.

## Database

None

## Consumes

video.uploaded

## Publishes

video.encoded

---

# 8. Thumbnail Service

## Responsibility

Thumbnail generation.

## Owns

Nothing.

## Database

None

## Consumes

video.encoded

## Publishes

thumbnail.created

---

# 9. Comment Service

## Responsibility

Comments and replies.

## Database

comment_db

## Tables

- comments

## REST APIs

POST /comments

PATCH /comments/{id}

DELETE /comments/{id}

GET /videos/{id}/comments

## Publishes

comment.created

comment.deleted

## Consumes

None

---

# 10. Like Service

## Responsibility

Likes.

## Database

like_db

## Tables

- video_likes
- comment_likes

## REST APIs

POST /likes

DELETE /likes

GET /videos/{id}/likes

## Publishes

like.created

like.deleted

## Consumes

None

---

# 11. Subscription Service

## Responsibility

Subscriptions.

## Database

subscription_db

## Tables

- subscriptions

## REST APIs

POST /subscribe

DELETE /subscribe

GET /channels/{id}/subscribers

## Publishes

subscription.created

subscription.deleted

## Consumes

None

---

# 12. Playlist Service

## Responsibility

User playlists.

## Database

playlist_db

## Tables

- playlists
- playlist_items

## REST APIs

POST /playlists

PATCH /playlists/{id}

DELETE /playlists/{id}

POST /playlists/{id}/videos

## Publishes

playlist.created

playlist.updated

## Consumes

None

---

# 13. History Service

## Responsibility

Watch history.

## Database

history_db

## Tables

- watch_history

## REST APIs

GET /history

DELETE /history

## Publishes

history.updated

## Consumes

video.viewed

---

# 14. Search Service

## Responsibility

Search.

## Database

OpenSearch

## REST APIs

GET /search

## Publishes

None

## Consumes

video.published

video.deleted

channel.updated

user.updated

---

# 15. Feed Service

## Responsibility

Generate user feeds.

## Database

Redis (cache)

## REST APIs

GET /feed/home

GET /feed/subscriptions

GET /feed/trending

## Publishes

None

## Consumes

recommendation.updated

---

# 16. Recommendation Service

## Responsibility

Recommend videos.

## Database

recommendation_db (or Redis cache)

## Consumes

history.updated

like.created

subscription.created

video.viewed

## Publishes

recommendation.updated

---

# 17. Notification Service

## Responsibility

Notify users.

## Database

notification_db

## Tables

- notifications

## Consumes

comment.created

like.created

subscription.created

video.published

## Publishes

notification.sent

---

# 18. Analytics Service

## Responsibility

Collect analytics.

## Database

ClickHouse

## Consumes

video.viewed

video.started

video.completed

comment.created

like.created

subscription.created

## Publishes

None

---

# Service Communication Rules

## REST

Used when:

- Immediate response required
- Read operations
- Authentication
- CRUD

Examples

Gateway → Auth

Gateway → Video

Gateway → User

---

## Kafka

Used when:

- Background work
- Notifications
- Analytics
- Encoding
- Search indexing

---

# Service Ownership Rules

Each service owns:

- Database
- Business logic
- API
- Events

No service may:

- Access another service's database
- Modify another service's data directly
- Depend on internal implementation of another service

Communication must occur only through:

- REST APIs
- Events