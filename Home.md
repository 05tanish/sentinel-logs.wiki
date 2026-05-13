# 🛡️ Welcome to Sentinel-Logs Wiki

<div align="center">

**Enterprise-Grade Security Information and Event Management (SIEM) System**

[![GitHub Stars](https://img.shields.io/github/stars/05tanish/sentinel-logs?style=for-the-badge)](https://github.com/05tanish/sentinel-logs)
[![NPM Version](https://img.shields.io/npm/v/sentinel-logs-agent?style=for-the-badge)](https://www.npmjs.com/package/sentinel-logs-agent)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

</div>

---

## 🚀 Getting Started

<table>
<tr>
<td width="33%" align="center">

### 📖 [Installation Guide](Installation-Guide)
Complete setup instructions for all scenarios

</td>
<td width="33%" align="center">

### ⚡ [Quick Start](Quick-Start)
Get running in 5 minutes

</td>
<td width="33%" align="center">

### ⚙️ [Configuration](Configuration)
Environment variables and settings

</td>
</tr>
</table>

---

## 📚 Documentation

### 🎯 Core Features

| Topic | Description |
|-------|-------------|
| 🤖 **[Agent Deployment](Agent-Deployment)** | Install agents on your servers |
| 🔌 **[API Reference](API-Reference)** | REST API documentation |
| 🎯 **[Detection Rules](Detection-Rules)** | Threat detection configuration |
| 🚨 **[Alert Management](Alert-Management)** | Working with alerts |

### 👨‍💼 Administration

| Topic | Description |
|-------|-------------|
| 👥 **[User Management](User-Management)** | RBAC and permissions |
| 💾 **[Backup & Restore](Backup-and-Restore)** | Data protection |
| 📊 **[Monitoring](Monitoring)** | Prometheus and Grafana |
| 🔧 **[Troubleshooting](Troubleshooting)** | Common issues and solutions |

### 🚀 Advanced Topics

| Topic | Description |
|-------|-------------|
| 🏢 **[Production Deployment](Production-Deployment)** | Security hardening |
| 🔒 **[Air-Gapped Installation](Air-Gapped-Installation)** | Isolated networks |
| ⚡ **[Performance Tuning](Performance-Tuning)** | Optimization guide |
| 🎨 **[Custom Rules](Custom-Rules)** | Create detection rules |

---

## 🎓 Learning Path

```mermaid
graph LR
    A[📖 Read Quick Start] --> B[⚙️ Install SIEM]
    B --> C[🤖 Deploy Agents]
    C --> D[🎯 Configure Rules]
    D --> E[🚨 Manage Alerts]
    E --> F[� Monitor System]
    
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#fce4ec
    style F fill:#e0f2f1
```

---

## 💡 Quick Links

<table>
<tr>
<td width="50%">

### 🔗 Resources
- 📦 [GitHub Repository](https://github.com/05tanish/sentinel-logs)
- 📦 [NPM Agent Package](https://www.npmjs.com/package/sentinel-logs-agent)
- 📖 [Installation Guide](Installation-Guide)
- 🔌 [API Reference](API-Reference)

</td>
<td width="50%">

### 🆘 Get Help
- 🐛 [Report Issues](https://github.com/05tanish/sentinel-logs/issues)
- 💬 [Discussions](https://github.com/05tanish/sentinel-logs/discussions)
- 🔧 [Troubleshooting](Troubleshooting)
- 📧 [Contact Support](mailto:tanishjain626@gmail.com)

</td>
</tr>
</table>

---

## 🎯 Use Cases

<details>
<summary><b>🏢 Enterprise Security Monitoring</b></summary>

Monitor security events across your entire infrastructure:
- Real-time threat detection
- Compliance reporting (GDPR, HIPAA, PCI-DSS)
- Centralized log management
- Security incident response

</details>

<details>
<summary><b>🔒 Air-Gapped Environments</b></summary>

Perfect for isolated networks:
- No internet connectivity required
- Offline agent caching
- Internal network deployment
- High-security environments

</details>

<details>
<summary><b>☁️ Cloud & Hybrid Infrastructure</b></summary>

Monitor cloud and on-premise systems:
- Multi-cloud support (AWS, Azure, GCP)
- Hybrid infrastructure monitoring
- Container and Kubernetes logs
- Microservices monitoring

</details>

---

## 📊 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Client Infrastructure (Servers, Workstations, Firewalls)  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  Sentinel Agents      │  ← Lightweight collectors
         │  (Node.js)            │     with offline caching
         └───────────┬───────────┘
                     │ HTTPS + API Key
                     ▼
         ┌───────────────────────┐
         │  Nginx Reverse Proxy  │  ← SSL/TLS termination
         └───────────┬───────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  Backend API          │  ← Express.js REST API
         │  ├─ Parser Engine     │     Log parsing
         │  ├─ Rule Engine       │     Threat detection
         │  └─ Alert Manager     │     Alert generation
         └───────────┬───────────┘
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
┌────────────────┐      ┌────────────────┐
│  PostgreSQL    │      │  Grafana Loki  │
│  (Metadata)    │      │  (Log Storage) │
└────────┬───────┘      └────────┬───────┘
         │                       │
         └───────────┬───────────┘
                     ▼
         ┌───────────────────────┐
         │  Visualization        │
         │  ├─ React Dashboard   │  ← Modern web UI
         │  └─ Grafana           │     Metrics & dashboards
         └───────────────────────┘
```

---

## 🤝 Contributing

We welcome contributions! See our [Contributing Guide](Contributing) for details.

<table>
<tr>
<td align="center">
<img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
<br/>
<b>Pull Requests</b>
</td>
<td align="center">
<img src="https://img.shields.io/badge/Issues-open-blue.svg?style=flat-square" alt="Issues"/>
<br/>
<b>Bug Reports</b>
</td>
<td align="center">
<img src="https://img.shields.io/badge/Docs-improve-orange.svg?style=flat-square" alt="Docs"/>
<br/>
<b>Documentation</b>
</td>
</tr>
</table>

---

<div align="center">

**Built with ❤️ for the Security Community**

[⭐ Star us on GitHub](https://github.com/05tanish/sentinel-logs) | [📦 Try the Agent](https://www.npmjs.com/package/sentinel-logs-agent) | [💬 Join Discussions](https://github.com/05tanish/sentinel-logs/discussions)

</div>
