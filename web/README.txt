OpenUU Web Client (Static Bundle — v0.9.1)
=============================================

Quick local preview (no npm/build tools required):
  python3 -m http.server 8080 --bind 127.0.0.1
Then open:
  http://127.0.0.1:8080/web/

Deploy on any static host (Cloudflare Workers/Pages, GitHub Pages, Nginx, Caddy):
  Serve this folder as the web root and visit /web/ over HTTPS.
  In Chrome / Edge, click "Install Desktop App" in the top bar for clean
  address-bar-free pop-out independent windows (PWA standalone mode).

Note:
  For zero-relay WebRTC P2P direct upgrade, upgrade the remote OpenUU Host to
  v0.9.1 or newer. Older Hosts still work over iroh-relay.
