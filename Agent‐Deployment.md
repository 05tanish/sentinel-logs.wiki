# Agent Deployment Guide

Complete guide for deploying Sentinel-Logs agents across your infrastructure.

---

## Overview

Agents are lightweight programs that collect logs from servers and send them to your SIEM system.

**Features:**
- ✅ Real-time log monitoring
- ✅ Offline caching
- ✅ Auto-retry on connection loss
- ✅ Low resource usage (<50MB RAM)
- ✅ Cross-platform (Linux, Windows, macOS)

---

## Installation Methods

### Method 1: NPM (Recommended)

```bash
npm install -g sentinel-logs-agent
```

### Method 2: From Source

```bash
cd /opt
sudo git clone https://github.com/05tanish/sentinel-logs.git
cd sentinel-logs/Agent
sudo npm install --production
```

---

## Configuration

Create `config.json`:

```json
{
  "backendUrl": "https://your-siem-server.com",
  "apiKey": "your_agent_api_key",
  "source": "web-server-01",
  "logPaths": [
    "/var/log/auth.log",
    "/var/log/syslog"
  ]
}
```

### Configuration Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `backendUrl` | Yes | SIEM server URL |
| `apiKey` | Yes | Agent API key (from server .env) |
| `source` | Yes | Unique agent identifier |
| `logPaths` | Yes | Array of log files to monitor |
| `retryInterval` | No | Retry delay when offline (ms, default: 30000) |

---

## Common Log Paths

### Linux
```json
{
  "logPaths": [
    "/var/log/auth.log",
    "/var/log/syslog",
    "/var/log/nginx/access.log",
    "/var/log/nginx/error.log",
    "/var/log/apache2/access.log"
  ]
}
```

### Windows
```json
{
  "logPaths": [
    "C:\\Windows\\System32\\winevt\\Logs\\Security.evtx",
    "C:\\inetpub\\logs\\LogFiles\\W3SVC1\\*.log"
  ]
}
```

### macOS
```json
{
  "logPaths": [
    "/var/log/system.log",
    "/var/log/secure.log"
  ]
}
```

---

## Run as Service

### Linux (systemd)

```bash
sudo tee /etc/systemd/system/siem-agent.service > /dev/null <<EOF
[Unit]
Description=Sentinel-Logs Agent
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/sentinel-logs/Agent
ExecStart=/usr/bin/node index.js
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable siem-agent
sudo systemctl start siem-agent
```

**Manage service:**
```bash
sudo systemctl status siem-agent
sudo systemctl restart siem-agent
sudo journalctl -u siem-agent -f
```

### Windows (NSSM)

```powershell
# Install NSSM
choco install nssm

# Install service
nssm install SentinelAgent "C:\Program Files\nodejs\node.exe" "C:\sentinel-logs\Agent\index.js"
nssm set SentinelAgent AppDirectory "C:\sentinel-logs\Agent"
nssm start SentinelAgent
```

**Manage service:**
```powershell
nssm status SentinelAgent
nssm restart SentinelAgent
nssm stop SentinelAgent
```

---

## Verification

### Check Agent Status

```bash
# Service status
sudo systemctl status siem-agent

# View logs
sudo journalctl -u siem-agent --since "5 minutes ago"

# Check if sending logs
sudo journalctl -u siem-agent | grep "sent"
```

### Test Connectivity

```bash
# Test SIEM server
curl -k https://your-siem-server/api/health

# Test with API key
curl -X POST https://your-siem-server/api/logs \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_agent_api_key" \
  -d '{"raw": "test log", "source": "test"}' \
  -k
```

### Verify in Dashboard

1. Login to SIEM Dashboard
2. Go to **Agents** tab
3. Check agent appears with status "Online"
4. Go to **Logs** tab
5. Verify logs from agent are appearing

---

## Mass Deployment

### Using Ansible

```yaml
---
- name: Deploy Sentinel-Logs Agent
  hosts: all
  become: yes
  vars:
    siem_server: "https://10.0.1.100"
    agent_api_key: "{{ vault_agent_api_key }}"
  
  tasks:
    - name: Install Node.js
      apt:
        name: nodejs
        state: present
    
    - name: Clone agent repository
      git:
        repo: https://github.com/05tanish/sentinel-logs.git
        dest: /opt/sentinel-logs
    
    - name: Install dependencies
      npm:
        path: /opt/sentinel-logs/Agent
        production: yes
    
    - name: Configure agent
      template:
        src: config.json.j2
        dest: /opt/sentinel-logs/Agent/config.json
        mode: '0600'
    
    - name: Install systemd service
      template:
        src: siem-agent.service.j2
        dest: /etc/systemd/system/siem-agent.service
    
    - name: Enable and start service
      systemd:
        name: siem-agent
        enabled: yes
        state: started
        daemon_reload: yes
```

---

## Troubleshooting

### Agent Shows "Backend Offline"

**Check connectivity:**
```bash
ping your-siem-server
curl -k https://your-siem-server/api/health
```

**Check firewall:**
```bash
sudo ufw status
sudo iptables -L
```

**Verify API key:**
```bash
cat /opt/sentinel-logs/Agent/config.json | grep apiKey
```

### No Logs Being Sent

**Check log file permissions:**
```bash
ls -la /var/log/auth.log
sudo chmod 644 /var/log/auth.log
```

**Restart agent:**
```bash
sudo systemctl restart siem-agent
```

### High CPU Usage

**Reduce monitored files:**
- Monitor fewer log files
- Increase `retryInterval` in config
- Use log rotation to keep files small

---

## Best Practices

1. **Unique Source Names** - Each agent should have a unique identifier
2. **Secure API Keys** - Use different keys for different environments
3. **Monitor Agent Status** - Set up alerts for offline agents
4. **Regular Updates** - Keep agents updated
5. **Log Rotation** - Prevent log files from growing too large

---

## See Also

- [Configuration](Configuration) - Environment variables
- [Monitoring](Monitoring) - Track agent health
- [Troubleshooting](Troubleshooting) - Common issues
