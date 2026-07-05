# Database Principles

- One service owns its data.
- No shared tables.
- No cross-service joins.
- Communication through REST or Kafka only.
- UUIDs are used as primary keys.
- Every table includes:
  - id
  - created_at
  - updated_at

---

# PostgreSQL Instance

youtube_db

Schemas:

auth
user
video
comment
like
subscription
playlist
history
notification

Analytics uses ClickHouse.

Search uses OpenSearch.

Media uses MinIO.

---

# Auth Schema

Tables

## users

Purpose

Stores authentication credentials.

Columns

id (UUID)

email

password_hash

is_verified

is_active

last_login

created_at

updated_at

Indexes

email (unique)

---

## refresh_tokens

Columns

id

user_id

token

expires_at

created_at

Indexes

user_id

token

---

## password_resets

Columns

id

user_id

token

expires_at

used

---

## email_verifications

Columns

id

user_id

token

expires_at

verified

---

# User Schema

## profiles

Columns

id

user_id

username

display_name

bio

avatar_url

banner_url

country

language

created_at

updated_at

Indexes

username (unique)

user_id

---

# Video Schema

## videos

Columns

id

owner_id

title

description

category

visibility

duration

status

thumbnail_url

video_url

views

published_at

created_at

updated_at

Indexes

owner_id

published_at

status

---

## video_tags

Columns

id

video_id

tag

Indexes

video_id

tag

---

# Comment Schema

## comments

Columns

id

video_id

user_id

parent_comment_id

content

is_edited

created_at

updated_at

Indexes

video_id

user_id

parent_comment_id

---

# Like Schema

## video_likes

Columns

id

video_id

user_id

created_at

Unique

(video_id,user_id)

---

## comment_likes

Columns

id

comment_id

user_id

created_at

Unique

(comment_id,user_id)

---

# Subscription Schema

## subscriptions

Columns

id

subscriber_id

channel_id

created_at

Unique

(subscriber_id,channel_id)

---

# Playlist Schema

## playlists

Columns

id

owner_id

title

visibility

created_at

updated_at

---

## playlist_items

Columns

id

playlist_id

video_id

position

created_at

Indexes

playlist_id

---

# History Schema

## watch_history

Columns

id

user_id

video_id

watch_seconds

completed

last_position

last_watched_at

Indexes

user_id

video_id

---

# Notification Schema

## notifications

Columns

id

recipient_id

type

title

body

is_read

created_at

Indexes

recipient_id

is_read

---

# Redis

Purpose

- Rate limiting
- JWT blacklist
- Trending cache
- Feed cache
- Search suggestions
- Session cache

---

# MinIO

Buckets

avatars/

banners/

videos/

thumbnails/

temp/

---

# OpenSearch

Indexes

videos

users

channels

---

# ClickHouse

Tables

video_views

watch_time

likes

comments

subscriptions

search_queries
