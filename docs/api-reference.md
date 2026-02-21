# API Reference

## Authentication

All API requests require a valid session token:
```
Authorization: Bearer <session_token>
```

## Endpoints

### GET /api/reviews

Fetch pending PR reviews.

| Parameter | Type | Description |
|-----------|------|-------------|
| `org` | string | Filter by organization |
| `type` | string | Owner type: `personal` or `org` |

### GET /api/orgs

List organizations the authenticated user belongs to.

Returns personal account and org list with avatars and types.
