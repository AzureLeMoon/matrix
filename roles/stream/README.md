# Browser streaming with VDO.Ninja and MediaMTX

The `stream` role deploys a browser launcher and VDO.Ninja at `/vdo/` with nginx for WHIP publishing, and runs MediaMTX for distribution and WHEP playback in its built-in player. It intentionally allows anonymous publishing and viewing. A stream name is not a password; anyone who reaches MediaMTX can publish or watch.

## Deploy

1. Add the target inventory host under `[stream_servers]` in `inventory/hosts`. Use one host per pair of public names. The target needs Docker Engine and the Compose v2 plugin (already installed by this repository's `docker` role). The controller needs the `community.docker`, `community.general`, and `ansible.posix` collections.
2. Set these variables in the target's inventory variables (replace the examples):

   ```yaml
   stream_domain: stream.example.com
   stream_media_domain: media.example.com
   stream_public_ip: "203.0.113.10"  # Optional if the inventory SSH address is the public IPv4
   stream_manage_arvan_dns: true    # Optional; defaults to false
   stream_arvan_zone: example.com   # Defaults to domain.base from this repository
   ```

3. Configure ArvanCloud as below, then run `ansible-playbook -i inventory/hosts deploy-stream.yaml` with the usual inventory vault options.

## ArvanCloud and direct media

- For the launcher and media names, use proxied A records pointing to the VM's public IPv4. Set the origin protocol to HTTP and the origin ports to `stream_web_port` (8088) and `stream_media_http_port` (8889), respectively. With `stream_manage_arvan_dns: true`, the role manages these two records using `vault_infra.arvancloud_api_key` (override via `stream_arvan_api_key` if needed). The role does not change edge TLS, caching, or security rules.
- Enable public HTTPS on port 443 for both names. Bypass caching and browser challenges for the media hostname. ArvanCloud must forward `OPTIONS`, `POST`, `PATCH`, and `DELETE`, SDP bodies, and headers such as `Location`, `ETag`, `If-Match`, and CORS headers. If TLS or edge rules are still being set up, run once with `-e stream_verify_public=false`, then rerun with the default checks enabled.
- Allow the CDN to reach the two HTTP origin ports. Allow browsers to reach the VM directly on `stream_media_ice_port` (8189) over both UDP and TCP in your provider firewall/NAT. The role adds rules for active UFW or firewalld; set `stream_firewalld_zone` if the external interface uses a non-default zone, or `stream_manage_firewall: false` to manage rules separately. Docker-published ports can bypass ordinary UFW input filtering; use provider or Docker-aware firewall rules if you want to restrict access to the origin HTTP ports.
- The CDN media hostname is for HTTPS signaling only. MediaMTX advertises the VM's public IPv4 for ICE, so browsers do not attempt to send WebRTC traffic through the CDN.

## Verify

The play waits for both services, checks the origin pages and WHIP/WHEP signaling, checks Docker's UDP/TCP port mappings, and by default probes the public HTTPS endpoints from the controller. To check the listener startup log, run `docker compose --project-directory /opt/stream-stack logs mediamtx` on the VM and look for the HTTP, UDP ICE, and TCP ICE listeners.

Open `https://<stream_domain>/`, enter a name, and click **Start Streaming**. On the VDO.Ninja page, click **Select Screen to Share** to open the browser picker; the browser requires a click on that page before it can capture your screen. Choose a screen or tab and enable its audio in the picker if available. Use **Watch Stream** or the copied link to open `https://<stream_media_domain>/<stream-name>/` on another device. The player starts muted, and shows a retry message if nothing is publishing under that name. In Chromium's `chrome://webrtc-internals`, check for the origin IP in the selected remote ICE candidate and confirm the outbound bitrate under motion. Capture size, frame rate, bitrate, and audio availability depend on the browser, source, and network.
