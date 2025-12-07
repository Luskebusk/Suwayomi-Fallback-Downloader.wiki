# Configuration Guide

Complete reference for all configuration options.

## Environment Variables

All settings are configured in `docker-compose.yml` under the `environment` section.

### Connection Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `SUWAYOMI_URL` | `http://localhost:4567/api/graphql` | Suwayomi GraphQL API endpoint |
| `SUWAYOMI_USER` | `username` | Suwayomi username (if authentication enabled) |
| `SUWAYOMI_PASS` | `password` | Suwayomi password (if authentication enabled) |

**Example:**
```yaml
SUWAYOMI_URL: "http://suwayomi:4567/api/graphql"
SUWAYOMI_USER: "admin"
SUWAYOMI_PASS: "mypassword123"
```

### File System Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `DOWNLOADS_PATH` | `/downloads/mangas` | Path inside container to manga downloads |
| `CHOWN_UID` | `1000` | User ID for file ownership |
| `CHOWN_GID` | `1000` | Group ID for file ownership |

**Important:** The volume mount must map to the exact same location Suwayomi uses.

**Example:**
```yaml
DOWNLOADS_PATH: "/downloads/mangas"
CHOWN_UID: "1000"
CHOWN_GID: "1000"

volumes:
  - /mnt/storage/manga:/downloads/mangas  # Host path : Container path
```

### Monitoring Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `CHECK_INTERVAL` | `60` | How often to check for failed downloads (seconds) |
| `MAX_CONCURRENT_FALLBACKS` | `3` | Maximum parallel fallback downloads |
| `MAX_SOURCE_RETRY_LOOPS` | `3` | How many times to loop through all sources before giving up |
| `TITLE_MATCH_THRESHOLD` | `0.85` | Minimum similarity score for manga title matching (0-1) |
| `DOWNLOAD_WAIT_TIMEOUT` | `300` | Maximum time to wait for downloads (seconds) |
| `DOWNLOAD_CHECK_INTERVAL` | `5` | How often to check download progress (seconds) |

**Example:**
```yaml
CHECK_INTERVAL: "30"  # Check every 30 seconds
MAX_CONCURRENT_FALLBACKS: "5"  # Allow 5 parallel fallbacks
MAX_SOURCE_RETRY_LOOPS: "2"  # Try all sources twice before giving up
```

**Source Retry Logic:**
The script intelligently remembers which sources were tried for each failure and cycles through all available sources multiple times. With 8 sources and `MAX_SOURCE_RETRY_LOOPS: "3"`, the script can attempt up to 24 downloads per failure before giving up.

### Source Priority

Controls which sources are tried and in what order. The script tries each source until one succeeds.

**Format:** Comma-separated list of source IDs

**Default sources (in order):**
```yaml
SOURCE_PRIORITY: >-
  2499283573021220255,  # MangaDex (EN)
  6247824327199706550,  # Asura Scans (EN)
  2528986671771677900,  # Mangakakalot (EN)
  4215511432986138970,  # Mangabat (EN)
  2,                    # Mangahere (EN)
  6084907896154116083,  # MangaFire (EN)
  7890050626002177109,  # Bato.to (EN)
  4972933717624256217   # Comick (EN)
```

**To customize:**
- Reorder sources by moving lines
- Remove sources by deleting lines
- Add sources by adding new lines with source IDs

See [Advanced Configuration](Advanced-Configuration) for finding source IDs.

### Filename Patterns

Defines how each source names its downloaded files.

**Format:** `SOURCE_ID:PREFIX:TRANSFORM_TYPE`
- `SOURCE_ID` - The source ID number
- `PREFIX` - Text added before chapter name (empty for none)
- `TRANSFORM_TYPE` - Either `none` or `colon_to_underscore`

**Default patterns:**
```yaml
SOURCE_FILENAME_PATTERNS: >-
  4215511432986138970:www.mangabats.com_:none,      # Mangabat
  6084907896154116083::colon_to_underscore,         # MangaFire
  2528986671771677900:www.mangakakalot.gg_:none     # Mangakakalot
```

**Examples:**
```yaml
# Source with prefix only
123456:mysite.com_:none

# Source that replaces colons with underscores
789012::colon_to_underscore

# Source with prefix and transformation
345678:www.example.com_:colon_to_underscore
```

## Volume Mounts

The downloads folder must be mounted to the exact same location Suwayomi uses.

**Example configurations:**

```yaml
# Direct path
volumes:
  - /mnt/storage/manga:/downloads/mangas

# Docker volume
volumes:
  - suwayomi_downloads:/downloads/mangas

# Relative path (not recommended)
volumes:
  - ./downloads:/downloads/mangas
```

## Network Configuration

See [Networking Setup](Networking-Setup) for detailed networking configuration based on your setup.

## Complete Example

```yaml
version: '3.8'

services:
  suwayomi-fallback-downloader:
    build: .
    container_name: suwayomi-fallback-downloader
    restart: unless-stopped
    environment:
      SUWAYOMI_URL: "http://suwayomi:4567/api/graphql"
      SUWAYOMI_USER: "admin"
      SUWAYOMI_PASS: "securepassword"
      DOWNLOADS_PATH: "/downloads/mangas"
      CHOWN_UID: "1000"
      CHOWN_GID: "1000"
      CHECK_INTERVAL: "45"
      MAX_CONCURRENT_FALLBACKS: "5"
      SOURCE_PRIORITY: "2499283573021220255,6247824327199706550,2528986671771677900"
    
    volumes:
      - /mnt/storage/manga:/downloads/mangas
    
    networks:
      - suwayomi_network

networks:
  suwayomi_network:
    external: true
```

## Applying Changes

After modifying `docker-compose.yml`:

```bash
docker-compose down
docker-compose up -d --build
```

Check logs to verify:
```bash
docker-compose logs -f
```
