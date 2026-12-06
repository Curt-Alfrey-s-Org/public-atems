# ATEMS — Run Fully on Server (192.0.2.22)

Everything runs on the server. Repo lives there; build and run there.

## One-time setup on the server

1. **SSH in:**
   ```bash
   ssh operator@192.0.2.22
   ```

2. **Clone ATEMS** (if not already):
   ```bash
   cd ~
   git clone https://github.com/example/atems.git atems
   cd atems
   ```

3. **Python venv and deps:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

4. **Configure .env:**
   ```bash
   cp .env.example .env
   # Edit: SECRET_KEY, SQLALCHEMY_DATABASE_URI (e.g. sqlite:////home/operator/atems/atems.db), DEBUG=False,
   #       ADMIN_PASSWORD (required on first boot; no default admin password exists)
   ```

5. **Database:**
   ```bash
   export FLASK_APP=atems:create_app
   flask db upgrade
   ```

6. **Frontend** (needs Node.js: `sudo apt install nodejs npm`):
   ```bash
   chmod +x scripts/build_on_server.sh
   ./scripts/build_on_server.sh
   ```

7. **systemd:**
   ```bash
   sudo cp web-sites-server/atems.service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now atems
   ```

8. **Nginx HTTP bootstrap.** This file serves only `/.well-known/acme-challenge/` and does not proxy the app. It is not the finished site.
   ```bash
   sudo cp web-sites-server/nginx-atems.conf /etc/nginx/sites-available/atems
   sudo ln -sfn /etc/nginx/sites-available/atems /etc/nginx/sites-enabled/atems
   sudo nginx -t && sudo systemctl reload nginx
   ```

9. **HTTPS.** Obtain the certificate before enabling the port 443 server. `certbot certonly` does not edit nginx. Then run the **Enable HTTPS** installer in `NGINX_DEPLOYMENT.md` (the bash block under that heading). That installer proxies to `127.0.0.1:5000`. On a host install, `atems.service` passes `--bind 127.0.0.1:5000`, which overrides `gunicorn.conf.py`. That config file binds `0.0.0.0:5000` for Docker only. Compose publishes `127.0.0.1:5000:5000` and does not publish `0.0.0.0` on the host. It does not use `atems.sock`. Do not use `certbot --nginx`. Do not stop after the port 80 file.
   ```bash
   sudo mkdir -p /var/www/certbot
   sudo certbot certonly --webroot -w /var/www/certbot -d atems.example.com
   # After fullchain.pem exists, run the Enable HTTPS installer in NGINX_DEPLOYMENT.md.
   ```

10. **DNS:** Cloudflare A record `atems.example.com` → 192.0.2.22

---

## Updating (run on the server)

```bash
cd ~/atems
git pull
source .venv/bin/activate
pip install -r requirements.txt   # if deps changed
export FLASK_APP=atems:create_app
flask db upgrade                  # if migrations added
./scripts/build_on_server.sh --restart
```

---

## Quick reference

| Item     | Value                                |
|----------|--------------------------------------|
| Path     | ~/atems                              |
| Port     | 5000                                 |
| Build    | `./scripts/build_on_server.sh --restart` |
| Restart  | `sudo systemctl restart atems`       |
