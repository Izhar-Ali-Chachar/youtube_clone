# API Specification

Version: 1.0

Base URL

/api/v1

---

# Authentication

## POST /auth/register

Description

Register a new user.

Authentication

None

Request

{
  email,
  username,
  password
}

Response

201 Created

{
  user_id,
  message
}

Errors

400 Validation Error

409 Email Already Exists

---

## POST /auth/login

Authentication

None

Request

{
  email,
  password
}

Response

200

{
  access_token,
  refresh_token,
  expires_in
}

Errors

401 Invalid Credentials

---

## POST /auth/refresh

Request

{
  refresh_token
}

Response

{
  access_token
}

---

## POST /auth/logout

Authentication

JWT

Response

204

---

# User

## GET /users/me

Authentication

JWT

Returns current profile.

---

## GET /users/{user_id}

Public

Returns public profile.

---

## PATCH /users/me

Authentication

JWT

Updates

- avatar
- banner
- bio
- display_name

---

## DELETE /users/me

Authentication

JWT

Deletes account.

---

# Videos

## POST /videos

Authentication

JWT

Creates video metadata.

---

## GET /videos/{video_id}

Public

Returns video metadata.

---

## PATCH /videos/{video_id}

Authentication

Owner

Updates

- title
- description
- visibility
- tags

---

## DELETE /videos/{video_id}

Authentication

Owner/Admin

Deletes video.

---

## GET /videos

Query Parameters

page

limit

category

sort

Returns paginated videos.

---

# Upload

## POST /uploads

Authentication

JWT

Returns upload URL.

---

## GET /uploads/{upload_id}

Returns upload status.

---

# Comments

## POST /comments

Authentication

JWT

Request

{
    video_id,
    content
}

---

## POST /comments/{comment_id}/reply

Authentication

JWT

---

## PATCH /comments/{comment_id}

Authentication

Owner

---

## DELETE /comments/{comment_id}

Authentication

Owner/Admin

---

## GET /videos/{video_id}/comments

Public

Pagination supported.

---

# Likes

## POST /videos/{video_id}/like

Authentication

JWT

---

## DELETE /videos/{video_id}/like

Authentication

JWT

---

## POST /comments/{comment_id}/like

Authentication

JWT

---

## DELETE /comments/{comment_id}/like

Authentication

JWT

---

# Subscription

## POST /channels/{channel_id}/subscribe

Authentication

JWT

---

## DELETE /channels/{channel_id}/subscribe

Authentication

JWT

---

## GET /channels/{channel_id}/subscribers

Public

---

# Playlist

## POST /playlists

Authentication

JWT

---

## GET /playlists

Authentication

JWT

---

## PATCH /playlists/{playlist_id}

Authentication

Owner

---

## DELETE /playlists/{playlist_id}

Authentication

Owner

---

## POST /playlists/{playlist_id}/videos

Authentication

Owner

---

## DELETE /playlists/{playlist_id}/videos/{video_id}

Authentication

Owner

---

# History

## GET /history

Authentication

JWT

---

## DELETE /history

Authentication

JWT

---

# Search

## GET /search

Query

q

category

page

limit

Returns

Videos

Channels

Users

---

# Feed

## GET /feed/home

Authentication

Optional

---

## GET /feed/subscriptions

Authentication

JWT

---

## GET /feed/trending

Public

---

# Notifications

## GET /notifications

Authentication

JWT

---

## PATCH /notifications/{id}/read

Authentication

JWT

---

# Health

Every service exposes

GET /health

Returns

{
    status
}

---

# Metrics

Every service exposes

GET /metrics

Prometheus format.

---

# API Standards

Authentication

Authorization: Bearer <token>

Content-Type

application/json

Timezone

UTC

IDs

UUID

Pagination

page

limit

Sorting

sort

Filtering

query parameters

---

# HTTP Status Codes

200 OK

201 Created

202 Accepted

204 No Content

400 Bad Request

401 Unauthorized

403 Forbidden

404 Not Found

409 Conflict

422 Validation Error

429 Too Many Requests

500 Internal Server Error

503 Service Unavailable

---

# Versioning

All endpoints start with

/api/v1

Future versions

/api/v2