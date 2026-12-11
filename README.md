# Firefox Docker

Headless Firefox in Docker using `jlesage/firefox` (web VNC access on port 5800).

## Quick Start

```bash
# 1. Configure environment variables
cp .env.example .env
# Edit .env with your paths and resource settings

# 2. Validate configuration
docker compose config

# 3. Start
docker compose up -d
```

## Access

| Interface | Port | URL |
|---|---|---|
| VNC Web | 5800 | `http://<host>:5800` |

## Configuration with .env

This project uses a `.env` file for sensitive, environment-specific configuration.

1. Copy the template:
   ```bash
   cp .env.example .env
   ```
2. Edit `.env` with your values.
3. Validate the configuration:
   ```bash
   docker compose config
   ```
4. Start:
   ```bash
   docker compose up -d
   ```

**Main variables:**
- `FIREFOX_CONFIG_PATH`: Host path for the persistent Firefox profile
- `TZ`: Time zone
- `WEB_AUDIO`: Enable audio (1=yes)
- `LIBVA_DRIVER_NAME`: VA-API driver for hardware acceleration (iHD for Intel)
- `DISPLAY_WIDTH`, `DISPLAY_HEIGHT`: Virtual display resolution
- `SHM_SIZE`: Shared memory (required for WebGL/video)
- `CPUS`, `MEM_LIMIT`, `MEM_RESERVATION`, `PIDS_LIMIT`: Resource limits

> **⚠️ Security**: The `.env` file is listed in `.gitignore` and **must not be committed to Git**. Use `.env.example` as a reference.

## Volumes

- `${FIREFOX_CONFIG_PATH}` → `/config` (Firefox profile, preferences, history)

## Devices

- `/dev/dri` → `/dev/dri` (GPU for video acceleration)
- `/dev/snd` → `/dev/snd` (audio)

## Security

- `init: true` — Reaps zombie processes
- `no-new-privileges:true` — Prevents privilege escalation
- Resource limits (CPU, RAM, PIDs) are configured

## Notes

- Requires an Intel GPU with the iHD driver for VA-API acceleration.
- `SHM_SIZE=1gb` is critical for WebGL and video playback.
- For secure remote access, use Tailscale/VPN; do not expose port 5800 to the internet.
- The VNC password is randomly generated on first startup (see logs: `docker compose logs firefox`).