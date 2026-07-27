# RAGFlow Deployment Guide

## Local Development

```bash
cd docker
docker compose -f docker-compose-base.yml -f docker-compose.yml up -d
```

## Production Deployment with GHCR Image

This uses pre-built Docker images from GitHub Container Registry (GHCR).

### 1. Create a Release Tag

```bash
git tag v0.26.4-azure-fix
git push origin v0.26.4-azure-fix
```

This triggers the `docker-release.yml` GitHub Action which:
- Builds the Docker image
- Tags it with the version (`v0.26.4-azure-fix`, `latest`, commit SHA)
- Pushes to `ghcr.io/flkmhd/ragflow`

### 2. Deploy on Server

```bash
cd /path/to/ragflow/docker

# Pull the latest image
docker compose -f docker-compose-base.yml -f docker-compose.prod.yml pull

# Or pull a specific version
RAGFLOW_IMAGE=ghcr.io/flkmhd/ragflow:v0.26.4-azure-fix \
  docker compose -f docker-compose-base.yml -f docker-compose.prod.yml pull

# Start the services
docker compose -f docker-compose-base.yml -f docker-compose.prod.yml -p ragflow up -d
```

### 3. Update Version

To deploy a new version, just update the tag:

```bash
git tag v0.26.5
git push origin v0.26.5
```

Wait for the GitHub Action to complete, then on the server:

```bash
docker compose -f docker-compose-base.yml -f docker-compose.prod.yml pull
docker compose -f docker-compose-base.yml -f docker-compose.prod.yml up -d
```

## Environment Variables

- `RAGFLOW_IMAGE`: Docker image to use (default: `ghcr.io/flkmhd/ragflow:latest`)
- All other variables are in `.env`

## Available Profiles

- `cpu`: Run on CPU
- `gpu`: Run with NVIDIA GPU support

```bash
docker compose -f docker-compose-base.yml -f docker-compose.prod.yml --profile gpu up -d
```

## Workflows

### `docker-ci.yml`
- Triggered on: push to `main`, pull requests
- Action: Builds image (no push) to verify it compiles

### `docker-release.yml`
- Triggered on: push tag `v*.*.*`
- Action: Builds image and pushes to GHCR with semantic versioning tags

## Rollback

To rollback to a previous version:

```bash
RAGFLOW_IMAGE=ghcr.io/flkmhd/ragflow:v0.26.3 \
  docker compose -f docker-compose-base.yml -f docker-compose.prod.yml up -d
```

## View Image Tags

```bash
docker search ghcr.io/flkmhd/ragflow
# Or via GitHub API
curl https://api.github.com/users/flkmhd/packages/container/ragflow/versions
```
