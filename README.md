# Multi-Display MagicMirror² Architecture & Replication Guide
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

This document describes how **Apache2**, **PM2**, **MagicMirror²**, and **MMM-RemoteControl** work together to serve multiple independent digital signage displays from a single Linux server under one unified HTTPS domain (`443`).

---

## 1. High-Level Architecture

Rather than running heavy desktop environments on physical display hardware, the server renders all dashboards centrally in **server-only mode**, while Raspbery Pi remote display clients act as lightweight web kiosks pointing to distinct URL subpaths (e.g., `https://<domain>/hallway/`).

```text
[ Raspberry Pi Kiosk Displays ]  (Browser in --kiosk mode; GPU-accelerated)
       |
       |  HTTPS & WebSockets (Port 443)
       |  https://<domain>/<location>/
       v
+-------------------------------------------------------------------+
| 1. APACHE2 (Reverse Proxy & SSL Termination)                      |
|    - Terminates TLS/SSL on port 443                               |
|    - Strips subpath prefix (/hallway/, /lobby/, etc.)             |
|    - Routes /socket.io/ to ws:// and HTTP traffic to http://      |
+-------------------------------------------------------------------+
       |
       |  Internal Loopback (127.0.0.1:8080 - 8084)
       v
+-------------------------------------------------------------------+
| 2. PM2 (Process & Lifecycle Manager)                              |
|    - Runs ~/bin/start-<instance>.sh wrapper scripts               |
|    - Auto-restarts crashed processes & handles boot persistence   |
+-------------------------------------------------------------------+
       |
       |  Spawns Node.js Processes (`exec node serveronly`)
       v
+-------------------------------------------------------------------+
| 3. MAGICMIRROR² INSTANCES (Server-Only Mode)                      |
|    - Isolated directories with independent configs & modules      |
|    - MMM-RemoteControl API pushes live reloads via Socket.IO      |
+-------------------------------------------------------------------+
```

### Instance & Port Mapping

| Display Location | Public URL Path | Internal Port | Installation Directory | PM2 Process Name |
| :--- | :--- | :--- | :--- | :--- |
| **Default** | `/mirror/` | `8080` | `~/MagicMirror-default` | `mm-default` |
| **Hallway** | `/hallway/` | `8081` | `~/MagicMirror-hallway` | `mm-hallway` |
| **Simple** | `/simple/` | `8082` | `~/MagicMirror-simple` | `mm-simple` |
| **Lobby** | `/lobby/` | `8083` | `~/MagicMirror-lobby` | `mm-lobby` |
| **Dept Office** | `/office/` | `8084` | `~/MagicMirror-office` | `mm-office` |

---

## 2. How the Layers Interact

### MagicMirror² (Application Layer)
* **Server-Only Execution:** Each location has its own full clone of MagicMirror² running via `node serveronly` (no local Electron GUI).
* **Localhost Binding:** In each instance's `config/config.js`, `address` is set to `"localhost"` (and `ipWhitelist` restricted to loopback) so internal ports (`8080`–`8084`) are never directly exposed outside the server.
* **Subpath Transparency:** Because Apache strips the URL prefix (e.g., `/hallway/`) before forwarding requests, each MagicMirror instance operates unaware that it lives under a subpath.

### PM2 (Process Management Layer)
* **Wrapper Scripts (`~/bin/start-<instance>.sh`):** PM2 invokes small Bash scripts rather than calling `npm` directly. Each script sets the working directory and uses `exec node serveronly` so PM2 directly tracks the underlying Node.js PID.
* **Zero-Touch Redeploys (`~/bin/deploy-mm-<instance>.sh`):** Deployment scripts validate `config.js` syntax (`node -c`), restart only the target PM2 process, wait for startup, and trigger a remote browser reload without disturbing other displays.

### Apache2 (Reverse Proxy & WebSocket Layer)
* **Unified HTTPS Entry Point:** Apache listens on port `443`, terminates TLS/SSL, and consolidates all displays under one domain.
* **WebSocket Priority:** MagicMirror² and `MMM-RemoteControl` rely on **Socket.IO** for live updates and server-to-client commands. Apache routes `/socket.io/` to `ws://` **before** routing standard HTTP traffic to `http://`.
* **Trailing Slash Enforcement:** `RedirectMatch` rules ensure requests without a trailing slash (e.g., `/hallway`) redirect cleanly to `/hallway/` so relative asset paths resolve properly.

### MMM-RemoteControl (Remote Refresh & Management)
* Each instance runs the `MMM-RemoteControl` module protected by an `apiKey` in `config/config.js`.
* Calling `http://localhost:<port>/api/refresh?apiKey=<KEY>` locally (via deployment or cron scripts) instructs the Node.js backend to broadcast a `REFRESH` event down the active Socket.IO tunnel, forcing remote kiosk browsers to reload their pages without physical access to the displays.

### Client-Side (Raspberry Pi) Display Clients (Hardware, GPU & Kiosk Considerations)
* **Client-Side Rendering Load:** The physical displays are driven by **Raspberry Pi** boards running a lightweight desktop environment with a fullscreen kiosk browser (Chromium). While the central server handles API polling, module logic, and HTML/asset serving, **all visual compositing happens locally on each Pi's browser**. Modules that dynamically scale high-resolution images, play embedded videos/movies, or animate transitions place heavy demands on the Pi's VideoCore GPU.
* **Recommended Hardware & GPU Configuration:**
  * **Hardware Tier:** Use a **Raspberry Pi 4 (4GB+ RAM)** or **Raspberry Pi 5** for displays showing movies or heavy image transitions; older Pi 3 models often struggle with 1080p/4K video decoding and large DOM repaints in Chromium.
  * **Hardware Acceleration:** Ensure the KMS/DRM graphics driver (`dtoverlay=vc4-kms-v3d` in `/boot/firmware/config.txt`) is active and verify in Chromium (`chrome://gpu`) that WebGL and video decode are hardware-accelerated rather than falling back to CPU software rendering.
  * **Thermal & Power Management:** Continuous video decoding and image scaling generate sustained heat—equip each Pi with significant cooling (heatsink + fan case) and an official Raspberry Pi power supply to prevent thermal or under-voltage throttling.
  * **Screen Blanking & Cursor:** Disable screen blanking/DPMS in the desktop session (or via `xset` / Wayland compositor settings) and hide the idle mouse cursor (e.g., `unclutter` on X11 or Wayland's native cursor hiding) so the signage remains uninterrupted.

---

### Remote Display Clients (Hardware & GPU Considerations)
* **Client-Side Rendering Load:** While the server handles API polling, module logic, and HTML/asset serving, *all visual compositing happens locally on each client's browser*. Modules that dynamically scale high-resolution images, play embedded videos/movies, or animate transitions place non-trivial demands on the client's GPU.
* **Lightweight OS, Capable GPU:** Although client machines only need a minimal desktop environment (or X11/Wayland session running a fullscreen kiosk browser), the hardware should support **hardware-accelerated video decoding** and **WebGL/2D canvas compositing**. Ensure hardware acceleration is enabled in the kiosk browser (e.g., verifying `chrome://gpu` in Chromium) so video playback and image scaling do not fall back to CPU software rendering, which can cause frame drops or thermal throttling on low-power SBCs.

---

## 3. Replication & Setup Guide

### Step 1: Clone MagicMirror² Instances
Install Node.js (v20+ recommended) and PM2 (`sudo npm install -g pm2`), then clone an independent copy of MagicMirror² for each display:

```bash
for name in default hallway simple lobby office; do
  git clone https://github.com/MagicMirrorOrg/MagicMirror.git ~/MagicMirror-$name
  (cd ~/MagicMirror-$name && npm run install-mm)
done
```

Inside each `~/MagicMirror-<name>/config/config.js`:
1. Set `port` to its assigned value (`8080`–`8084`).
2. Set `address: "localhost"`.
3. Install and configure `MMM-RemoteControl` with a strong `apiKey`.

### Step 2: Create Wrapper & Deployment Scripts (`~/bin/`)
Create `~/bin` and add the following scripts for each instance (shown below using `hallway` / port `8081` as the template):

**1. Startup Wrapper (`~/bin/start-hallway.sh`):**
```bash
#!/bin/bash
cd "$HOME/MagicMirror-hallway"
exec node serveronly
```

**2. Safe Deploy & Remote Refresh (`~/bin/deploy-mm-hallway.sh`):**
```bash
#!/bin/bash

# Configuration Variables
API_KEY="YOUR_API_KEY"
MM_PORT=8081
MM_DIR="$HOME/MagicMirror-hallway"

echo "Starting MagicMirror deployment..."

# Validate config.js syntax before applying changes
if [ -f "$MM_DIR/config/config.js" ]; then
    echo "Checking config.js for syntax errors..."
    node -c "$MM_DIR/config/config.js" > /dev/null 2>&1
    if [ $? -ne 0 ]; then
        echo "Error: config.js has syntax errors! Deployment aborted."
        exit 1
    fi
    echo "config.js syntax is valid."
else
    echo "Error: config.js not found at $MM_DIR/config/config.js"
    exit 1
fi

# Restart the MagicMirror core server process
echo "Restarting MagicMirror server..."
if command -v pm2 &> /dev/null; then
    pm2 restart mm-hallway > /dev/null 2>&1
else
    echo "Expected pm2 not found."
    exit 1
fi

# Wait briefly for the internal web server to spin up
echo "Waiting for server to become responsive..."
sleep 4

# Fire the secure webhook to force remote browsers to refresh
echo "Pushing global refresh command to remote displays..."
HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "http://localhost:$MM_PORT/api/refresh?apiKey=$API_KEY")

if [ "$HTTP_STATUS" -eq 200 ]; then
    echo "All remote browsers have been ordered to reload."
else
    echo "Warning: Webhook returned HTTP status $HTTP_STATUS. Displays may not have refreshed."
fi
```

*(Optional)* **On-Demand Screen Wake/Refresh (`~/bin/poke-hallways.sh`):**
```bash
#!/bin/bash
curl -s -o /dev/null -w "%{http_code}" "http://localhost:8081/api/refresh?apiKey=YOUR_API_KEY"
```

Make all scripts executable:
```bash
chmod +x ~/bin/*.sh
```

### Step 3: Register Processes with PM2
Start each wrapper script in PM2 and save the process table so all displays start automatically on boot:

```bash
pm2 start ~/bin/start-default.sh  --name mm-default
pm2 start ~/bin/start-hallway.sh  --name mm-hallway
pm2 start ~/bin/start-simple.sh   --name mm-simple
pm2 start ~/bin/start-lobby.sh    --name mm-lobby
pm2 start ~/bin/start-office.sh   --name mm-office

pm2 save
pm2 startup
```

### Step 4: Configure Apache2 Reverse Proxy
Enable the required Apache proxy modules:
```bash
sudo a2enmod proxy proxy_http proxy_wstunnel
```

Inside your SSL VirtualHost (`/etc/apache2/sites-available/000-default-le-ssl.conf` under `<VirtualHost *:443>`), add the routing block below. **Rule order matters:** `/socket.io/` must appear before `/` for every subpath.

```apache
#### Setup For MagicMirror ####
ProxyRequests Off
ProxyPreserveHost On

### Setup for MagicMirror (Default) ###
ProxyPass /mirror/socket.io/ ws://localhost:8080/socket.io/
ProxyPassReverse /mirror/socket.io/ ws://localhost:8080/socket.io/
ProxyPass /mirror/ http://localhost:8080/
ProxyPassReverse /mirror/ http://localhost:8080/
RedirectMatch ^/mirror$ /mirror/
### End of Default MagicMirror Setup ###

### Setup For MagicMirror (Hallway) ###
ProxyPass /hallway/socket.io/ ws://localhost:8081/socket.io/
ProxyPassReverse /hallway/socket.io/ ws://localhost:8081/socket.io/
ProxyPass /hallway/ http://localhost:8081/
ProxyPassReverse /hallway/ http://localhost:8081/
RedirectMatch ^/hallway$ /hallway/
### End of Hallway MagicMirror Setup ###

### Setup For MagicMirror (Simple) ###
ProxyPass /simple/socket.io/ ws://localhost:8082/socket.io/
ProxyPassReverse /simple/socket.io/ ws://localhost:8082/socket.io/
ProxyPass /simple/ http://localhost:8082/
ProxyPassReverse /simple/ http://localhost:8082/
RedirectMatch ^/simple$ /simple/
### End of Simple MagicMirror Setup ###

### Setup For MagicMirror (Lobby) ###
ProxyPass /lobby/socket.io/ ws://localhost:8083/socket.io/
ProxyPassReverse /lobby/socket.io/ ws://localhost:8083/socket.io/
ProxyPass /lobby/ http://localhost:8083/
ProxyPassReverse /lobby/ http://localhost:8083/
RedirectMatch ^/lobby$ /lobby/
### End of Lobby MagicMirror Setup ###

### Setup For MagicMirror (Office) ###
ProxyPass /office/socket.io/ ws://localhost:8084/socket.io/
ProxyPassReverse /office/socket.io/ ws://localhost:8084/socket.io/
ProxyPass /office/ http://localhost:8084/
ProxyPassReverse /office/ http://localhost:8084/
RedirectMatch ^/office$ /office/
### End of office MagicMirror Setup ###

#### End of MagicMirror Setup ####
```

Validate and reload Apache:
```bash
sudo apache2ctl configtest && sudo systemctl reload apache2
```

### Step 5: Point Remote Kiosk Browsers
Configure each physical display client to launch a fullscreen browser (e.g., `chromium --kiosk`) pointed at its assigned HTTPS URL:
* `https://<your-domain>/hallway/`
* `https://<your-domain>/lobby/`
* `https://<your-domain>/office/`
* `https://<your-domain>/simple/`
* `https://<your-domain>/mirror/`

---

## 4. Automated Git Update Monitoring (`~/bin/check-mm-updates`)

To monitor upstream updates across multiple MagicMirror² installations and third-party modules without manually inspecting each directory, use `~/bin/check-mm-updates` (typically scheduled via `cron`).

### How It Works
* **Core & Module Discovery:** Iterates through each configured MagicMirror directory (`INSTALLS` array) and inspects both the core MagicMirror repository and any subdirectory inside `modules/` that has its own standalone `.git` root (ignoring built-in core modules).
* **Repository Deduplication:** Resolves canonical paths via `realpath` and tracks checked repositories in an associative array (`CHECKED_REPOS`) so symlinked or shared module repositories are only fetched and reported once.
* **Non-Destructive Fetch:** Runs `git fetch --quiet --prune` and compares `HEAD` against `@{upstream}` without modifying the working tree, reporting how many commits behind each repository is.
* **Alert Delivery:** Only sends an email if upstream updates or repository errors are found, staying silent when everything is up to date. *(Requires a mail-sending helper such as `~/.config/mm-notify/gmail_send.py`, or can be adapted to pipe to `mail`/`sendmail`.)*

### Reference Script (`~/bin/check-mm-updates`)

```bash
#!/usr/bin/env bash

set -u

# Configuration
MAIL_TO="admin@example.edu"
GMAIL_SEND="$HOME/.config/mm-notify/gmail_send.py"

# Format:
#   "description|port|MagicMirror-directory"
# The script will check each unique repository only once.
INSTALLS=(
    "default|8080|$HOME/MagicMirror-default"
    "hallway|8081|$HOME/MagicMirror-hallway"
    "simple|8082|$HOME/MagicMirror-simple"
    "lobby|8083|$HOME/MagicMirror-lobby"
    "office|8084|$HOME/MagicMirror-office"
)

HOST="$(hostname -f 2>/dev/null || hostname)"

# Internal state
declare -A CHECKED_REPOS

UPDATES=""
PROBLEMS=""

# Check one Git repository
check_repo()
{
    local repo="$1"
    local description="$2"

    local real_repo
    local upstream
    local behind
    local current
    local remote

    real_repo="$(realpath "$repo" 2>/dev/null)" || {
        PROBLEMS+="Unable to resolve: $repo ($description)"$'
'
        return
    }

    # Avoid checking the same repository more than once.
    if [[ -n "${CHECKED_REPOS[$real_repo]:-}" ]]; then
        return
    fi

    CHECKED_REPOS["$real_repo"]=1

    if ! git -C "$real_repo" rev-parse --is-inside-work-tree             >/dev/null 2>&1; then
        PROBLEMS+="Not a Git repository: $description ($real_repo)"$'
'
        return
    fi

    echo "Checking: $description"

    if ! git -C "$real_repo" fetch --quiet --prune 2>/dev/null; then
        PROBLEMS+="Git fetch failed: $description ($real_repo)"$'
'
        return
    fi

    upstream="$(git -C "$real_repo" rev-parse         --abbrev-ref '@{upstream}' 2>/dev/null)" || {
        PROBLEMS+="No upstream branch: $description ($real_repo)"$'
'
        return
    }

    behind="$(git -C "$real_repo" rev-list         --count "HEAD..@{upstream}" 2>/dev/null)" || {
        PROBLEMS+="Unable to compare branches: $description ($real_repo)"$'
'
        return
    }

    if (( behind > 0 )); then
        current="$(git -C "$real_repo" rev-parse --short HEAD)"
        remote="$(git -C "$real_repo" rev-parse --short '@{upstream}')"

        UPDATES+="
$description
    Directory: $real_repo
    Branch:    $upstream
    Behind:    $behind commit(s)
    Current:   $current
    Available: $remote
"
    fi
}

# Check installations
for entry in "${INSTALLS[@]}"; do

    IFS='|' read -r description port mm_dir <<< "$entry"

    if [[ ! -d "$mm_dir" ]]; then
        PROBLEMS+="Missing MagicMirror directory: $mm_dir"$'
'
        continue
    fi

    # MagicMirror core
    check_repo "$mm_dir"         "MagicMirror core - $description (port $port)"

    # Third-party modules
    modules_dir="$mm_dir/modules"

    if [[ -d "$modules_dir" ]]; then
        for module in "$modules_dir"/*; do

            [[ -d "$module" ]] || continue

            # Only check independently cloned module repositories, not core subdirectories
            module_root="$(git -C "$module" rev-parse                 --show-toplevel 2>/dev/null)" || continue

            module_real="$(realpath "$module")"
            root_real="$(realpath "$module_root")"

            [[ "$module_real" == "$root_real" ]] || continue

            module_name="$(basename "$module")"

            check_repo "$module"                 "$module_name - $description (port $port)"
        done
    fi
done

# Build result for notification
if [[ -z "$UPDATES" && -z "$PROBLEMS" ]]; then
    echo "No updates found."
    exit 0
fi

if [[ -n "$UPDATES" && -n "$PROBLEMS" ]]; then
    SUBJECT="MagicMirror updates available with check problems on $HOST"
elif [[ -n "$UPDATES" ]]; then
    SUBJECT="MagicMirror updates available on $HOST"
else
    SUBJECT="MagicMirror update check problem on $HOST"
fi

BODY=""

if [[ -n "$UPDATES" ]]; then
    BODY+="MagicMirror updates are available:
$UPDATES
"
fi

if [[ -n "$PROBLEMS" ]]; then
    BODY+="
Problems encountered while checking:

$PROBLEMS"
fi

BODY+="
Host: $HOST
"

# Display before sending
echo
echo "------------------------------------------------------------"
echo "Subject: $SUBJECT"
echo "------------------------------------------------------------"
printf '%s
' "$BODY"

# Send notification
"$GMAIL_SEND" "$MAIL_TO" "$SUBJECT" "$BODY"
```

### Example Cron Schedule
To run the update check automatically every morning at 7:00 AM (`crontab -e`):
```cron
0 7 * * * $HOME/bin/check-mm-updates >/dev/null 2>&1
```
---
---

## License

This work is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

You are free to:
* **Share** — copy and redistribute the material in any medium or format for any purpose, even commercially.
* **Adapt** — remix, transform, and build upon the material for any purpose, even commercially.

Under the following terms:
* **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made.
* **ShareAlike** — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.
