# Quick Start Guide

Get the Suwayomi Fallback Downloader running in 5 minutes.

## Prerequisites

Before starting, ensure you have:

- Docker and Docker Compose installed
- Suwayomi server running (Docker or standalone)
- Access to Suwayomi's download folder

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/Luskebusk/Suwayomi-Fallback-Downloader.git
cd Suwayomi-Fallback-Downloader
```

### 2. Configure Basic Settings

Edit `docker-compose.yml` and update these required settings:

```yaml
environment:
  # Connection to Suwayomi
  SUWAYOMI_URL: "http://suwayomi:4567/api/graphql"
  SUWAYOMI_USER: "username"  # Your username (or leave default if no auth)
  SUWAYOMI_PASS: "password"  # Your password (or leave default if no auth)

volumes:
  # Must match Suwayomi's download path exactly
  - /path/to/your/suwayomi/downloads:/downloads/mangas
```

### 3. Set File Permissions

Run these commands on your host machine:

```bash
id -u  # Returns your user ID (e.g., 1000)
id -g  # Returns your group ID (e.g., 1000)
```

Update `docker-compose.yml` with these values:

```yaml
CHOWN_UID: "1000"  # Your user ID
CHOWN_GID: "1000"  # Your group ID
```

### 4. Configure Networking (If Suwayomi is in Docker)

Find your Suwayomi network:

```bash
docker network ls
docker inspect suwayomi | grep NetworkMode
```

Uncomment and update the network section in `docker-compose.yml`:

```yaml
networks:
  - your_suwayomi_network_name

networks:
  your_suwayomi_network_name:
    external: true
```

See [Networking Setup](Networking-Setup) for detailed networking configuration.

### 5. Start the Container

```bash
docker-compose up -d
```

### 6. Verify It's Working

Check the logs:

```bash
docker-compose logs -f
```

You should see:

```
============================================================
Suwayomi Fallback Downloader v1.1.0
============================================================
Suwayomi URL: http://suwayomi:4567/api/graphql
Downloads path: /downloads/mangas
Check interval: 60s
Max concurrent fallbacks: 3
============================================================
Running latest version: v1.1.0
```

The script will check for failed downloads every 60 seconds.

## Testing

To test if the script can communicate with Suwayomi:

```bash
docker exec suwayomi-fallback-downloader wget -O- http://suwayomi:4567
```

If successful, you'll see HTML output from Suwayomi.

## Next Steps

- [Configuration Guide](Configuration-Guide) - Customize sources and settings
- [Advanced Configuration](Advanced-Configuration) - Add custom sources and filename patterns
- [Troubleshooting](Troubleshooting) - If something isn't working

## Common Issues

**Can't connect to Suwayomi?**
- Check [Networking Setup](Networking-Setup) for your specific scenario

**Permission errors?**
- Verify CHOWN_UID and CHOWN_GID match your file ownership

**No failures being detected?**
- Check that failed downloads show as ERROR state in Suwayomi
- Verify the script is running: `docker-compose logs -f`
