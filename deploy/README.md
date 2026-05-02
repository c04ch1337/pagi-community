# Deploying to SWR-WEBSITE (3.148.111.5)

Static output lives in `website/public/` after `cd website && npm run build`.

From a machine with PuTTY `pscp` and the SWR-WEBSITE `.ppk`:

```bash
# Upload build
pscp -batch -r -i ~/.putty/SWR-WEBSITE.ppk website/public/* ubuntu@3.148.111.5:/tmp/pagi-community-staging/

# Install (run on server)
sudo mkdir -p /var/www/pagi-community
sudo rsync -a --delete /tmp/pagi-community-staging/ /var/www/pagi-community/
sudo chown -R www-data:www-data /var/www/pagi-community
```

Nginx site file: `deploy/nginx-pagi-community.conf` → `/etc/nginx/sites-available/pagi-community`.

When `pagi.community` DNS points here, obtain HTTPS with:

`sudo certbot --nginx -d pagi.community -d www.pagi.community`
