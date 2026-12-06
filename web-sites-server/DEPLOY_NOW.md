# Deploy ATEMS — Step-by-step

Use this to deploy to the Ubuntu server (e.g. 192.0.2.22) so the app is live at **https://atems.example.com**.

**Use Nginx (legacy proxy removed).** See **NGINX_DEPLOYMENT.md** for the current flow.

---

## Prerequisites

- DNS: **atems.example.com** points to the server IP (or use IP for testing).
- SSH access to the server as **ansible** (or adjust paths in Nginx + systemd).

---

## Option A: Deploy from your Mint machine (build + sync)

1. **Build and sync** (from ATEMS repo root):
   ```bash
   cd /home/operator/ATEMS
   chmod +x scripts/deploy-to-server.sh
   ./scripts/deploy-to-server.sh operator@192.0.2.22
   ```
   This builds the frontend (if present), rsyncs to `~/atems/` on the server, and prints the next steps.
   It stops with a non-zero exit code if `npm` is missing, the frontend build fails, or `rsync` fails. Set `SKIP_FRONTEND_BUILD=1` to deploy without building the frontend.

2. **On the server** — SSH in and follow the one-time steps in Option B from step 3 onward.

---

## Option B: Deploy entirely on the server (clone + setup there)

1. **SSH to the server:**
   ```bash
   ssh operator@192.0.2.22
   ```

2. **Clone and setup** (one-time):
   ```bash
   cd ~
   git clone https://github.com/example/atems.git atems
   cd atems
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Configure .env** (one-time):
   ```bash
   cd ~/atems
   cp .env.example .env
   # Edit .env: set SECRET_KEY, SQLALCHEMY_DATABASE_URI (e.g. sqlite:////home/operator/atems/atems.db), DEBUG=False
   ```

4. **Initialize database** (one-time):
   ```bash
   cd ~/atems
   source .venv/bin/activate
   flask db upgrade
   # Optional: python scripts/seed_demo_users.py && python scripts/seed_tools.py
   ```

5. **Build frontend** (one-time, optional):
   ```bash
   cd ~/atems/frontend
   npm install && npm run build
   cd ..
   ```

6. **Nginx bootstrap** (one-time): Copy `nginx-atems.conf` to `/etc/nginx/sites-available/atems`, enable, `nginx -t`, and reload. It serves only `/.well-known/acme-challenge/` and does not proxy the app. Then `sudo certbot certonly --webroot -w /var/www/certbot -d atems.example.com` and run the Enable HTTPS installer in `NGINX_DEPLOYMENT.md`. That installer proxies to `127.0.0.1:5000`. On a host install, `atems.service` passes `--bind 127.0.0.1:5000`, which overrides `gunicorn.conf.py`. That config file binds `0.0.0.0:5000` for Docker only. Compose publishes `127.0.0.1:5000:5000` and does not publish `0.0.0.0` on the host. Do not use `certbot --nginx`. Copying the port 80 file is not the finished site.

7. **Start ATEMS** (one-time, then systemd keeps it running):
   - From Mint: `scp web-sites-server/atems.service operator@192.0.2.22:~/`
   - On server:
     ```bash
     sudo mv ~/atems.service /etc/systemd/system/
     sudo systemctl daemon-reload
     sudo systemctl enable --now atems
     sudo systemctl status atems
     ```

8. **Open in browser:** https://atems.example.com after the Enable HTTPS installer has reloaded nginx.

---

## After first deploy — Updating

**If you use Option A (sync from Mint):**
- Run again: `./scripts/deploy-to-server.sh operator@192.0.2.22`
- On server: `sudo systemctl restart atems`

**If you use Option B (git on server):**
```bash
ssh operator@192.0.2.22
cd ~/atems
git pull
source .venv/bin/activate
pip install -r requirements.txt
./scripts/deploy.sh
sudo systemctl restart atems
```

---

## Quick checklist (Nginx path)

| Step               | Command / action |
|--------------------|------------------|
| Sync to server     | `./scripts/deploy-to-server.sh operator@192.0.2.22` (from ATEMS root) |
| One-time: .env     | Copy .env.example to .env, set SECRET_KEY, DB URI, DEBUG=False |
| One-time: DB       | On server: `flask db upgrade` |
| One-time: systemd  | Copy `atems.service` → /etc/systemd/system/, daemon-reload, enable, start |
| One-time: Nginx    | Copy `nginx-atems.conf` (ACME challenge only, no app proxy), enable, `nginx -t`, reload |
| One-time: HTTPS    | `sudo certbot certonly --webroot -w /var/www/certbot -d atems.example.com`, then run the Enable HTTPS installer in `NGINX_DEPLOYMENT.md`. Do not use `certbot --nginx`. |
| One-time: DNS      | Cloudflare A record atems.example.com → 192.0.2.22 |
| Update             | `sudo systemctl restart atems` |
