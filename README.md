# Lightning.news Deployment Repository

> **Production-Safe WordPress Deployment Pipeline**
> This repository contains deployment automation for lightning.news with isolated staging environment.

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Local Dev     │    │    Staging      │    │   Production    │
│                 │    │                 │    │                 │
│ Docker Compose  │───▶│ Docker Container│    │ Native WordPress│
│ localhost:8080  │    │staging.lightning│    │ lightning.news  │
│                 │    │ :8081 → :80     │    │ /var/www/html/  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │                        ▲
                              │                        │
                              ▼                        │
                        ┌─────────────────┐            │
                        │   Shared MySQL  │            │
                        │                 │            │
                        │ wordpress       │◄───────────┘
                        │ wordpress_staging│◄───────────┘
                        └─────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose
- Access to lightning.news production server
- MySQL credentials for staging database

### Local Development Setup
```bash
# Clone and start local environment
git clone <this-repo>
cd lightning.news
docker-compose up -d

# Access local WordPress at http://localhost:8080
# Default admin: admin/admin (created automatically)
```

**What happens**: Spins up isolated WordPress + MySQL containers on your machine. No connection to production servers.

### Staging Deployment
```bash
# Deploy to staging environment
./scripts/deploy-staging.sh
```

**What happens when you trigger staging deployment**:
1. **Builds Docker image** from current code in repo
2. **Stops existing staging container** (if running)
3. **Starts new container** on production server port 8081
4. **Container connects to `wordpress_staging` database** (separate from production)
5. **Apache proxy routes** staging.lightning.news → container:8081
6. **Staging site becomes available** at https://staging.lightning.news
7. **Production remains completely untouched** - no files, database, or processes affected

**Safety**: Staging runs in complete isolation from production. Different database, different container, different domain. Zero production risk.

## 📁 Repository Structure

```
lightning.news/
├── README.md                   # This documentation
├── CLAUDE.md                   # Claude AI deployment rules
├── docker-compose.yml          # Local development environment
├── Dockerfile                  # Staging container configuration
├── wp-content/                 # WordPress themes and plugins
├── scripts/
│   ├── deploy-staging.sh       # Staging deployment automation
│   ├── db-sync.sh              # Database synchronization
│   ├── backup.sh               # Backup utilities
│   └── setup-staging.sh        # Initial staging server setup
├── config/
│   ├── apache-staging.conf     # Apache configuration for staging
│   └── wp-config-staging.php   # WordPress config template
└── .deployignore               # Files excluded from deployments
```

## 🔒 Production Safety

**⚠️ IMPORTANT**: This deployment pipeline is designed to be **production-safe**:

- ✅ **Local development**: Isolated Docker containers
- ✅ **Staging deployment**: Separate database and Docker container
- 🚫 **Production deployment**: **MANUAL ONLY** - No automated production changes
- ✅ **Database isolation**: Staging uses `wordpress_staging` database
- ✅ **Zero production risk**: Live site remains completely untouched by automation

### Current Deployment Flow
```
Local Development → Staging → Manual Production Review
     (Docker)      (Docker)      (Manual Changes Only)
```

## 🗄️ Database Strategy

- **Production Database**: `wordpress` (existing, untouched)
- **Staging Database**: `wordpress_staging` (new, isolated)
- **Local Database**: Docker MySQL container
- **Data Flow**: Production → Staging (one-way sync for testing)

## 🛠️ Environment Details

### Production Environment
- **URL**: https://lightning.news
- **Path**: `/var/www/html/`
- **Server**: Apache2 with SSL (Let's Encrypt)
- **Database**: `wordpress` database
- **Size**: ~13GB WordPress installation
- **Status**: **Protected from automation**

### Staging Environment
- **URL**: https://staging.lightning.news
- **Container**: Docker on production server
- **Port**: 8081 → 80 (Apache proxy)
- **Database**: `wordpress_staging`
- **Purpose**: Testing and client review

### Local Development
- **URL**: http://localhost:8080
- **Environment**: Docker Compose
- **Database**: Local MySQL container
- **Purpose**: Feature development

## 📚 Documentation

- **[CLAUDE.md](./CLAUDE.md)**: Detailed deployment rules and commands for Claude AI
- **Server Setup**: Initial staging environment configuration
- **Backup Strategy**: Automated and manual backup procedures
- **Security**: Database isolation and access control
- **Monitoring**: Health checks and alert configuration

## 🔧 Common Commands

```bash
# Local development
docker-compose up -d                    # Start local environment
docker-compose logs -f wordpress        # View WordPress logs
docker-compose exec wordpress bash      # Access WordPress container

# Staging operations
docker ps                              # List running containers
docker logs staging-wp                 # View staging logs
docker exec -it staging-wp bash        # Access staging container

# Production monitoring (read-only)
systemctl status apache2               # Check Apache status
tail -f /var/log/apache2/error.log     # Monitor Apache logs
```

## 🚨 Emergency Procedures

- **Site Down**: Check Apache and MySQL services
- **Database Issues**: Use automated backups from `/var/backups/`
- **SSL Expired**: Run `certbot renew --force-renewal`
- **Rollback**: Use Git tags and database restoration

## 📈 Next Steps

1. **Setup staging database**: Create `wordpress_staging` with proper user permissions
2. **Configure Apache proxy**: Route staging.lightning.news to Docker container
3. **SSL certificate**: Add Let's Encrypt certificate for staging subdomain
4. **Automated backups**: Implement daily backup scheduling
5. **Monitoring**: Set up uptime and performance monitoring

## 🤝 Contributing

This repository is for lightning.news deployment automation. All changes should be:

1. **Tested locally** using Docker Compose
2. **Validated on staging** before any production consideration
3. **Never automatically applied to production**

## 🔐 Security Notes

- Staging database uses separate MySQL user with limited permissions
- Docker containers run with non-root users
- Production database credentials are never used in staging
- Staging should be password-protected or IP-restricted for client access

---

**Remember**: This deployment system prioritizes production safety over automation speed. The live lightning.news site remains protected from all automated changes.