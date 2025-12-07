# Networking Setup

How to connect the Fallback Downloader to your Suwayomi instance.

## Overview

The networking setup depends on how you're running Suwayomi. Choose the scenario that matches your setup:

1. **Both in Docker** - Requires network configuration
2. **Suwayomi on host** - Use host networking
3. **Using IP address** - Alternative approach

## Scenario 1: Both Suwayomi and Fallback in Docker

This is the most common setup and **requires network configuration**.

### Step 1: Find Your Suwayomi Network

```bash
# List all Docker networks
docker network ls

# Inspect Suwayomi container to find its network
docker inspect suwayomi | grep NetworkMode
```

Example output:
```
"NetworkMode": "suwayomi_network"
```

### Step 2: Update docker-compose.yml

Add the network configuration:

```yaml
services:
  suwayomi-fallback-downloader:
    # ... other settings ...
    networks:
      - suwayomi_network  # Use your actual network name

networks:
  suwayomi_network:
    external: true
```

### Step 3: Set the URL

Use the Suwayomi container name:

```yaml
environment:
  SUWAYOMI_URL: "http://suwayomi:4567/api/graphql"
```

The `suwayomi` part is the container name. Find it with:
```bash
docker ps | grep suwayomi
```

### Step 4: Restart

```bash
docker-compose down
docker-compose up -d
```

### Verify Connection

```bash
docker exec suwayomi-fallback-downloader wget -O- http://suwayomi:4567
```

You should see HTML output from Suwayomi.

## Scenario 2: Suwayomi on Host Machine

If Suwayomi is running directly on your host (not in Docker), networking is simpler.

### No Network Configuration Needed

Remove or comment out the networks section in `docker-compose.yml`.

### Update the URL

Choose one of these options:

**For Docker Desktop (Windows/Mac):**
```yaml
SUWAYOMI_URL: "http://host.docker.internal:4567/api/graphql"
```

**For Linux:**
```yaml
# Option 1: Default Docker bridge
SUWAYOMI_URL: "http://172.17.0.1:4567/api/graphql"

# Option 2: Your host's IP
SUWAYOMI_URL: "http://192.168.1.100:4567/api/graphql"
```

**Find your host IP:**
```bash
# Linux/Mac
ip addr show | grep inet
# or
ifconfig

# Windows
ipconfig
```

## Scenario 3: Using IP Address (Universal Alternative)

This works in all scenarios but requires knowing the IP address.

### Find the IP Address

**If Suwayomi is in Docker:**
```bash
docker inspect suwayomi | grep IPAddress
```

**If Suwayomi is on host:**
Use the host's network IP address (see Scenario 2).

### Update the URL

```yaml
SUWAYOMI_URL: "http://192.168.1.100:4567/api/graphql"  # Replace with actual IP
```

### No Network Configuration Needed

Remove or comment out the networks section.

## Common Docker Compose Setups

### Example 1: Same Compose File

If both services are in the same `docker-compose.yml`:

```yaml
version: '3.8'

services:
  suwayomi:
    image: ghcr.io/suwayomi/tachidesk:latest
    ports:
      - "4567:4567"
    volumes:
      - ./downloads:/downloads/mangas
  
  suwayomi-fallback-downloader:
    build: .
    environment:
      SUWAYOMI_URL: "http://suwayomi:4567/api/graphql"
    volumes:
      - ./downloads:/downloads/mangas
    depends_on:
      - suwayomi
```

No network configuration needed - Docker creates a default network.

### Example 2: Separate Compose Files

If services are in different compose files:

**Suwayomi's docker-compose.yml:**
```yaml
networks:
  manga_network:
    name: manga_network
```

**Fallback's docker-compose.yml:**
```yaml
networks:
  manga_network:
    external: true
```

## Troubleshooting Network Issues

### Test Container Communication

From inside the fallback container:

```bash
# Test if Suwayomi is reachable
docker exec suwayomi-fallback-downloader ping suwayomi

# Test if the API responds
docker exec suwayomi-fallback-downloader wget -O- http://suwayomi:4567

# Check DNS resolution
docker exec suwayomi-fallback-downloader nslookup suwayomi
```

### Common Errors

**"Could not resolve host: suwayomi"**
- Containers are not on the same network
- Check network configuration in docker-compose.yml

**"Connection refused"**
- Suwayomi is not running: `docker ps | grep suwayomi`
- Wrong port number in URL
- Firewall blocking connection

**"No route to host"**
- IP address is incorrect
- Host firewall blocking Docker access

### Check Network Configuration

```bash
# See which networks a container is connected to
docker inspect suwayomi-fallback-downloader | grep NetworkMode

# List all containers on a network
docker network inspect suwayomi_network

# See if both containers are on the same network
docker network inspect suwayomi_network | grep Name
```

## Port Configuration

The default Suwayomi port is `4567`. If you changed it:

```yaml
SUWAYOMI_URL: "http://suwayomi:YOUR_PORT/api/graphql"
```

Check Suwayomi's port mapping:
```bash
docker ps | grep suwayomi
```

Look for `0.0.0.0:4567->4567/tcp` or similar.

## Security Considerations

### Authentication

If Suwayomi has Basic Authentication enabled:

```yaml
SUWAYOMI_USER: "your_username"
SUWAYOMI_PASS: "your_password"
```

### Network Isolation

For better security, create a dedicated network:

```bash
docker network create manga_network
```

Then use it in both compose files:
```yaml
networks:
  - manga_network
```

This isolates manga-related containers from other Docker services.
