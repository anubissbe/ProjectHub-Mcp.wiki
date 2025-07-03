# 📦 Installation Guide

This guide will help you install and configure ProjectHub-MCP in various environments. Choose the installation method that best fits your needs.

## 🎯 Quick Installation (Recommended)

### Prerequisites
- Docker and Docker Compose installed
- At least 2GB RAM available
- Ports 3008, 5174, and 5433 available

### One-Command Installation
```bash
# For Synology NAS (Production-Ready)
ssh -p 2222 Bert@192.168.1.24 'docker stop projecthub-backend projecthub-frontend projecthub-postgres 2>/dev/null; docker rm projecthub-backend projecthub-frontend projecthub-postgres 2>/dev/null; docker network create root_projecthub-network 2>/dev/null; docker run -d --name projecthub-postgres -e POSTGRES_USER=projecthub -e POSTGRES_PASSWORD=projecthub_password -e POSTGRES_DB=projecthub_mcp -p 5433:5432 --network root_projecthub-network postgres:15-alpine && docker run -d --name projecthub-backend -p 3008:3001 -e DATABASE_URL=postgresql://projecthub:projecthub_password@projecthub-postgres:5432/projecthub_mcp -e JWT_SECRET=your-secret-key-here -e CORS_ORIGIN="*" --network root_projecthub-network telkombe/projecthub-backend:complete-v4.7.1 && docker run -d --name projecthub-frontend -p 5174:80 --network root_projecthub-network telkombe/projecthub-frontend:synology-v2'

# For Local Development
git clone https://github.com/anubissbe/ProjectHub-Mcp.git
cd ProjectHub-Mcp
docker-compose up -d
```

## 🐳 Docker Installation

### Method 1: Using Pre-built Images
```bash
# Create network
docker network create projecthub-network

# Start PostgreSQL
docker run -d --name projecthub-postgres \
  -e POSTGRES_USER=projecthub \
  -e POSTGRES_PASSWORD=projecthub_password \
  -e POSTGRES_DB=projecthub_mcp \
  -p 5433:5432 \
  --network projecthub-network \
  postgres:15-alpine

# Start Backend (Complete with all features)
docker run -d --name projecthub-backend \
  -p 3008:3001 \
  -e DATABASE_URL=postgresql://projecthub:projecthub_password@projecthub-postgres:5432/projecthub_mcp \
  -e JWT_SECRET=your-secret-key-here \
  -e CORS_ORIGIN="*" \
  --network projecthub-network \
  telkombe/projecthub-backend:complete-v4.7.1

# Start Frontend
docker run -d --name projecthub-frontend \
  -p 5174:80 \
  --network projecthub-network \
  telkombe/projecthub-frontend:synology-v2
```

### Method 2: Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: projecthub-postgres
    environment:
      POSTGRES_USER: projecthub
      POSTGRES_PASSWORD: projecthub_password
      POSTGRES_DB: projecthub_mcp
    ports:
      - "5433:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - projecthub-network

  backend:
    image: telkombe/projecthub-backend:complete-v4.7.1
    container_name: projecthub-backend
    environment:
      DATABASE_URL: postgresql://projecthub:projecthub_password@postgres:5432/projecthub_mcp
      JWT_SECRET: your-secret-key-here
      CORS_ORIGIN: "*"
    ports:
      - "3008:3001"
    depends_on:
      - postgres
    networks:
      - projecthub-network

  frontend:
    image: telkombe/projecthub-frontend:synology-v2
    container_name: projecthub-frontend
    ports:
      - "5174:80"
    depends_on:
      - backend
    networks:
      - projecthub-network

volumes:
  postgres_data:

networks:
  projecthub-network:
    driver: bridge
```

Then run:
```bash
docker-compose up -d
```

## 🛠️ Development Installation

### Prerequisites
- Node.js 18+ and npm
- PostgreSQL 15+ (or use Docker)
- Git

### Step-by-Step Setup
```bash
# 1. Clone the repository
git clone https://github.com/anubissbe/ProjectHub-Mcp.git
cd ProjectHub-Mcp

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# 4. Start PostgreSQL (if not using Docker)
# Set up your local PostgreSQL instance

# 5. Start the development environment
npm run dev

# Or use the development script
./start.sh --dev
```

### Environment Configuration
Create a `.env` file in the root directory:
```bash
# Database
DATABASE_URL=postgresql://projecthub:password@localhost:5433/projecthub_mcp

# Security
JWT_SECRET=your-super-secure-secret-key-here
WEBHOOK_SECRET=your-webhook-secret-here

# Server Configuration
PORT=3008
CORS_ORIGIN=http://localhost:5174

# Optional: Email Configuration
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@example.com
SMTP_PASS=your-app-password
```

## ☁️ Cloud Deployment

### AWS ECS
```bash
# Use the provided AWS ECS task definition
aws ecs create-service --cluster projecthub --task-definition projecthub-task --service-name projecthub-service
```

### Google Cloud Run
```bash
# Deploy to Cloud Run
gcloud run deploy projecthub --image telkombe/projecthub-backend:complete-v4.7.1 --platform managed
```

### DigitalOcean App Platform
```yaml
# app.yaml
name: projecthub-mcp
services:
- name: backend
  image:
    registry_type: DOCKER_HUB
    repository: telkombe/projecthub-backend
    tag: complete-v4.7.1
  instance_count: 1
  instance_size_slug: basic-xxs
  envs:
  - key: DATABASE_URL
    value: ${db.DATABASE_URL}
  - key: JWT_SECRET
    value: ${JWT_SECRET}

databases:
- name: projecthub-db
  engine: PG
  version: "15"
```

## 🔧 Configuration

### Database Setup
```sql
-- Create database and user
CREATE DATABASE projecthub_mcp;
CREATE USER projecthub WITH ENCRYPTED PASSWORD 'projecthub_password';
GRANT ALL PRIVILEGES ON DATABASE projecthub_mcp TO projecthub;
```

### Environment Variables
| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Yes | - |
| `JWT_SECRET` | Secret for JWT token signing | Yes | - |
| `PORT` | Backend server port | No | 3001 |
| `CORS_ORIGIN` | Allowed CORS origins | No | * |
| `SMTP_HOST` | Email server host | No | - |
| `SMTP_PORT` | Email server port | No | 587 |
| `SMTP_USER` | Email username | No | - |
| `SMTP_PASS` | Email password | No | - |

### Security Configuration
```bash
# Generate secure JWT secret
openssl rand -hex 32

# Generate webhook secret
openssl rand -hex 16
```

## ✅ Verification

### Health Checks
```bash
# Check backend health
curl http://localhost:3008/health

# Check frontend
curl http://localhost:5174/

# Check database connection
docker exec projecthub-postgres pg_isready -U projecthub
```

### Access the Application
1. **Frontend**: http://localhost:5174
2. **Backend API**: http://localhost:3008
3. **Database**: localhost:5433

### Default Credentials
- **Admin**: admin@projecthub.com / admin123
- **Developer**: developer@projecthub.com / dev123

## 🔍 Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Check what's using the port
sudo lsof -i :5174
sudo lsof -i :3008

# Kill the process if needed
sudo kill -9 <PID>
```

#### Database Connection Issues
```bash
# Check PostgreSQL logs
docker logs projecthub-postgres

# Test connection
psql -h localhost -p 5433 -U projecthub -d projecthub_mcp
```

#### Frontend Not Loading
```bash
# Check frontend logs
docker logs projecthub-frontend

# Verify nginx configuration
docker exec projecthub-frontend cat /etc/nginx/conf.d/default.conf
```

#### Authentication Issues
```bash
# Check JWT secret is set
echo $JWT_SECRET

# Verify backend logs
docker logs projecthub-backend
```

### Performance Optimization
```bash
# Increase PostgreSQL memory (if using Docker)
docker run -d --name projecthub-postgres \
  -e POSTGRES_USER=projecthub \
  -e POSTGRES_PASSWORD=projecthub_password \
  -e POSTGRES_DB=projecthub_mcp \
  -p 5433:5432 \
  --memory=1g \
  --cpus=0.5 \
  postgres:15-alpine -c shared_buffers=256MB -c max_connections=200
```

## 📋 Next Steps

After successful installation:

1. **Configure Users**: Visit [User Management](Admin-Users) guide
2. **Set Up Projects**: See [Project Management](User-Guide-Projects) guide  
3. **Explore Analytics**: Check [Analytics Guide](User-Guide-Analytics)
4. **Configure Security**: Review [Security Configuration](Admin-Security)
5. **Set Up Monitoring**: See [Monitoring Guide](Admin-Monitoring)

## 🆘 Need Help?

- **📚 Documentation**: Browse other wiki pages
- **🐛 Issues**: [GitHub Issues](https://github.com/anubissbe/ProjectHub-Mcp/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/anubissbe/ProjectHub-Mcp/discussions)
- **🔒 Security**: See [Security Policy](https://github.com/anubissbe/ProjectHub-Mcp/security/policy)

---

**Last Updated**: July 3, 2025 • **Version**: 4.7.1