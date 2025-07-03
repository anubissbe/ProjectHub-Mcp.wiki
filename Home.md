# 🚀 ProjectHub-MCP Wiki

Welcome to the comprehensive documentation for **ProjectHub-MCP** - the enterprise-grade project management system with seamless MCP (Model Context Protocol) integration.

## 📚 Documentation Overview

| Section | Description | Quick Links |
|---------|-------------|-------------|
| **🚀 Getting Started** | Quick setup and installation | [Installation Guide](Installation-Guide) • [Quick Start](Quick-Start) |
| **👤 User Guide** | End-user documentation | [Dashboard](User-Guide-Dashboard) • [Projects](User-Guide-Projects) • [Tasks](User-Guide-Tasks) |
| **👨‍💻 Developer Guide** | Technical documentation | [API Reference](API-Reference) • [Architecture](Architecture) • [Contributing](Contributing) |
| **🐳 Deployment** | Production deployment guides | [Synology NAS](Deployment-Synology) • [Docker](Deployment-Docker) • [Cloud](Deployment-Cloud) |
| **🔧 Administration** | System administration | [User Management](Admin-Users) • [Security](Admin-Security) • [Monitoring](Admin-Monitoring) |

## 🎯 What is ProjectHub-MCP?

ProjectHub-MCP is a next-generation project management platform that combines:

- **🏢 Enterprise Features**: Multi-tenant workspaces, role-based access control
- **📊 Advanced Analytics**: Real-time dashboards, performance metrics
- **🔗 MCP Integration**: Seamless integration with Model Context Protocol
- **🐳 Docker-Ready**: Containerized deployment for any environment
- **⚡ Dual Frontend**: Alpine.js (lightweight) and React (enterprise) options

## ⭐ Key Features

### Project & Task Management
- ✅ **Complete Project Lifecycle**: Planning → Active → Completed
- ✅ **Advanced Task System**: Priorities, estimates, dependencies
- ✅ **Kanban Boards**: Drag-and-drop interface with real-time updates
- ✅ **Calendar Integration**: Deadline visualization and scheduling

### Team Collaboration
- 👥 **Multi-Tenant Workspaces**: Complete data isolation
- 🔐 **Role-Based Access**: Admin → Manager → Developer → Viewer
- 📧 **Team Invitations**: Secure token-based invitations
- 🛡️ **Project-Level Security**: Granular access control

### Analytics & Reporting
- 📈 **Interactive Dashboards**: Customizable widgets and charts
- 📉 **Burndown Charts**: Sprint progress tracking
- 🚀 **Velocity Analysis**: Team performance metrics
- 📤 **Export Options**: PDF, Excel, CSV with branding

## 🚀 Quick Start Options

### Option 1: One-Click Deployment (Recommended)
```bash
# Deploy to Synology NAS with all fixes
ssh -p 2222 Bert@192.168.1.24 'docker run -d --name projecthub-frontend -p 5174:80 --network root_projecthub-network telkombe/projecthub-frontend:synology-v2'
```

### Option 2: Docker Compose
```bash
git clone https://github.com/anubissbe/ProjectHub-Mcp.git
cd ProjectHub-Mcp
docker-compose up -d
```

### Option 3: Development Setup
```bash
git clone https://github.com/anubissbe/ProjectHub-Mcp.git
cd ProjectHub-Mcp
./start.sh --dev
```

## 🌐 Live Demo

**Production Instance**: [http://192.168.1.24:5174](http://192.168.1.24:5174)

**Demo Credentials**:
- **Admin**: admin@projecthub.com / admin123
- **Developer**: developer@projecthub.com / dev123

## 📋 Documentation Structure

### For End Users
1. [**Installation Guide**](Installation-Guide) - Get ProjectHub-MCP running
2. [**User Dashboard Guide**](User-Guide-Dashboard) - Navigate the interface
3. [**Project Management**](User-Guide-Projects) - Create and manage projects
4. [**Task Management**](User-Guide-Tasks) - Work with tasks and workflows
5. [**Analytics Guide**](User-Guide-Analytics) - Understand metrics and reports

### For Developers
1. [**Architecture Overview**](Architecture) - System design and components
2. [**API Reference**](API-Reference) - Complete API documentation
3. [**Development Setup**](Development-Setup) - Local development environment
4. [**Contributing Guide**](Contributing) - How to contribute to the project
5. [**Testing Guide**](Testing) - Testing procedures and best practices

### For Administrators
1. [**Deployment Guides**](Deployment-Overview) - Production deployment options
2. [**User Management**](Admin-Users) - Managing users and permissions
3. [**Security Configuration**](Admin-Security) - Security best practices
4. [**Monitoring & Maintenance**](Admin-Monitoring) - System monitoring
5. [**Backup & Recovery**](Admin-Backup) - Data protection strategies

## 🆘 Support & Community

- **🐛 Bug Reports**: [GitHub Issues](https://github.com/anubissbe/ProjectHub-Mcp/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/anubissbe/ProjectHub-Mcp/discussions)
- **📖 Documentation**: This wiki and the [main README](https://github.com/anubissbe/ProjectHub-Mcp#readme)
- **🔒 Security**: See our [Security Policy](https://github.com/anubissbe/ProjectHub-Mcp/security/policy)

## 📊 Project Status

| Metric | Status | Details |
|--------|--------|---------|
| **Version** | ![Version](https://img.shields.io/badge/Version-4.7.1-blue.svg) | Latest stable release |
| **Security** | ✅ Secure | No active vulnerabilities |
| **Tests** | ✅ Passing | All automated tests green |
| **Deployment** | ✅ Production Ready | Running at http://192.168.1.24:5174 |

## 🗺️ Navigation Tips

- Use the **sidebar navigation** to browse different sections
- Check the **Table of Contents** on each page for quick navigation
- Use the **search functionality** to find specific topics
- All code examples are **copy-paste ready**
- External links open in new tabs

---

**Last Updated**: July 3, 2025 • **Version**: 4.7.1 • **Status**: Production Ready

> 💡 **Tip**: New to ProjectHub-MCP? Start with the [Installation Guide](Installation-Guide) and then explore the [User Guide](User-Guide-Dashboard) to get familiar with the interface.