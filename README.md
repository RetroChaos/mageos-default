# MageOS Docker Environment

Local development stack for [Mage-OS](https://mage-os.org/) (Magento Open Source-compatible).

## Stack

- `php-fpm` — PHP 8.3-FPM with required Magento/Mage-OS extensions
- `nginx` — webserver, proxies PHP to `php-fpm`
- `db` — MariaDB 10.6
- `redis` — cache & session storage
- `opensearch` — catalog search
- `mailhog` — catches outbound email, UI at http://localhost:8025

## First-time setup

1. Build and start the containers:

   ```bash
   docker compose up -d --build
   ```

2. Install Mage-OS into `./src` (empty on first run):

   ```bash
   docker compose exec php-fpm composer create-project -s beta \
     mage-os/project-community-edition /var/www/html
   ```

3. Run the Magento installer, pointing it at the other containers:

   ```bash
   docker compose exec php-fpm bin/magento setup:install \
     --base-url=http://localhost:8080/ \
     --db-host=db \
     --db-name=mageos \
     --db-user=mageos \
     --db-password=mageos \
     --search-engine=opensearch \
     --opensearch-host=opensearch \
     --opensearch-port=9200 \
     --cache-backend=redis \
     --cache-backend-redis-server=redis \
     --page-cache=redis \
     --page-cache-redis-server=redis \
     --session-save=redis \
     --session-save-redis-host=redis \
     --admin-firstname=Admin \
     --admin-lastname=User \
     --admin-email=admin@example.com \
     --admin-user=admin \
     --admin-password=Admin123! \
     --language=en_US \
     --currency=USD \
     --timezone=America/Chicago \
     --use-rewrites=1
   ```

4. Visit http://localhost:8080

Adjust ports/credentials in `.env` before first build if you need different values.

## Common commands

```bash
docker compose up -d          # start
docker compose down           # stop
docker compose logs -f nginx  # tail logs
docker compose exec php-fpm bash   # shell into the app container
```
