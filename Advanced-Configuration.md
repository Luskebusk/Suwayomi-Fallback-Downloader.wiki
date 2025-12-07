# Advanced Configuration

Advanced topics for customizing the Fallback Downloader.

## Finding Source IDs

Source IDs are required for adding new sources to the priority list.

### Method 1: Browser Developer Tools

1. Open Suwayomi in your browser
2. Press F12 to open Developer Tools
3. Go to the "Network" tab
4. In Suwayomi, navigate to a source or browse manga
5. Look for GraphQL requests in the Network tab
6. Click on a request and view the payload
7. Find the `sourceId` field

Example GraphQL request:
```json
{
  "variables": {
    "source": "2499283573021220255"
  }
}
```

The number `2499283573021220255` is the source ID.

### Method 2: Suwayomi API

Query all available sources:

```bash
curl -X POST http://localhost:4567/api/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ sources { nodes { id displayName } } }"}'
```

This returns all sources with their IDs and names.

### Method 3: From URLs

Some sources include the ID in the URL:
```
http://localhost:4567/sources/2499283573021220255/popular
```

The number after `/sources/` is the source ID.

## Adding Custom Sources

### Step 1: Get the Source ID

Use one of the methods above to find the source ID.

### Step 2: Add to SOURCE_PRIORITY

Edit `docker-compose.yml`:

```yaml
SOURCE_PRIORITY: >-
  2499283573021220255,  # MangaDex (EN)
  6247824327199706550,  # Asura Scans (EN)
  YOUR_NEW_SOURCE_ID,   # Your Custom Source
  2528986671771677900,  # Mangakakalot (EN)
  # ... rest of sources
```

Sources are tried in order from top to bottom.

### Step 3: Test

```bash
docker-compose down
docker-compose up -d --build
docker-compose logs -f
```

Watch for the script to try your new source when a failure occurs.

## Custom Filename Patterns

Some sources use specific filename patterns. Configure these to ensure proper file handling.

### Understanding the Format

```
SOURCE_ID:PREFIX:TRANSFORM_TYPE
```

- **SOURCE_ID**: The source's numeric ID
- **PREFIX**: Text added before the chapter name (can be empty)
- **TRANSFORM_TYPE**: How to transform the chapter name
  - `none`: No transformation
  - `colon_to_underscore`: Replace `:` with `_`

### Examples

**Source with prefix only:**
```
123456789:www.example.com_:none
```
Result: `www.example.com_Chapter 5.cbz`

**Source with colon transformation:**
```
987654321::colon_to_underscore
```
Result: `Chapter 5_ Part 1.cbz` (if original had colon)

**Source with both:**
```
555555555:site.org_:colon_to_underscore
```
Result: `site.org_Chapter 5_ Part 1.cbz`

### Finding Filename Patterns

1. **Download a chapter from the source manually** through Suwayomi

2. **Check the filename:**
   ```bash
   ls /path/to/downloads/SOURCE_NAME/MANGA_NAME/
   ```

3. **Identify the pattern:**
   - Does it have a prefix? (`www.site.com_`)
   - Are special characters replaced? (`:` becomes `_`)

4. **Add to docker-compose.yml:**
   ```yaml
   SOURCE_FILENAME_PATTERNS: >-
     4215511432986138970:www.mangabats.com_:none,
     6084907896154116083::colon_to_underscore,
     YOUR_SOURCE_ID:YOUR_PREFIX:YOUR_TRANSFORM
   ```

### Multiple Pattern Entries

Separate multiple patterns with commas:

```yaml
SOURCE_FILENAME_PATTERNS: >-
  123456:prefix1_:none,
  789012::colon_to_underscore,
  345678:prefix2_:colon_to_underscore,
  999999:anotherprefix_:none
```

## Advanced Timing Configuration

### Adjust Check Frequency

How often to scan for failed downloads:

```yaml
CHECK_INTERVAL: "30"  # Check every 30 seconds (default: 60)
```

Lower values = faster detection, more API calls.

### Download Timeout

Maximum time to wait for a fallback download:

```yaml
DOWNLOAD_WAIT_TIMEOUT: "600"  # 10 minutes (default: 300)
```

Increase for slow connections or large chapters.

### Progress Check Interval

How often to check download progress:

```yaml
DOWNLOAD_CHECK_INTERVAL: "10"  # Check every 10 seconds (default: 5)
```

Higher values reduce API calls but slower progress updates.

## Parallel Download Configuration

### Concurrent Fallbacks

Control how many fallback downloads run simultaneously:

```yaml
MAX_CONCURRENT_FALLBACKS: "5"  # Allow 5 parallel downloads (default: 3)
```

**Considerations:**
- Higher values = faster recovery
- May trigger rate limiting
- Uses more bandwidth and system resources
- Suwayomi may serialize downloads from the same source

**Recommended values:**
- Slow connection: `1-2`
- Average connection: `3` (default)
- Fast connection with many sources: `5-8`

### Source Retry Loops

Control how many times the script cycles through all sources before giving up:

```yaml
MAX_SOURCE_RETRY_LOOPS: "3"  # Try all sources 3 times (default: 3)
```

**How it works:**
- Loop 1: Try MangaDex → Asura → Mangabat → ... (Mangabat fails)
- Loop 2: Try MangaDex → Asura → MangaFire → ... (MangaFire works!)
- Result: Success after 2 loops

**Considerations:**
- Higher values = more persistent recovery
- With 8 sources and 3 loops = up to 24 download attempts per failure
- Script remembers which sources already failed and won't retry them within the same loop
- Original source folder is always preserved regardless of which source succeeds

**Recommended values:**
- Quick failures: `1` (try each source once)
- Balanced: `3` (default)
- Aggressive recovery: `5-10` (keep trying until sources come back online)

### Title Matching Threshold

Similarity score required to match manga titles:

```yaml
TITLE_MATCH_THRESHOLD: "0.75"  # More lenient matching (default: 0.85)
```

- `1.0` = Exact match required
- `0.85` = Default (recommended)
- `0.7` = More lenient (may cause incorrect matches)
- `0.5` = Very lenient (not recommended)

Lower values help when titles differ significantly between sources.

## Source Organization Strategies

### Strategy 1: Reliability Order

Put most reliable sources first:

```yaml
SOURCE_PRIORITY: >-
  2499283573021220255,  # MangaDex - most reliable
  6247824327199706550,  # Asura Scans - good uptime
  2528986671771677900   # Mangakakalot - fallback
```

### Strategy 2: Speed Order

Put fastest sources first:

```yaml
SOURCE_PRIORITY: >-
  6247824327199706550,  # Asura Scans - fast CDN
  2499283573021220255,  # MangaDex - good speed
  2528986671771677900   # Mangakakalot - slower
```

### Strategy 3: Coverage Order

Put sources with most manga first:

```yaml
SOURCE_PRIORITY: >-
  2499283573021220255,  # MangaDex - huge library
  4972933717624256217,  # Comick - large library
  6247824327199706550   # Asura Scans - specific series
```

### Strategy 4: Quality Order

Put highest quality sources first:

```yaml
SOURCE_PRIORITY: >-
  2499283573021220255,  # MangaDex - official releases
  7890050626002177109,  # Bato.to - HQ scans
  6247824327199706550   # Asura Scans - good quality
```

## Docker Compose Advanced Examples

### With Health Checks

```yaml
services:
  suwayomi-fallback-downloader:
    build: .
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://suwayomi:4567"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### With Resource Limits

```yaml
services:
  suwayomi-fallback-downloader:
    build: .
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          memory: 256M
```

### With Logging Configuration

```yaml
services:
  suwayomi-fallback-downloader:
    build: .
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### Complete Advanced Example

```yaml
version: '3.8'

services:
  suwayomi-fallback-downloader:
    build: .
    container_name: suwayomi-fallback-downloader
    restart: unless-stopped
    
    environment:
      # Connection
      SUWAYOMI_URL: "http://suwayomi:4567/api/graphql"
      SUWAYOMI_USER: "admin"
      SUWAYOMI_PASS: "secure_password"
      
      # File System
      DOWNLOADS_PATH: "/downloads/mangas"
      CHOWN_UID: "1000"
      CHOWN_GID: "1000"
      
      # Timing
      CHECK_INTERVAL: "45"
      DOWNLOAD_WAIT_TIMEOUT: "600"
      DOWNLOAD_CHECK_INTERVAL: "10"
      
      # Behavior
      MAX_CONCURRENT_FALLBACKS: "5"
      TITLE_MATCH_THRESHOLD: "0.8"
      
      # Sources (custom order)
      SOURCE_PRIORITY: >-
        2499283573021220255,
        6247824327199706550,
        2528986671771677900,
        4972933717624256217
      
      # Patterns
      SOURCE_FILENAME_PATTERNS: >-
        4215511432986138970:www.mangabats.com_:none,
        6084907896154116083::colon_to_underscore,
        2528986671771677900:www.mangakakalot.gg_:none
    
    volumes:
      - /mnt/storage/manga:/downloads/mangas:rw
    
    networks:
      - manga_network
    
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
    
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://suwayomi:4567"]
      interval: 30s
      timeout: 10s
      retries: 3
    
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

networks:
  manga_network:
    external: true
```

## Environment-Specific Configurations

### Development

```yaml
environment:
  CHECK_INTERVAL: "10"  # Fast checking
  MAX_CONCURRENT_FALLBACKS: "1"  # Easier to debug
  # Use local paths and test sources
```

### Production

```yaml
environment:
  CHECK_INTERVAL: "60"  # Standard checking
  MAX_CONCURRENT_FALLBACKS: "3"  # Balanced
  # Use stable sources and proper auth
```

### High-Volume

```yaml
environment:
  CHECK_INTERVAL: "30"  # Faster detection
  MAX_CONCURRENT_FALLBACKS: "8"  # Many parallel downloads
  DOWNLOAD_WAIT_TIMEOUT: "900"  # Longer timeout
  # Use fast, reliable sources
```

## Maintenance

### Update Strategy

1. Watch logs for update notifications
2. Check GitHub releases
3. Update version in script
4. Rebuild container:
   ```bash
   docker-compose down
   docker-compose build --no-cache
   docker-compose up -d
   ```

### Backup Configuration

```bash
# Backup docker-compose.yml
cp docker-compose.yml docker-compose.yml.backup

# Backup with timestamp
cp docker-compose.yml "docker-compose.yml.$(date +%Y%m%d)"
```

### Log Management

```bash
# View and save logs
docker-compose logs > fallback-logs.txt

# Clear logs (recreate container)
docker-compose down
docker-compose up -d
```

## Testing Changes

After making configuration changes:

1. **Validate syntax:**
   ```bash
   docker-compose config
   ```

2. **Rebuild:**
   ```bash
   docker-compose down
   docker-compose up -d --build
   ```

3. **Watch logs:**
   ```bash
   docker-compose logs -f
   ```

4. **Test with a known failure:**
   - Manually cause a download to fail in Suwayomi
   - Watch the script recover it

## Performance Tuning

For optimal performance, balance these factors:

- **CHECK_INTERVAL**: Lower = faster detection, more API calls
- **MAX_CONCURRENT_FALLBACKS**: Higher = faster recovery, more resources
- **DOWNLOAD_WAIT_TIMEOUT**: Higher = handles slow downloads, ties up slots longer
- **Source count**: More sources = better coverage, longer search time

Recommended starting point:
```yaml
CHECK_INTERVAL: "60"
MAX_CONCURRENT_FALLBACKS: "3"
DOWNLOAD_WAIT_TIMEOUT: "300"
SOURCE_PRIORITY: "5-8 reliable sources"
```

Adjust based on:
- Your internet speed
- Suwayomi's performance
- Number of frequent failures
- Available system resources
