# Lightning.news Deployment Rules

## ⚠️ CLAUDE AI GIT RULES
- **NEVER add Claude attribution to commits, PRs, or any git messages**
- **NEVER use "Generated with Claude Code" in git operations**
- **Keep all git messages clean and professional**
- **Focus on technical changes, not AI assistance**

## Environment Overview
- **Production**: Native WordPress at `/var/www/html/` → lightning.news
- **Staging**: Docker container → staging.lightning.news
- **Local Dev**: Docker-compose → localhost:8080

## Database Configuration
- **Shared MySQL Server**: localhost
- **Production DB**: `wordpress` (user: `wordpress`)
- **Staging DB**: `wordpress_staging` (user: `wordpress_staging`)
- **Dev DB**: Local MySQL container

## Deployment Pipeline
**PRODUCTION-SAFE**: Only deploys to staging, never touches live site automatically

### Local Development
```bash
# Start local environment
docker-compose up -d

# Install dependencies
docker-compose exec wordpress wp plugin install --activate

# Database sync from staging
npm run db:pull:staging
```

### Staging Deployment
```bash
# Build and deploy to staging
docker build -t lightning-staging .
docker run -d --name staging-wp \
  -p 8081:80 \
  -e WORDPRESS_DB_HOST=localhost \
  -e WORDPRESS_DB_NAME=wordpress_staging \
  -e WORDPRESS_DB_USER=wordpress_staging \
  lightning-staging

# Sync production database to staging (weekly)
npm run db:sync:prod-to-staging
```

### Production Deployment
**⚠️ MANUAL ONLY - NO AUTOMATED PRODUCTION DEPLOYS**

```bash
# NEVER run automated production deployments
# Production changes must be manually reviewed and applied
# Current pipeline: Local → Staging ONLY

# For manual production updates (advanced users only):
# 1. Test thoroughly on staging first
# 2. Create full backup
# 3. Apply changes manually via FTP/SSH
# 4. Monitor site health
```

## Server Setup Commands

### Initial Staging Setup
```bash
# Create staging database
mysql -u root -p -e "CREATE DATABASE wordpress_staging;"
mysql -u root -p -e "CREATE USER 'wordpress_staging'@'localhost' IDENTIFIED BY 'GENERATE_SECURE_PASSWORD';"
mysql -u root -p -e "GRANT ALL PRIVILEGES ON wordpress_staging.* TO 'wordpress_staging'@'localhost';"

# Setup staging Apache vhost for Docker proxy
# Add to /etc/apache2/sites-available/staging.lightning.news.conf:
<VirtualHost *:80>
    ServerName staging.lightning.news
    ProxyPass / http://localhost:8081/
    ProxyPassReverse / http://localhost:8081/
    ProxyPreserveHost On
</VirtualHost>

# Install Docker if not present
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
```

### SSL Setup for Staging
```bash
# Add SSL certificate for staging subdomain
certbot --apache -d staging.lightning.news
```

## File Structure
```
lightning.news/
├── docker-compose.yml          # Local dev environment
├── Dockerfile                  # Staging container
├── wp-content/                 # WordPress themes/plugins
├── scripts/
│   ├── backup.sh              # Production backup
│   ├── deploy-staging.sh      # Staging deployment
│   ├── deploy-prod.sh         # Production deployment
│   └── db-sync.sh             # Database sync utilities
├── .deployignore              # Files to exclude from prod deploy
└── CLAUDE.md                  # This file
```

## Backup Strategy
- **Daily**: Automated MySQL dumps via cron
- **Pre-deployment**: Manual backup before each production deploy
- **Weekly**: Full site backup (files + database)
- **Storage**: Local backups + offsite (S3/Google Drive)

## Security Notes
- Staging uses separate database user with limited permissions
- Docker containers run as non-root user
- Staging subdomain should be password protected or IP restricted
- Regular WordPress core/plugin updates on staging first

## Monitoring
- **Uptime**: Monitor both lightning.news and staging.lightning.news
- **SSL**: Certificate expiration alerts
- **Disk space**: 13GB+ WordPress installation needs monitoring
- **Database**: Regular query performance checks

## Emergency Procedures
- **Site down**: Check Apache status, restart if needed
- **Database issues**: Use latest backup from `/var/backups/`
- **SSL expired**: `certbot renew --force-renewal`
- **Rollback**: Use Git tags and database backup restoration

## Development Workflow
1. **Feature development**: Local Docker environment
2. **Testing**: Deploy to staging container
3. **QA**: Test on staging.lightning.news
4. **Production**: **MANUAL ONLY** - No automated production deployments
5. **Staging approval**: Use staging for client/team review before manual prod updates

## Common Commands
```bash
# Check production status
systemctl status apache2
systemctl status mysql

# View logs
tail -f /var/log/apache2/error.log
tail -f /var/log/mysql/error.log

# WordPress CLI (production)
wp --path=/var/www/html core version
wp --path=/var/www/html plugin list

# Container management
docker ps                    # List running containers
docker logs staging-wp      # View staging logs
docker exec -it staging-wp bash  # Access staging container
```