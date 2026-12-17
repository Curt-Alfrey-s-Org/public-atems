# ATEMS Nginx Deployment Guide
## Ubuntu Pro Server Configuration for https://atems.example.com

This guide covers deploying ATEMS on Ubuntu Pro with Nginx as a reverse proxy.

---

## Prerequisites

- Ubuntu Pro server (20.04 LTS or newer)
- Domain: `atems.example.com` pointing to your server IP
- Root or sudo access
- Python 3.8+ installed

---

## 1. Install System Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-pip python3-venv nginx certbot git
```

---

## 2. Set Up ATEMS Application

### Clone and Configure

```bash
# Create application directory
sudo mkdir -p /var/www/atems
sudo chown $USER:$USER /var/www/atems
cd /var/www/atems

# Clone or copy ATEMS files
# (Assuming files are already on server or use git clone)

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

### Configure Environment

```bash
# Create production .env file
cat > .env << 'EOF'
SECRET_KEY=$(python3 -c 'import secrets; print(secrets.token_hex(32))')
SQLALCHEMY_DATABASE_URI=sqlite:////var/www/atems/atems_production.db
FLASK_ENV=production
DEBUG=False
EOF

# Initialize database
flask db upgrade
python scripts/seed_demo_users.py
python scripts/seed_50k_tools.py
python scripts/seed_fake_users_and_history.py
```

---

## 3. Create Systemd Service

Create `/etc/systemd/system/atems.service`:

```ini
[Unit]
Description=ATEMS - Advanced Tool & Equipment Management System
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/atems
Environment="PATH=/var/www/atems/.venv/bin"
ExecStart=/var/www/atems/.venv/bin/gunicorn \
    --workers 4 \
    --bind 127.0.0.1:5000 \
    --timeout 120 \
    --access-logfile /var/log/atems/access.log \
    --error-logfile /var/log/atems/error.log \
    "atems:create_app()"

Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Install Gunicorn and Set Permissions

```bash
# Install gunicorn
source /var/www/atems/.venv/bin/activate
pip install gunicorn

# Create log directory
sudo mkdir -p /var/log/atems
sudo chown www-data:www-data /var/log/atems

# Set permissions
sudo chown -R www-data:www-data /var/www/atems
sudo chmod -R 755 /var/www/atems

# Enable and start service
sudo systemctl daemon-reload
sudo systemctl enable atems
sudo systemctl start atems
sudo systemctl status atems
```

---

## 4. Configure Nginx

Write the HTTP site first. Do not add the port 443 server until certbot has
written `fullchain.pem` and `privkey.pem`. `nginx -t` fails when those files
are missing, so nginx never starts and cannot serve
`/.well-known/acme-challenge/` from `/var/www/certbot`.

`ssl_conf_command` exists only on nginx 1.19.4 or newer. Ubuntu 24.04's nginx
1.24 package has it. Do not copy this TLS server onto nginx 1.18.

Create `/etc/nginx/sites-available/atems` with only this HTTP server, or copy `web-sites-server/nginx-atems.conf`. It serves `/.well-known/acme-challenge/` and does not proxy the app. It does not redirect to HTTPS. That redirect is added by the Enable HTTPS installer after the certificate exists and `nginx -t` passes. Copying this file is not the finished site.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name atems.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 404;
    }
}
```

### Enable HTTP and obtain the certificate

```bash
sudo ln -sfn /etc/nginx/sites-available/atems /etc/nginx/sites-enabled/atems
sudo rm -f /etc/nginx/sites-enabled/default
sudo mkdir -p /var/www/certbot

# The file has no ssl_certificate lines, so this passes before the cert exists.
sudo nginx -t
sudo systemctl reload nginx

# Webroot issuance does not edit nginx. Do not use `certbot --nginx`:
# that installer inserts options-ssl-nginx.conf (a second ssl_ciphers) and ssl_dhparam.
sudo certbot certonly --webroot -w /var/www/certbot -d atems.example.com --non-interactive --agree-tos -m operator@example.com
```

### HTTPS server (after the certificate files exist)

Once `fullchain.pem` and `privkey.pem` exist, install HTTPS. Do not leave the app on cleartext HTTP.

Copying the sample below without the installer leaves Groups unset. Do not pin `secp384r1`. OpenSSL 3.0 rejects `?` and the name `X25519MLKEM768`, so `nginx -t` of this sample still passes.

The installer probes `openssl list -tls1_3 -tls-groups` and `sudo nginx -v`, the same binary as `sudo nginx -t`. When `X25519MLKEM768` is present and nginx is 1.19.4 or newer, it installs TLS 1.3 only and sets Groups to that name with `ssl_conf_command`. If the version cannot be read, it stops and does not install the legacy profile. When the group is absent, it still installs HTTPS. That profile is not post-quantum: TLS 1.2 limited to ECDHE and AES-256-GCM, TLS 1.3, and Groups left unset. `ssl_conf_command` is written only when nginx is 1.19.4 or newer. On nginx 1.18 the same profile omits that directive. Do not pin `secp384r1`.

nginx keeps every `ssl_protocols` value it sees in one server, so each file has one `ssl_protocols` line.

```nginx
# Rate limiting
limit_req_zone $binary_remote_addr zone=atems_limit:10m rate=10r/s;

# Host nginx uses 127.0.0.1:5000. atems.service passes --bind 127.0.0.1:5000.
# gunicorn.conf.py binds 0.0.0.0:5000 for Docker only.
# It does not create atems.sock. Reach that process on loopback.
upstream atems_app {
    server 127.0.0.1:5000 fail_timeout=0;
}

# After port 443 is up, serve the ACME path and redirect every other request.
# A server-level redirect would block renewal.
server {
    listen 80;
    listen [::]:80;
    server_name atems.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name atems.example.com;

    # Certificates only. Do not include options-ssl-nginx.conf or ssl_dhparam.
    # certbot --nginx inserts that include when it is absent, which sets
    # ssl_ciphers again (nginx -t then fails) and puts ssl_dhparam back.
    ssl_certificate /etc/letsencrypt/live/atems.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/atems.example.com/privkey.pem;
    # NSA CSA PP-26-4956 when the installer finds X25519MLKEM768:
    # TLS 1.3 only and Groups X25519MLKEM768. Copying this sample without
    # the installer leaves Groups unset. Do not pin secp384r1. OpenSSL 3.0
    # rejects "?" and the name X25519MLKEM768, so nginx -t of this sample
    # still passes. ssl_conf_command needs nginx 1.19.4+. RSA is not
    # post-quantum.
    ssl_protocols TLSv1.3;
    ssl_session_tickets off;
    ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384;
    # TLS_GROUPS_LINE

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Logging
    access_log /var/log/nginx/atems_access.log;
    error_log /var/log/nginx/atems_error.log;

    # Max upload size
    client_max_body_size 10M;

    # Static files
    location /static {
        alias /var/www/atems/static;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Application
    location / {
        limit_req zone=atems_limit burst=20 nodelay;
        
        proxy_pass http://atems_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        
        # Timeouts
        proxy_connect_timeout 120s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }
}
```

### Enable HTTPS

The certificate files from the previous step are already on disk. This reload is the first time nginx loads the port 443 server. When the hybrid group is present and `sudo nginx -v` is 1.19.4 or newer, the commands write TLS 1.3 only and then set Groups to `X25519MLKEM768`. If that version cannot be read, they stop and do not install the legacy profile. When the group is absent, they still write HTTPS, labeled not post-quantum, and leave Groups unset. `ssl_conf_command` is included only on nginx 1.19.4 or newer. On nginx 1.18 that profile keeps TLS 1.2 limited to ECDHE and AES-256-GCM, plus TLS 1.3, and omits the directive. If `nginx -t` fails, the previous site is put back. Port 80 redirects with `$server_name` only in these HTTPS files, and still serves the ACME path.

```bash
if [[ ! -f /etc/letsencrypt/live/atems.example.com/fullchain.pem || ! -f /etc/letsencrypt/live/atems.example.com/privkey.pem ]]; then
  echo "Certificate files are not on disk. The port 443 server was not installed."
  exit 1
fi

# Keep the site that is already installed. A failed nginx -t restores this file.
sudo cp /etc/nginx/sites-available/atems /etc/nginx/sites-available/atems.http-only

# ssl_conf_command arrived in nginx 1.19.4. nginx 1.18 rejects the directive.
# Use the same binary as sudo nginx -t. An unreadable version must not select the legacy profile.
nginx_ver=$(sudo nginx -v 2>&1 | sed -n 's|.*nginx/\([0-9][0-9.]*\).*|\1|p')
if [[ -z "$nginx_ver" ]]; then
  echo "The nginx version could not be read. The port 443 server was not installed."
  exit 1
fi
nginx_ssl_conf=0
if printf '%s\n%s\n' '1.19.4' "$nginx_ver" | sort -C -V; then
  nginx_ssl_conf=1
fi

if [[ "$nginx_ssl_conf" -eq 1 ]] && openssl list -tls1_3 -tls-groups 2>/dev/null | grep -q X25519MLKEM768; then
  echo "X25519MLKEM768 is present. Installing TLS 1.3 only with Groups X25519MLKEM768."
  sudo tee /etc/nginx/sites-available/atems >/dev/null <<'EOF'
# Rate limiting
limit_req_zone $binary_remote_addr zone=atems_limit:10m rate=10r/s;

# Host nginx uses 127.0.0.1:5000. atems.service passes --bind 127.0.0.1:5000.
# gunicorn.conf.py binds 0.0.0.0:5000 for Docker only.
# It does not create atems.sock. Reach that process on loopback.
upstream atems_app {
    server 127.0.0.1:5000 fail_timeout=0;
}

# After port 443 is up, serve the ACME path and redirect every other request.
# A server-level redirect would block renewal.
server {
    listen 80;
    listen [::]:80;
    server_name atems.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name atems.example.com;

    ssl_certificate /etc/letsencrypt/live/atems.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/atems.example.com/privkey.pem;
    ssl_protocols TLSv1.3;
    ssl_session_tickets off;
    ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384;
    # TLS_GROUPS_LINE

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    access_log /var/log/nginx/atems_access.log;
    error_log /var/log/nginx/atems_error.log;
    client_max_body_size 10M;

    location /static {
        alias /var/www/atems/static;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location / {
        limit_req zone=atems_limit burst=20 nodelay;
        proxy_pass http://atems_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        proxy_connect_timeout 120s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }
}
EOF
  # Hybrid name only. No secp384r1 and no "?" prefix.
  sudo sed -i 's|^[[:space:]]*# TLS_GROUPS_LINE$|    ssl_conf_command Groups X25519MLKEM768;|' /etc/nginx/sites-available/atems
elif [[ "$nginx_ssl_conf" -eq 1 ]]; then
  echo "X25519MLKEM768 is not available. This HTTPS profile is not post-quantum: TLS 1.2 limited to ECDHE and AES-256-GCM, plus TLS 1.3. Groups left unset."
  sudo tee /etc/nginx/sites-available/atems >/dev/null <<'EOF'
# Rate limiting
limit_req_zone $binary_remote_addr zone=atems_limit:10m rate=10r/s;

# Host nginx uses 127.0.0.1:5000. atems.service passes --bind 127.0.0.1:5000.
# gunicorn.conf.py binds 0.0.0.0:5000 for Docker only.
# It does not create atems.sock. Reach that process on loopback.
upstream atems_app {
    server 127.0.0.1:5000 fail_timeout=0;
}

# After port 443 is up, serve the ACME path and redirect every other request.
# A server-level redirect would block renewal.
server {
    listen 80;
    listen [::]:80;
    server_name atems.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS server. This profile is not post-quantum.
# TLS 1.2 is limited to ECDHE and AES-256-GCM. TLS 1.3 is enabled.
# Groups is unset. Do not pin secp384r1.
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name atems.example.com;

    ssl_certificate /etc/letsencrypt/live/atems.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/atems.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_session_tickets off;
    ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    access_log /var/log/nginx/atems_access.log;
    error_log /var/log/nginx/atems_error.log;
    client_max_body_size 10M;

    location /static {
        alias /var/www/atems/static;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location / {
        limit_req zone=atems_limit burst=20 nodelay;
        proxy_pass http://atems_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        proxy_connect_timeout 120s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }
}
EOF
else
  echo "nginx $nginx_ver is older than 1.19.4, so ssl_conf_command is omitted. This HTTPS profile is not post-quantum: TLS 1.2 limited to ECDHE and AES-256-GCM, plus TLS 1.3. Groups left unset. Do not pin secp384r1."
  sudo tee /etc/nginx/sites-available/atems >/dev/null <<'EOF'
# Rate limiting
limit_req_zone $binary_remote_addr zone=atems_limit:10m rate=10r/s;

# Host nginx uses 127.0.0.1:5000. atems.service passes --bind 127.0.0.1:5000.
# gunicorn.conf.py binds 0.0.0.0:5000 for Docker only.
# It does not create atems.sock. Reach that process on loopback.
upstream atems_app {
    server 127.0.0.1:5000 fail_timeout=0;
}

# After port 443 is up, serve the ACME path and redirect every other request.
# A server-level redirect would block renewal.
server {
    listen 80;
    listen [::]:80;
    server_name atems.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS server. This profile is not post-quantum.
# nginx 1.18 has no ssl_conf_command. TLS 1.2 is limited to ECDHE and
# AES-256-GCM. TLS 1.3 is enabled. Groups is unset. Do not pin secp384r1.
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name atems.example.com;

    ssl_certificate /etc/letsencrypt/live/atems.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/atems.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_session_tickets off;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    access_log /var/log/nginx/atems_access.log;
    error_log /var/log/nginx/atems_error.log;
    client_max_body_size 10M;

    location /static {
        alias /var/www/atems/static;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location / {
        limit_req zone=atems_limit burst=20 nodelay;
        proxy_pass http://atems_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        proxy_connect_timeout 120s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }
}
EOF
fi

if ! sudo nginx -t; then
  sudo cp /etc/nginx/sites-available/atems.http-only /etc/nginx/sites-available/atems
  echo "nginx -t failed. The previous site was restored."
  exit 1
fi
sudo systemctl reload nginx
```

---

## 5. Firewall Configuration

```bash
# Allow HTTP, HTTPS, and SSH
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

---

## 6. Monitoring and Maintenance

### Check Service Status

```bash
# ATEMS application
sudo systemctl status atems
sudo journalctl -u atems -f

# Nginx
sudo systemctl status nginx
sudo tail -f /var/log/nginx/atems_access.log
sudo tail -f /var/log/nginx/atems_error.log
```

### Database Backup

```bash
# Create backup script
cat > /usr/local/bin/backup-atems-db.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/var/backups/atems"
mkdir -p $BACKUP_DIR
DATE=$(date +%Y%m%d_%H%M%S)
cp /var/www/atems/atems_production.db $BACKUP_DIR/atems_db_$DATE.db
find $BACKUP_DIR -name "atems_db_*.db" -mtime +7 -delete
EOF

chmod +x /usr/local/bin/backup-atems-db.sh

# Add to crontab (daily at 2 AM)
(crontab -l 2>/dev/null; echo "0 2 * * * /usr/local/bin/backup-atems-db.sh") | crontab -
```

### SSL Certificate Renewal

Certbot auto-renews certificates. Test renewal:

```bash
sudo certbot renew --dry-run
```

---

## 7. Performance Tuning

### Nginx Worker Processes

Edit `/etc/nginx/nginx.conf`:

```nginx
worker_processes auto;
worker_connections 1024;
```

### Gunicorn Workers

Recommended: `(2 x CPU cores) + 1`

For 4-core server: 9 workers

Update `/etc/systemd/system/atems.service`:

```ini
ExecStart=/var/www/atems/.venv/bin/gunicorn \
    --workers 9 \
    --bind 127.0.0.1:5000 \
    ...
```

Then reload:

```bash
sudo systemctl daemon-reload
sudo systemctl restart atems
```

---

## 8. Demo Accounts

The following accounts are available for demo purposes:

| Username | Password   | Role  | Permissions                          |
|----------|------------|-------|--------------------------------------|
| admin    | admin123   | Admin | Full access including Flask-Admin    |
| user     | user123    | User  | Check in/out, view tools, reports    |

**Important:** Change these passwords in production!

```bash
source /var/www/atems/.venv/bin/activate
python -c "
from atems import create_app
from extensions import db
from models.user import User

app = create_app()
with app.app_context():
    admin = User.query.filter_by(username='admin').first()
    admin.set_password('YOUR_SECURE_PASSWORD_HERE')
    db.session.commit()
    print('Admin password updated')
"
```

---

## 9. Troubleshooting

### ATEMS won't start

```bash
# Check logs
sudo journalctl -u atems -n 50
sudo tail -f /var/log/atems/error.log

# Check permissions
sudo chown -R www-data:www-data /var/www/atems
sudo chmod -R 755 /var/www/atems

# Restart service
sudo systemctl restart atems
```

### 502 Bad Gateway

```bash
# Check if ATEMS is running
sudo systemctl status atems

# The unit listens on port 5000. It does not create atems.sock.
curl -fsS http://127.0.0.1:5000/api/health

# Check nginx error log
sudo tail -f /var/log/nginx/atems_error.log
```

### Database locked errors

```bash
# Increase timeout in atems.py
# Add to config:
app.config['SQLALCHEMY_POOL_TIMEOUT'] = 30
```

---

## 10. Security Checklist

- [ ] SSL certificate installed and auto-renewal configured
- [ ] Firewall enabled (ufw) with only necessary ports open
- [ ] Default passwords changed for all demo accounts
- [ ] SECRET_KEY set to strong random value
- [ ] DEBUG=False in production
- [ ] Regular database backups configured
- [ ] Log rotation configured
- [ ] Rate limiting enabled in Nginx
- [ ] Security headers configured
- [ ] Ubuntu Pro security updates enabled

---

## Support

For issues or questions:
- Email: operator@example.com
- Documentation: https://atems.example.com/docs

---

**ATEMS** - Advanced Tool & Equipment Management System  
© 2026 Curt Alfrey
