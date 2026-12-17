# ATEMS — Website deployment

Files for deploying ATEMS to https://atems.example.com.

| File | Purpose |
|------|---------|
| `nginx-atems.conf` | HTTP bootstrap: ACME challenge only. TLS is the Enable HTTPS installer in `NGINX_DEPLOYMENT.md` |
| `atems.service` | systemd unit for gunicorn |
| `DEPLOY_NOW.md` | Step-by-step deploy instructions |
| `PORT_INFO.md` | Port scheme |
| Nginx | Bootstrap with `nginx-atems.conf`, then the Enable HTTPS installer in `NGINX_DEPLOYMENT.md` |

See **NGINX_DEPLOYMENT.md** for the current Nginx setup on the ansible server.
