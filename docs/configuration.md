# Configuration

## GitHub OAuth Scopes

| Scope | Purpose |
|-------|---------|
| `repo` | Access to repository data and PR information |
| `read:org` | List organizations you belong to |

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GITHUB_CLIENT_ID` | OAuth app client ID | Yes |
| `GITHUB_CLIENT_SECRET` | OAuth app client secret | Yes |
| `NEXTAUTH_SECRET` | Session encryption key | Yes |
| `NEXTAUTH_URL` | App URL | Yes |
