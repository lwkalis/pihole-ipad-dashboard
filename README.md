# Pi-hole iPad Dashboard

A lightweight, read-only dashboard for two Pi-hole v6 servers, designed for older iPad browsers. It shows query and blocking counts, client counts, blocking status, and activity graphs. Stats refresh every second and graphs every ten minutes.

## Setup on Unraid

1. Copy `index.html` and `dashboard.conf.example` to a dashboard appdata folder. Rename the configuration file to `dashboard.conf`.
2. In `dashboard.conf`, replace `PRIMARY_PIHOLE_IP` and `BACKUP_PIHOLE_IP` with your own Pi-hole addresses. In `index.html`, replace `PRIMARY_PIHOLE_IP` and `BACKUP_PIHOLE_IP` with the same addresses (they appear in the address text and the "Open Pi-hole" links). You can also rename the `Primary` and `Backup` headings.
3. Create an `nginx:alpine` container with a host port mapped to container port 80. Mount the dashboard folder read-only at `/usr/share/nginx/html` and mount `dashboard.conf` read-only at `/etc/nginx/conf.d/default.conf`.
4. Open the host address and chosen port on your iPad. The page and the proxy must be served from the same origin.

The example proxy allows only GET requests to the summary, blocking-status, and history endpoints. This version expects those endpoints to be accessible without a Pi-hole API session. It does not support password-protected API endpoints. If either Pi-hole requires authentication, the dashboard will show it as unavailable until a suitable authenticated backend is added.

The dashboard has no login and exposes aggregate DNS statistics to clients that can reach it. Keep it on a trusted network and do not expose it to the public internet.

