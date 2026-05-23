# InvenTree on Railway

Open-source inventory management system deployed on Railway.

## Services

| Service | Image | Purpose |
|---------|-------|---------|
| `inventree-server` | `inventree/inventree:stable` | Web app + API |
| `inventree-worker` | `inventree/inventree:stable` | Async task queue |
| `inventree-db` | `postgres:15` | Primary database |
| `inventree-cache` | `redis:7-alpine` | Cache + queue broker |
| `inventree-minio` | `minio/minio` | Media file storage |

## Deploy to Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template)

### Manual steps

1. Fork or clone this repo
2. Create a new Railway project and link this repo
3. Set the required environment variables (see `.env.example`)
4. Railway auto-assigns `PORT` and `RAILWAY_PUBLIC_DOMAIN`

## Required Environment Variables

| Variable | Description |
|----------|-------------|
| `INVENTREE_DB_PASSWORD` | PostgreSQL password |
| `INVENTREE_SECRET_KEY` | Long random string (50+ chars) |
| `INVENTREE_ADMIN_PASSWORD` | Initial admin password |
| `INVENTREE_ADMIN_EMAIL` | Initial admin email |
| `MINIO_ROOT_PASSWORD` | MinIO root password |

Copy `.env.example` to `.env` for local development.

## First Login

After deploy, navigate to your Railway public URL and log in with:
- **Username:** value of `INVENTREE_ADMIN_USER` (default: `admin`)
- **Password:** value of `INVENTREE_ADMIN_PASSWORD`
