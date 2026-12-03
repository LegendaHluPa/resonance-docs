# Serving the editor and the resource pack over HTTPS

`/sounds editor` gives you a link with a secret token. Over plain `http://` that token travels unencrypted,
so anyone on the same network (public Wi-Fi, a shared office) could read it and open your editor.
On a public server, put HTTPS in front of Resonance. You need a domain name; both options below are free.

Resonance itself only speaks plain HTTP on `127.0.0.1`/its port — HTTPS is terminated by Cloudflare or nginx,
which then forward requests to Resonance.

After either setup:

```yaml
web:
  public-url: "https://sounds.example.com"   # every editor and pack link now uses this address
  trusted-proxies: [ ... ]                     # see below — so Resonance sees visitors' real IPs
```

Run `/sounds reload` (or restart), then `/sounds editor` — the link should start with `https://`.

---

## Option A — Cloudflare (no software to install)

1. Add your domain to Cloudflare (free plan is enough).
2. Create a DNS record `sounds.example.com` → your server's IP, **Proxy status: Proxied** (orange cloud).
   Keep the record players use to join the game (`play.example.com`) as **DNS only** (grey cloud) —
   Cloudflare does not proxy Minecraft traffic.
3. Cloudflare only forwards web traffic to standard ports, so tell it which port Resonance listens on:
   **Rules → Origin Rules → Create rule**, "Hostname equals `sounds.example.com`",
   **Destination Port → Rewrite to** your game port (e.g. `25565`, works with `web.share-game-port: true`)
   or to `web.port` (`8765`).
4. **SSL/TLS → Overview**: set the mode to **Flexible** (Resonance serves plain HTTP behind Cloudflare).
5. In `config.yml`:
   ```yaml
   web:
     public-url: "https://sounds.example.com"
     trusted-proxies:   # Cloudflare ranges from https://www.cloudflare.com/ips/
       - "173.245.48.0/20"
       - "103.21.244.0/22"
       - "103.22.200.0/22"
       - "103.31.4.0/22"
       - "141.101.64.0/18"
       - "108.162.192.0/18"
       - "190.93.240.0/20"
       - "188.114.96.0/20"
       - "197.234.240.0/22"
       - "198.41.128.0/17"
       - "162.158.0.0/15"
       - "104.16.0.0/13"
       - "104.24.0.0/14"
       - "172.64.0.0/13"
       - "131.0.72.0/22"
       - "2400:cb00::/32"
       - "2606:4700::/32"
       - "2803:f800::/32"
       - "2405:b500::/32"
       - "2405:8100::/32"
       - "2a06:98c0::/29"
       - "2c0f:f248::/32"
   ```
   Check the list at https://www.cloudflare.com/ips/ — Cloudflare changes it rarely, but it does.

---

## Option B — nginx + Let's Encrypt (VPS / dedicated server)

1. Point `sounds.example.com` at your server and install nginx and certbot.
2. `/etc/nginx/sites-available/resonance`:
   ```nginx
   server {
       server_name sounds.example.com;

       # Sounds are uploaded through the editor — allow web.max-upload-mb plus a little
       client_max_body_size 20m;

       location /resonance/ {
           proxy_pass http://127.0.0.1:8765;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto https;
       }
   }
   ```
3. Enable the site and get a certificate: `sudo certbot --nginx -d sounds.example.com`.
4. In `config.yml`:
   ```yaml
   web:
     bind-address: 127.0.0.1           # Resonance's own port is now reachable only through nginx
     public-url: "https://sounds.example.com"
     trusted-proxies: ["127.0.0.1"]
   ```

---

## Behind Velocity / BungeeCord

Players join through the proxy, so this server's game port is usually not reachable from the internet and
`web.share-game-port` cannot help. Use one of the options above, or open `web.port` on this server and set
`public-url` to it.

## What Resonance does on its own

- The editor token lives in the part of the link after `#`, which browsers never send to servers or proxies.
- One link per admin: `/sounds editor` revokes the previous link. Links expire after
  `web.editor-session-minutes` (30 by default).
- The console logs the address the editor was opened from and warns when the same link is used from another
  address.
- An address sending many invalid links is blocked for 15 minutes; every address is limited to a reasonable
  number of requests per second.
- The editor pages forbid being embedded into other sites and run only Resonance's own scripts
  (Content-Security-Policy).
