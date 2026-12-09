# Implementation Plan: Self-Hosted VDO.Ninja + MediaMTX Game Streaming Stack

## 1. Objective

Deploy a 100% browser-based, low-latency, high-bitrate screen/game sharing stack on this VM with Broadcast Box–style UX (open page → enter room/stream name → click Stream or Watch).

### Architecture

- **MediaMTX (**`bluenviron/mediamtx`**)**: Acts as the self-hosted WHIP/WHEP media server. Streamers upload once to the VM; viewers pull from the VM (eliminates P2P upload multiplication and removes the need for `coturn`).
- **VDO.Ninja Static Frontend (**`steveseguin/vdo.ninja`**)**: Provides browser WebRTC publishing/viewing with full bitrate, 60fps, motion-hint, and stereo audio overrides via URL parameters.
- **Custom Launcher (**`index.html`**)**: A minimal Broadcast Box–style landing page served at `/` that wraps VDO.Ninja's URL parameters behind simple **Stream** and **Watch** buttons.
- **No authentication** is required for this deployment.
- **Existing Reverse Proxy & HTTPS**: Reuse the host's existing reverse proxy and TLS termination.

---

## 2. Environment Variables (Inspect or Confirm Before Deploying)

Before creating files, determine the following values from the host or ask the user:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `BASE_DIR` | Deployment directory | `/opt/stream-stack` |
| `STREAM_DOMAIN` | Domain for launcher + VDO.Ninja UI | `stream.example.com` |
| `MEDIA_DOMAIN` | Domain for MediaMTX WHIP/WHEP endpoint | `media.example.com` |
| `PUBLIC_IP` | VM's public IPv4 address (for WebRTC ICE candidates) | `203.0.113.10` |
| `WEB_PORT` | Local port for static frontend container | `8088` |
| `MEDIA_HTTP_PORT` | Local port for MediaMTX WebRTC HTTP signaling | `8889` |

---

## 3. Target Directory Layout

```text
/opt/stream-stack/
├── docker-compose.yml
├── mediamtx.yml
├── nginx.conf
├── launcher/
│   └── index.html
└── vdo.ninja/          # git clone of [https://github.com/steveseguin/vdo.ninja](https://github.com/steveseguin/vdo.ninja)
```

---

## 4. Implementation Steps

### Step 1: Prepare Directories & Fetch VDO.Ninja

1. Create `${BASE_DIR}` and `${BASE_DIR}/launcher`.
2. Clone the VDO.Ninja static web client (shallow clone is sufficient):
   ```bash
    git clone --depth 1 [https://github.com/steveseguin/vdo.ninja.git](https://github.com/steveseguin/vdo.ninja.git) ${BASE_DIR}/vdo.ninja
   ```

### Step 2: Create `mediamtx.yml`

Create `${BASE_DIR}/mediamtx.yml`. Disable unused protocols (RTSP, RTMP, HLS, SRT) so only WebRTC (WHIP/WHEP) is active, and leave auth open as requested.

```yaml
logLevel: info
logDestinations: [stdout]

# Disable unused protocols
rtsp: no
rtmp: no
hls: no
srt: no

# Enable WebRTC (WHIP / WHEP)
webrtc: yes
webrtcAddress: :8889
webrtcEncryption: no
webrtcAllowOrigins: ['*']
webrtcTrustedProxies: ['127.0.0.1', '::1', '172.16.0.0/12']
webrtcLocalUDPAddress: :8189
webrtcLocalTCPAddress: :8189
webrtcAdditionalHosts: ['${PUBLIC_IP}', '${MEDIA_DOMAIN}']

# Allow any stream path without auth
paths:
  all_others:
```

> **Note:** Replace `${PUBLIC_IP}` and `${MEDIA_DOMAIN}` with actual values (MediaMTX does not interpolate `${...}` inside YAML).

### Step 3: Create `nginx.conf`

Create `${BASE_DIR}/nginx.conf` to serve the custom launcher at `/` and VDO.Ninja at `/vdo/`:

```nginx
server {
    listen 80;
    server_name _;

    # Custom Broadcast Box-style launcher
    location = / {
        root /usr/share/nginx/launcher;
        try_files /index.html =404;
    }

    location /launcher/ {
        alias /usr/share/nginx/launcher/;
    }

    # Self-hosted VDO.Ninja static files
    location /vdo/ {
        alias /usr/share/nginx/vdo/;
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

### Step 4: Create the Custom Launcher (`launcher/index.html`)

Build a clean, dark-themed single-file `index.html` at `${BASE_DIR}/launcher/index.html` with the following functionality:

- **Inputs**:
  - **Stream Name** text input (sanitized to alphanumeric/hyphens, saved in `localStorage` for convenience).
  - **Quality Preset** dropdown:
    - `1080p 60fps — 8 Mbps (Default)` → `screensharequality=0&screensharefps=60&screensharebitrate=8000`
    - `1440p/Source 60fps — 12 Mbps (High)` → `screensharequality=-1&screensharefps=60&screensharebitrate=12000`
    - `720p 60fps — 4 Mbps (Low Bandwidth)` → `screensharequality=1&screensharefps=60&screensharebitrate=4000`
- **Buttons**:
  1. **Start Streaming**: Opens/redirects to:
     ```text
      /vdo/?push=${STREAM_NAME}&mediamtx=${MEDIA_DOMAIN}:443&screenshare&${PRESET_PARAMS}&screensharecontenthint=motion&screensharestereo&autostart
     ```
  2. **Watch Stream**: Opens/redirects to:
     ```text
      /vdo/?view=${STREAM_NAME}&mediamtx=${MEDIA_DOMAIN}:443&bitrate=12000&stereo&cleanoutput
     ```
  3. **Copy Watch Link**: Copies the full `https://${STREAM_DOMAIN}/vdo/?view=...` URL to clipboard so the streamer can paste it directly into chat.
- Hardcode `MEDIA_DOMAIN` in a top-level `<script>` constant so it is easy to update. Always include `:443` on `&mediamtx=` because VDO.Ninja defaults to port `8889` if omitted.

### Step 5: Create `docker-compose.yml`

Create `${BASE_DIR}/docker-compose.yml`:

```yaml
services:
  mediamtx:
    image: bluenviron/mediamtx:latest
    container_name: mediamtx
    restart: unless-stopped
    ports:
      - "0.0.0.0:8889:8889/tcp"   # Proxied via existing HTTPS reverse proxy
      - "8189:8189/udp"             # Direct WebRTC media (primary)
      - "8189:8189/tcp"             # Direct WebRTC media (TCP fallback)
    volumes:
      - ./mediamtx.yml:/mediamtx.yml:ro

  vdo-web:
    image: nginx:alpine
    container_name: vdo-web
    restart: unless-stopped
    ports:
      - "0.0.0.0:8088:80/tcp"     # Proxied via existing HTTPS reverse proxy
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./launcher:/usr/share/nginx/launcher:ro
      - ./vdo.ninja:/usr/share/nginx/vdo:ro
```

Start the stack:

```bash
cd ${BASE_DIR} && docker compose up -d
```

### Step 6: Configure Host Firewall

Open WebRTC media ports directly on the VM firewall (e.g., `ufw`, `firewalld`, or `iptables`—detect which is active on the host):

- Allow `8189/udp` (required for low-latency WebRTC media)
- Allow `8189/tcp` (fallback for restrictive networks)

### Step 7: Configure Existing Reverse Proxy

we are using arvanclouds CDN as our reverse proxy 

---

## 5. Verification Checklist

Run and report the result of each check before marking the task complete:

- [ ] **Containers healthy**: `docker compose ps` shows both `mediamtx` and `vdo-web` as `Up`.
- [ ] **MediaMTX logs clean**: `docker logs mediamtx` shows WebRTC listener started on `:8889`, UDP `:8189`, TCP `:8189` with no YAML parse errors.
- [ ] **Frontend reachable**: `curl -sI https://${STREAM_DOMAIN}/` and `curl -sI https://${STREAM_DOMAIN}/vdo/` both return `200 OK`.
- [ ] **MediaMTX endpoint reachable**: `curl -sI https://${MEDIA_DOMAIN}/` returns a valid HTTP response from MediaMTX (no 502/504 or TLS errors). - [ ] **Firewall check**: Confirm `8189/udp` and `8189/tcp` are allowed in the host firewall and listening on `0.0.0.0:8189` (`ss -tulnp \vert{} grep 8189`). - [ ] **Output final summary**: Provide the user with: - Launcher URL (`https://${STREAM_DOMAIN}/`)
  - Fallback direct MediaMTX player URL format (`https://${MEDIA_DOMAIN}/<stream_name>`) for quick debugging - Note for manual browser test: publish from one tab, watch from another, and verify in `chrome://webrtc-internals` that `remote-candidate` resolves to `${PUBLIC_IP}` and `bytesSent` scales past 5+ Mbps on motion.