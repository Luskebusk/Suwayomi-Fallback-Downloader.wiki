# Suwayomi Fallback Downloader

Automatically recover failed manga chapter downloads in Suwayomi by trying alternative sources.

## What It Does

When a manga chapter fails to download from its primary source (due to rate limiting, server issues, or source problems), this script automatically:

1. Detects the failed download in your Suwayomi queue
2. Searches for the same manga on alternative sources (in priority order)
3. Downloads the chapter from the first available source
4. Moves and renames the file to match your primary source's naming convention
5. Updates Suwayomi to mark the chapter as downloaded

All chapters stay organized under their original source - users never know a different source was used.

## Key Features

- **Automatic Recovery** - No manual intervention needed
- **Parallel Downloads** - Downloads from multiple sources simultaneously
- **Intelligent Retry System** - Remembers tried sources and cycles through alternatives
- **Smart Matching** - Finds the correct manga even with title variations
- **Source Priority** - Configure which sources to try first
- **File Organization** - Maintains your existing folder structure and source tracking
- **Docker Ready** - Easy deployment with docker-compose
- **Fully Configurable** - All settings via environment variables

## System Requirements

- Docker and Docker Compose
- Suwayomi server (v2.1.2019+ tested)
- Shared access to Suwayomi's download folder
- CBZ format downloads (this script is designed for CBZ files only)

## Quick Links

- [Quick Start Guide](Quick-Start) - Get up and running in 5 minutes
- [Configuration Guide](Configuration-Guide) - Customize sources and settings
- [Networking Setup](Networking-Setup) - Connect to your Suwayomi instance
- [Advanced Configuration](Advanced-Configuration) - Custom sources and performance tuning
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Version Information

Current Version: v1.1.2

The script automatically checks for updates on startup and notifies you when a new version is available.

**Latest improvements:**
- Intelligent source retry system with configurable loops
- Original source tracking preserved across retry attempts
- Enhanced parallel download support

## About

This project was created to solve persistent download failures due to rate limiting and source instability. Made in collaboration with AI.

**License:** MIT