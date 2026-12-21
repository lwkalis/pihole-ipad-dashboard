# Pi-hole iPad Dashboard

A lightweight, read-only dashboard for older iPad browsers. It shows local weather (current conditions, the next hours and a six-day forecast) and a compact view of two Pi-hole v6 servers: query and blocking counts, client counts, blocking status, and activity graphs. Pi-hole stats refresh every second; graphs and weather every ten minutes.

## Setup on Unraid

1. Copy `index.html` and `dashboard.conf.example` to a dashboard appdata folder. Rename the configuration file to `dashboard.conf`.
2. In `dashboard.conf`, replace `PRIMARY_PIHOLE_IP` and `BACKUP_PIHOLE_IP` with your own Pi-hole addresses. In `index.html`, replace the example addresses and server labels with yours.
3. For weather, replace `WEATHER_LAT` and `WEATHER_LON` in `dashboard.conf` with your decimal coordinates (for example `40.71` and `-74.01`), and set `WEATHER_PLACE` near the top of the script in `index.html` to the name you want shown. Units are Fahrenheit and mph; the comment in `dashboard.conf` says how to switch to metric.
4. Create an `nginx:alpine` container with a host port mapped to container port 80. Mount the dashboard folder read-only at `/usr/share/nginx/html` and mount `dashboard.conf` read-only at `/etc/nginx/conf.d/default.conf`.
5. Open the host address and chosen port on your iPad. The page and the proxy must be served from the same origin.

If you are updating an existing install, copy the new `proxy_cache_path` line and `/api/weather` block into your `dashboard.conf`, then restart the container.

Weather comes from [Open-Meteo](https://open-meteo.com/), which needs no account or key. nginx fetches it, so your coordinates are sent to Open-Meteo from your server, and looks up the address through your Pi-holes. The container needs outbound internet access.

The example proxy allows only GET requests to the Pi-hole summary, blocking-status, and history endpoints, plus the weather forecast. The Pi-hole part of this version expects those endpoints to be accessible without a Pi-hole API session. It does not support password-protected API endpoints. If either Pi-hole requires authentication, the dashboard will show it as unavailable until a suitable authenticated backend is added.

The dashboard has no login and exposes aggregate DNS statistics to clients that can reach it. Keep it on a trusted network and do not expose it to the public internet.

## Full screen

Tap **Full screen** at the top of the page (iPadOS 12 or later). To have it open without the Safari bars every time, use Safari's Share button, then **Add to Home Screen**, and open it from that icon.
