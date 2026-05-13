# Troubleshooting Guide

Common issues and solutions for Sentinel-Logs.

---

## Quick Diagnostics

```bash
# Check all services
docker-compose ps

# View logs
docker-compose logs --tail=100

# Check backend health
curl -k https://localhost/api/health

# Check database
docker-compose exec postgres psql -U siem_admin -d siem_security -c "SELECT 1;"
```

---

## Backend Issues

### Backend Won't Start

**Symptoms:**
- Container exits immediately
- "Connection refused" errors

**Solutions:**

```bash
# 1. Check logs
docker-compose logs backend

# 2. Verify database is running
docker-compose ps postgres

# 3. Test database connection
docker-compose exec postgres psql -U siem_admin -d siem_security -c "SELECT 1;"

# 4. Check environment variables
docker-compose config | grep -A 20 backend

# 5. Restart in order
docker-compose down
docker-compose up -d postgres
sleep 10
docker-compose up -d backend
```

**Common Causes:**
- Missing `.env` file
- Invalid JWT_SECRET or AGENT_API_KEY
- Database not ready
- Port 4000 already in use

---

## Agent Issues

### Agent Not Sending Logs

**Symptoms:**
- Agent shows "Backend offline"
- No logs in dashboard

**Solutions:**

```bash
# 1. Check agent status
sudo systemctl status siem-agent
sudo journalctl -u siem-agent -f

# 2. Test connectivity
curl -k https://your-siem-server/api/health

# 3. Verify API key
grep apiKey /opt/sentinel-logs/Agent/config.json

# 4. Check log file permissions
ls -la /var/log/auth.log

# 5. Test manual send
curl -X POST https://your-siem-server/api/logs \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_agent_api_key" \
  -d '{"raw": "test", "source": "test"}' \
  -k

# 6. Restart agent
sudo systemctl restart siem-agent
```

**Common Causes:**
- Firewall blocking port 443
- Incorrect API key
- SSL certificate issues
- Log files not readable

---

## Database Issues

### High Memory Usage

**Solutions:**

```bash
# 1. Check database size
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "SELECT pg_size_pretty(pg_database_size('siem_security'));"

# 2. Check connections
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "SELECT count(*) FROM pg_stat_activity;"

# 3. Clear old logs
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "DELETE FROM logs WHERE created_at < NOW() - INTERVAL '90 days';"

# 4. Vacuum database
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "VACUUM FULL ANALYZE;"

# 5. Restart PostgreSQL
docker-compose restart postgres
```

### Database Connection Pool Exhausted

**Solution:**

```bash
# Increase pool size in .env
DB_POOL_MAX=50
DB_POOL_MIN=10

# Restart backend
docker-compose restart backend
```

---

## Authentication Issues

### Cannot Login to Dashboard

**Solutions:**

```bash
# 1. Verify user exists
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "SELECT username, role, is_active FROM users;"

# 2. Reset admin password
export ADMIN_PASSWORD=your_new_password
node scripts/reset-admin-password.js

# 3. Check JWT secret
docker-compose exec backend printenv | grep JWT_SECRET

# 4. Clear browser cache

# 5. Check backend logs
docker-compose logs backend | grep -i auth
```

### "Invalid Token" Errors

**Cause:** JWT_SECRET was changed

**Solution:**
- Users must login again
- Don't change JWT_SECRET in production

---

## Grafana Issues

### Grafana Not Showing Logs

**Solutions:**

```bash
# 1. Verify Loki is running
curl http://localhost:3100/ready

# 2. Check Loki logs
docker-compose logs loki

# 3. Test Loki query
curl -G -s "http://localhost:3100/loki/api/v1/query" \
  --data-urlencode 'query={job="siem"}' | jq

# 4. Check Grafana data source
# Login to Grafana → Configuration → Data Sources → Loki
# Click "Test" button

# 5. Restart Grafana
docker-compose restart grafana
```

---

## Network Issues

### Firewall Blocking Connections

**Ubuntu/Debian (UFW):**
```bash
sudo ufw status
sudo ufw allow 443/tcp
sudo ufw allow 3000/tcp
sudo ufw reload
```

**CentOS/RHEL (firewalld):**
```bash
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --permanent --add-port=3000/tcp
sudo firewall-cmd --reload
```

**macOS:**
```
System Preferences → Security & Privacy → Firewall → Firewall Options
Add Docker to allowed applications
```

### Port Already in Use

```bash
# Find process using port
sudo lsof -i :443
sudo lsof -i :4000

# Kill process or change port in docker-compose.yml
```

---

## Performance Issues

### Slow Dashboard Loading

**Solutions:**

```bash
# 1. Check database performance
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "SELECT schemaname, tablename, indexname, idx_scan 
   FROM pg_stat_user_indexes ORDER BY idx_scan;"

# 2. Reduce log retention
LOG_RETENTION_DAYS=30

# 3. Add database indexes (if needed)
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "CREATE INDEX IF NOT EXISTS idx_logs_created_at ON logs(created_at);"

# 4. Increase resources in docker-compose.yml
```

### High CPU Usage

```bash
# 1. Check which container
docker stats

# 2. Reduce scrape interval (Prometheus)
# Edit backend/src/monitoring/prometheus.yml
# scrape_interval: 30s

# 3. Reduce agent count or log volume

# 4. Scale horizontally (multiple backend instances)
```

---

## Alert Issues

### Alerts Not Generating

**Solutions:**

```bash
# 1. Check if logs are being ingested
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "SELECT COUNT(*) FROM logs WHERE created_at > NOW() - INTERVAL '1 hour';"

# 2. Check alert thresholds
docker-compose exec backend printenv | grep ALERT

# 3. Test detection manually
docker-compose exec postgres psql -U siem_admin -d siem_security -c \
  "SELECT * FROM logs WHERE raw LIKE '%Failed password%' LIMIT 10;"

# 4. Check backend logs
docker-compose logs backend | grep -i alert
```

---

## Docker Issues

### "No space left on device"

```bash
# Clean up Docker
docker system prune -a --volumes

# Remove old images
docker image prune -a

# Check disk space
df -h
```

### Container Keeps Restarting

```bash
# 1. Check logs
docker-compose logs --tail=100 <service-name>

# 2. Check resource limits
docker stats

# 3. Check for port conflicts
sudo netstat -tulpn | grep -E '443|4000|3000|5432'
```

---

## Data Recovery

### Lost Data After Restart

**Cause:** Volumes not persisted

**Solution:**

```bash
# Check volumes exist
docker volume ls | grep sentinel

# Backup before restart
bash scripts/backup.sh

# Ensure volumes in docker-compose.yml
```

### Database Corruption

```bash
# 1. Stop services
docker-compose down

# 2. Restore from backup
export DB_NAME=siem_security
export DB_USER=siem_admin
export DB_PASSWORD=your_password
bash scripts/restore.sh backup-name

# 3. Start services
docker-compose up -d

# 4. Verify
curl -k https://localhost/api/health
```

---

## Getting More Help

### Collect Diagnostic Information

```bash
{
  echo "=== System Info ==="
  uname -a
  docker --version
  docker-compose --version
  
  echo -e "\n=== Services Status ==="
  docker-compose ps
  
  echo -e "\n=== Recent Logs ==="
  docker-compose logs --tail=50
  
  echo -e "\n=== Resource Usage ==="
  docker stats --no-stream
  
  echo -e "\n=== Disk Space ==="
  df -h
} > diagnostic-report.txt
```

### Report Issues

1. Search [existing issues](https://github.com/05tanish/sentinel-logs/issues)
2. Create new issue with:
   - Description of problem
   - Steps to reproduce
   - Diagnostic report (redact secrets!)
   - Expected vs actual behavior
3. Ask in [Discussions](https://github.com/05tanish/sentinel-logs/discussions)

---

## Emergency Procedures

### Complete System Reset

```bash
# WARNING: This deletes all data!

# 1. Backup current system
bash scripts/backup.sh

# 2. Stop and remove everything
docker-compose down -v

# 3. Fresh install
cp .env.example .env
# Edit .env with new secrets
docker-compose up --build -d

# 4. Create admin user
docker exec -it sentinel-logs-postgres-1 psql -U siem_admin -d siem_security -c "
INSERT INTO users (username, password, role) 
VALUES ('admin', '\$2a\$10\$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin');"
```

---

## See Also

- [Configuration](Configuration) - Environment variables
- [Backup & Restore](Backup-and-Restore) - Data protection
- [Monitoring](Monitoring) - System health
