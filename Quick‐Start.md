# ⚡ Quick Start Guide

<div align="center">

**Get Sentinel-Logs running in 5 minutes**

[![Installation](https://img.shields.io/badge/Time-5_minutes-success?style=for-the-badge)](.)
[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green?style=for-the-badge)](.)

</div>

---

## 📋 Prerequisites

> **Before you begin, ensure you have:**

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| 🐳 **Docker Engine** | 20.10+ | Latest |
| 🐳 **Docker Compose** | 2.0+ | Latest |
| 💾 **RAM** | 4 GB | 8 GB |
| 💿 **Disk Space** | 20 GB | 50 GB |
| 🖥️ **OS** | Linux, macOS, Windows (WSL2) | Ubuntu 22.04 LTS |

---

## 🚀 Installation Steps

### Step 1️⃣: Clone Repository

```bash
git clone https://github.com/05tanish/sentinel-logs.git
cd sentinel-logs
```

<details>
<summary>💡 <b>Alternative: Download ZIP</b></summary>

```bash
wget https://github.com/05tanish/sentinel-logs/archive/refs/heads/main.zip
unzip main.zip
cd sentinel-logs-main
```

</details>

---

### Step 2️⃣: Configure Environment

```bash
# Copy example configuration
cp .env.example .env

# Edit with your passwords
nano .env  # or vim, code, etc.
```

#### 🔐 Required Changes

| Variable | How to Generate | Example |
|----------|----------------|---------|
| `POSTGRES_PASSWORD` | Strong password | `MySecureP@ssw0rd!` |
| `JWT_SECRET` | `openssl rand -base64 32` | `abc123...` |
| `AGENT_API_KEY` | `openssl rand -hex 32` | `def456...` |
| `GF_SECURITY_ADMIN_PASSWORD` | Strong password | `GrafanaP@ss!` |

<details>
<summary>🔧 <b>Quick Generate All Secrets</b></summary>

```bash
echo "POSTGRES_PASSWORD=$(openssl rand -base64 24)"
echo "JWT_SECRET=$(openssl rand -base64 32)"
echo "AGENT_API_KEY=$(openssl rand -hex 32)"
echo "GF_SECURITY_ADMIN_PASSWORD=$(openssl rand -base64 24)"
```

</details>

---

### Step 3️⃣: Generate SSL Certificates

```bash
cd nginx
bash generate-certs.sh
cd ..
```

> ⚠️ **For Production:** Use Let's Encrypt or your organization's CA instead of self-signed certificates.

---

### Step 4️⃣: Start Services

```bash
# Build and start all containers
docker-compose up --build -d

# Wait for services to initialize (30-60 seconds)
sleep 30

# Verify all services are running
docker-compose ps
```

#### ✅ Expected Output

```
NAME                          STATUS
sentinel-logs-backend-1       Up
sentinel-logs-postgres-1      Up
sentinel-logs-nginx-1         Up
sentinel-logs-grafana-1       Up
sentinel-logs-loki-1          Up
```

---

### Step 5️⃣: Create Admin User

```bash
docker exec -it sentinel-logs-postgres-1 psql -U siem_admin -d siem_security -c "
INSERT INTO users (username, password, role) 
VALUES ('admin', '\$2a\$10\$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin')
ON CONFLICT (username) DO NOTHING;"
```

> ✅ **Success:** You should see `INSERT 0 1`

---

## 🌐 Access Your SIEM

<table>
<tr>
<td width="33%" align="center">

### 🎯 SIEM Dashboard
**https://localhost**

`admin` / `admin123`

Main security interface

</td>
<td width="33%" align="center">

### 📊 Grafana
**http://localhost:3000**

`admin` / (from .env)

Metrics & dashboards

</td>
<td width="33%" align="center">

### 🔌 API
**https://localhost/api**

JWT token required

REST API endpoints

</td>
</tr>
</table>

> ⚠️ **CRITICAL:** Change the admin password immediately after first login!

---

## 🤖 Install First Agent

<table>
<tr>
<td width="50%">

### Method 1: NPM (Recommended)

```bash
# On target server
npm install -g sentinel-logs-agent

# Configure
siem-agent init

# Start
siem-agent start
```

</td>
<td width="50%">

### Method 2: From Source

```bash
# On target server
cd /opt
sudo git clone https://github.com/05tanish/sentinel-logs.git
cd sentinel-logs/Agent
sudo npm install --production
sudo cp config.example.json config.json
sudo nano config.json
sudo node index.js
```

</td>
</tr>
</table>

---

## ✅ Verify Installation

### 1. Check Services

```bash
# All services running
docker-compose ps

# Should show all services as "Up"
```

### 2. Test API

```bash
# Backend health check
curl -k https://localhost/api/health

# Expected: {"status":"OK",...}
```

### 3. View Logs

```bash
# Backend logs
docker-compose logs --tail=50 backend

# All services
docker-compose logs --tail=20
```

### 4. Check Dashboard

1. Open https://localhost in browser
2. Accept SSL warning (self-signed cert)
3. Login with `admin` / `admin123`
4. You should see the dashboard

---

## 🎯 Next Steps

<table>
<tr>
<td width="20%" align="center">

### 1️⃣
🔐 [Change Password](User-Management#change-password)

</td>
<td width="20%" align="center">

### 2️⃣
🤖 [Deploy Agents](Agent-Deployment)

</td>
<td width="20%" align="center">

### 3️⃣
🎯 [Configure Rules](Detection-Rules)

</td>
<td width="20%" align="center">

### 4️⃣
🚨 [Setup Alerts](Alert-Management)

</td>
<td width="20%" align="center">

### 5️⃣
📊 [View Dashboards](Monitoring)

</td>
</tr>
</table>

---

## 🆘 Troubleshooting

<details>
<summary>❌ <b>Services won't start</b></summary>

```bash
# Check Docker is running
docker ps

# View detailed logs
docker-compose logs

# Restart services
docker-compose restart
```

</details>

<details>
<summary>❌ <b>Can't access dashboard</b></summary>

```bash
# Check firewall
sudo ufw status

# Verify ports are open
sudo netstat -tulpn | grep -E '443|3000'

# Check nginx logs
docker-compose logs nginx
```

</details>

<details>
<summary>❌ <b>Database connection failed</b></summary>

```bash
# Check PostgreSQL is running
docker-compose ps postgres

# Test connection
docker-compose exec postgres psql -U siem_admin -d siem_security -c "SELECT 1;"

# Restart database
docker-compose restart postgres
```

</details>

> 📖 **More help:** See [Troubleshooting Guide](Troubleshooting)

---

<div align="center">

## 🎉 Congratulations!

**Your SIEM is now running!**

[📚 Read Full Documentation](Home) | [🤖 Deploy More Agents](Agent-Deployment) | [🔧 Configure System](Configuration)

</div>
