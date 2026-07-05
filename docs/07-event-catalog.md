# Event Naming Convention

<domain>.<entity>.<action>

Examples

user.created

video.uploaded

video.encoded

comment.created

subscription.created

---

# Common Event Metadata

Every event contains:

{
    event_id,
    event_type,
    event_version,
    occurred_at,
    producer,
    correlation_id,
    payload
}

---

# User Events

## user.created

Producer

Auth Service

Consumers

- User Service
- Analytics Service

Purpose

Create user profile.

---

## user.updated

Producer

User Service

Consumers

Search Service

---

## user.deleted

Producer

Auth Service

Consumers

- User Service
- Analytics Service

---

# Video Events

## video.created

Producer

Video Service

Consumers

Analytics Service

---

## video.uploaded

Producer

Upload Service

Consumers

Encoding Service

Purpose

Start video encoding.

---

## video.encoded

Producer

Encoding Service

Consumers

- Thumbnail Service
- Video Service

Purpose

Update processing status.

---

## thumbnail.created

Producer

Thumbnail Service

Consumers

Video Service

Purpose

Attach thumbnail.

---

## video.published

Producer

Video Service

Consumers

- Search Service
- Notification Service
- Feed Service
- Analytics Service

Purpose

Video is available.

---

## video.deleted

Producer

Video Service

Consumers

- Search Service
- Analytics Service

---

# Comment Events

## comment.created

Producer

Comment Service

Consumers

- Notification Service
- Analytics Service

---

## comment.deleted

Producer

Comment Service

Consumers

Analytics Service

---

# Like Events

## like.created

Producer

Like Service

Consumers

- Analytics Service
- Recommendation Service
- Notification Service

---

## like.deleted

Producer

Like Service

Consumers

Analytics Service

---

# Subscription Events

## subscription.created

Producer

Subscription Service

Consumers

- Notification Service
- Recommendation Service
- Channel Service
- Analytics Service

---

## subscription.deleted

Producer

Subscription Service

Consumers

Channel Service

---

# Playlist Events

## playlist.created

Producer

Playlist Service

Consumers

Analytics Service

---

## playlist.updated

Producer

Playlist Service

Consumers

Analytics Service

---

# Watch Events

## video.started

Producer

Video Service

Consumers

Analytics Service

---

## video.viewed

Producer

Video Service

Consumers

- History Service
- Recommendation Service
- Analytics Service

Purpose

User watched video.

---

## video.completed

Producer

Video Service

Consumers

Analytics Service

---

# History Events

## history.updated

Producer

History Service

Consumers

Recommendation Service

---

# Recommendation Events

## recommendation.updated

Producer

Recommendation Service

Consumers

Feed Service

---

# Notification Events

## notification.sent

Producer

Notification Service

Consumers

Analytics Service

---

# Search Events

## search.index.updated

Producer

Search Service

Consumers

None

---

# Kafka Topics

users

videos

comments

likes

subscriptions

playlists

history

notifications

analytics

search

recommendations

---

# Retry Policy

If processing fails

↓

Retry 3 times

↓

Exponential Backoff

↓

Dead Letter Queue

---

# Dead Letter Topics

users.dlq

videos.dlq

comments.dlq

notifications.dlq

analytics.dlq

---

# Event Versioning

Every event contains

event_version

Current

1

Future

2

Old consumers continue working until migrated.

---

# Idempotency

Every consumer must process

event_id

only once.

Duplicate events must not create duplicate records.

---

# Ordering

Ordering is required for

- video events
- playlist events
- history events

Ordering is NOT required for

- analytics
- notifications

---

# Delivery Guarantee

Kafka configuration

At-Least-Once

Consumers must be idempotent.

---

# Event Retention

Business Topics

7 days

Analytics Topics

30 days

Dead Letter Topics

14 days

---

# Event Flow Examples

Upload Video

Upload Service

↓

video.uploaded

↓

Encoding Service

↓

video.encoded

↓

Thumbnail Service

↓

thumbnail.created

↓

Video Service

↓

video.published

↓

Search

Notification

Feed

Analytics

---

Watch Video

Video Service

↓

video.viewed

↓

History

Recommendation

Analytics

---

New Comment

Comment Service

↓

comment.created

↓

Notification

Analytics

---

Subscribe

Subscription Service

↓

subscription.created

↓

Channel Service

↓

Recommendation

↓

Notification

↓

Analytics

---

# Rules

- Events are immutable.
- Never update an existing event.
- Never delete an event.
- Consumers own their own retry logic.
- Producers never know who consumes an event.
- Services communicate through contracts, not implementations.