# Troubleshooting

Solutions to common issues and problems.

## Connection Issues

### Cannot Connect to Suwayomi

**Symptoms:**
- Logs show connection errors
- "Could not connect to Suwayomi" messages

**Solutions:**

1. **Verify Suwayomi is running:**
   ```bash
   docker ps | grep suwayomi
   ```

2. **Test connectivity:**
   ```bash
   docker exec suwayomi-fallback-downloader wget -O- http://suwayomi:4567
   ```

3. **Check the URL format:**
   - Container name: `http://suwayomi:4567/api/graphql`
   - IP address: `http://192.168.1.100:4567/api/graphql`
   - Host machine: `http://host.docker.internal:4567/api/graphql`

4. **Verify networking:**
   - See [Networking Setup](Networking-Setup) for your scenario
   - Ensure both containers are on the same network
   - Check network configuration in docker-compose.yml

### Authentication Failed

**Symptoms:**
- "401 Unauthorized" errors
- Authentication errors in logs

**Solutions:**

1. **Check Suwayomi authentication settings:**
   - Open Suwayomi settings
   - Look for "Enable Basic Authentication"

2. **Update credentials:**
   ```yaml
   SUWAYOMI_USER: "your_actual_username"
   SUWAYOMI_PASS: "your_actual_password"
   ```

3. **If no authentication:**
   - Leave default values (`username` / `password`)
   - Suwayomi will ignore them

4. **Restart after changes:**
   ```bash
   docker-compose down
   docker-compose up -d
   ```

### DNS Resolution Failed

**Symptoms:**
- "Could not resolve host: suwayomi"
- Name resolution errors

**Solutions:**

1. **Use IP address instead:**
   ```bash
   # Find Suwayomi's IP
   docker inspect suwayomi | grep IPAddress
   
   # Update URL
   SUWAYOMI_URL: "http://172.17.0.2:4567/api/graphql"
   ```

2. **Check network configuration:**
   - Both containers must be on the same network
   - Verify with: `docker network inspect network_name`

3. **Verify container name:**
   ```bash
   docker ps --format "{{.Names}}"
   ```

## File System Issues

### Permission Denied Errors

**Symptoms:**
- "Permission denied" when writing files
- "Could not chown" warnings

**Solutions:**

1. **Check file ownership:**
   ```bash
   ls -la /path/to/downloads
   ```

2. **Update CHOWN_UID and CHOWN_GID:**
   ```bash
   # Find your IDs
   id -u  # User ID
   id -g  # Group ID
   
   # Update docker-compose.yml
   CHOWN_UID: "1000"  # Your user ID
   CHOWN_GID: "1000"  # Your group ID
   ```

3. **Fix existing permissions:**
   ```bash
   sudo chown -R 1000:1000 /path/to/downloads
   ```

4. **Restart container:**
   ```bash
   docker-compose down
   docker-compose up -d
   ```

### Downloads Path Not Found

**Symptoms:**
- "Directory not found" errors
- Cannot locate manga folders

**Solutions:**

1. **Verify volume mount:**
   ```bash
   docker inspect suwayomi-fallback-downloader | grep -A 5 Mounts
   ```

2. **Check Suwayomi's download path:**
   - Must be the exact same path
   - Check Suwayomi's docker-compose.yml

3. **Example correct setup:**
   ```yaml
   # Suwayomi
   volumes:
     - /mnt/storage/manga:/downloads/mangas
   
   # Fallback Downloader
   volumes:
     - /mnt/storage/manga:/downloads/mangas  # Same host path
   ```

4. **Verify path exists:**
   ```bash
   docker exec suwayomi-fallback-downloader ls -la /downloads/mangas
   ```

### Downloaded File Not Found

**Symptoms:**
- "Could not find downloaded CBZ file"
- Files don't appear after download

**Solutions:**

1. **Check if download actually completed:**
   - Look in Suwayomi's download queue
   - Verify state is FINISHED, not ERROR

2. **Verify file system access:**
   ```bash
   docker exec suwayomi-fallback-downloader ls -la /downloads/mangas
   ```

3. **Check source folder structure:**
   - Files should be in: `/downloads/mangas/SOURCE_NAME/MANGA_NAME/`
   - Script searches based on source folder name

4. **Check logs for file path:**
   ```bash
   docker-compose logs -f | grep "Found CBZ"
   ```

### Mixed File Ownership

**Symptoms:**
- Some files owned by root, others by user
- Inconsistent permissions

**Solution:**

Fix ownership of all files:
```bash
sudo chown -R 1000:1000 /path/to/downloads
```

Set correct IDs in docker-compose.yml:
```yaml
CHOWN_UID: "1000"
CHOWN_GID: "1000"
```

## Recovery Issues

### No Alternative Sources Found

**Symptoms:**
- "Could not find alternative source" messages
- No fallback downloads triggered

**Possible Causes:**

1. **Manga doesn't exist on other sources:**
   - Try searching manually on different sources
   - Some manga are exclusive to certain sources

2. **Title matching failed:**
   - Titles may differ significantly between sources
   - Adjust similarity threshold (advanced)

3. **Sources are down:**
   - Multiple sources may be temporarily unavailable
   - Check source status manually

**Solutions:**

1. **Add more sources:**
   - Edit `SOURCE_PRIORITY` in docker-compose.yml
   - Include sources you know have the manga

2. **Check source IDs:**
   - Verify source IDs are correct
   - See [Advanced Configuration](Advanced-Configuration)

3. **Wait and retry:**
   - Failed downloads remain in queue
   - Script retries every CHECK_INTERVAL seconds

4. **Increase retry loops:**
   - Set `MAX_SOURCE_RETRY_LOOPS` higher in docker-compose.yml
   - Script will cycle through all sources multiple times
   - Example: `MAX_SOURCE_RETRY_LOOPS: "5"` tries each source up to 5 times

### Chapter Not Found on Alternative Source

**Symptoms:**
- "Chapter X not found" messages
- Script tries multiple sources without success

**Possible Causes:**

1. **Different chapter numbering:**
   - Some sources use different numbering schemes
   - Chapter 5 on one source might be Chapter 4.5 on another

2. **Chapter not yet available:**
   - Alternative source hasn't published it yet
   - Need to wait for source to update

3. **Chapter combined/split differently:**
   - Some sources merge multiple chapters
   - Others split single chapters into parts

**Solutions:**

1. **Add more fallback sources:**
   - Increases chances of finding the chapter
   - Edit SOURCE_PRIORITY

2. **Manual download:**
   - Download directly from alternative source
   - Place in correct folder manually

3. **Wait for source update:**
   - Alternative sources may publish later
   - Script will retry automatically

4. **Check retry loop progress:**
   - Script remembers which sources were tried
   - Logs show "Completed loop X/Y, retrying all sources"
   - Adjust `MAX_SOURCE_RETRY_LOOPS` if needed

### Downloads Not Being Detected

**Symptoms:**
- Failed downloads exist but script doesn't process them
- No activity in logs

**Solutions:**

1. **Verify script is running:**
   ```bash
   docker ps | grep suwayomi-fallback
   docker-compose logs -f
   ```

2. **Check download state in Suwayomi:**
   - Failed downloads must be in ERROR state
   - Script only processes ERROR state downloads

3. **Verify CHECK_INTERVAL:**
   ```yaml
   CHECK_INTERVAL: "60"  # Checks every 60 seconds
   ```

4. **Check for errors in logs:**
   ```bash
   docker-compose logs --tail=100 | grep ERROR
   ```

5. **Restart the container:**
   ```bash
   docker-compose restart
   ```

## Performance Issues

### Too Many Parallel Downloads

**Symptoms:**
- System slowdown
- Network saturation
- Source rate limiting

**Solution:**

Reduce concurrent fallbacks:
```yaml
MAX_CONCURRENT_FALLBACKS: "1"  # Down from default 3
```

### Rate Limiting from Sources

**Symptoms:**
- Sources temporarily blocking requests
- 429 (Too Many Requests) errors
- Slow downloads

**Solutions:**

1. **Reduce parallel downloads:**
   ```yaml
   MAX_CONCURRENT_FALLBACKS: "2"
   ```

2. **Increase check interval:**
   ```yaml
   CHECK_INTERVAL: "120"  # Check less frequently
   ```

3. **Wait for rate limit to expire:**
   - Usually 5-15 minutes
   - Script will retry automatically

4. **Remove problematic sources:**
   - Edit SOURCE_PRIORITY
   - Remove sources that frequently rate limit

### Slow Download Detection

**Symptoms:**
- Long delay before fallback starts
- Downloads take too long

**Solution:**

Reduce check interval:
```yaml
CHECK_INTERVAL: "30"  # Check every 30 seconds instead of 60
```

Reduce timeout:
```yaml
DOWNLOAD_WAIT_TIMEOUT: "180"  # 3 minutes instead of 5
```

## Debug Mode

### Enable Verbose Logging

Run without detached mode to see all output:

```bash
docker-compose down
docker-compose up  # No -d flag
```

Press Ctrl+C to stop.

### Check Recent Logs

```bash
# Last 100 lines
docker-compose logs --tail=100

# Follow new logs
docker-compose logs -f

# Filter for specific terms
docker-compose logs -f | grep "ERROR\|WARNING"
```

### Inspect Container

```bash
# Enter container shell
docker exec -it suwayomi-fallback-downloader /bin/sh

# Check network from inside
wget -O- http://suwayomi:4567

# Check file system
ls -la /downloads/mangas

# Exit
exit
```

### Test GraphQL Connection

```bash
# From inside container
docker exec -it suwayomi-fallback-downloader sh

# Test GraphQL endpoint
wget --header="Content-Type: application/json" \
     --post-data='{"query":"{ sources { nodes { id displayName } } }"}' \
     --auth-no-challenge \
     --user=username \
     --password=password \
     http://suwayomi:4567/api/graphql

exit
```

## Container Won't Start

### Check Docker Logs

```bash
docker-compose logs
```

### Common Startup Issues

1. **Port conflict:**
   - Check if another container uses the same ports
   - `docker ps` to see port mappings

2. **Volume mount error:**
   - Path doesn't exist on host
   - Insufficient permissions

3. **Network doesn't exist:**
   - Create network first: `docker network create network_name`
   - Or remove network configuration

4. **Build errors:**
   ```bash
   docker-compose build --no-cache
   docker-compose up -d
   ```

## Still Need Help?

If these solutions don't help:

1. **Check logs:**
   ```bash
   docker-compose logs --tail=200 > logs.txt
   ```

2. **Create an issue on GitHub:**
   - Include log output
   - Describe your setup (Docker version, OS, etc.)
   - Explain what you've already tried

3. **Verify versions:**
   ```bash
   docker --version
   docker-compose --version
   ```

Repository: https://github.com/Luskebusk/Suwayomi-Fallback-Downloader
