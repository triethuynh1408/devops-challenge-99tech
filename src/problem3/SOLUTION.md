# Problem 3: Disk Space Troubleshooting - NGINX Load Balancer

## Executive Summary

A production NGINX load balancer is running at 99% storage capacity on a 64GB disk. Since NGINX is stateless with minimal application data, the issue is almost certainly **operational artifacts**: logs, cache, buffers, or core dumps. This guide provides a methodical troubleshooting approach with three likely root causes and recovery steps for each.

**Time to diagnose:** 5-10 minutes  
**Time to resolve:** 15-30 minutes (depending on root cause)

---

## Troubleshooting Decision Tree

```
                     99% Disk Usage Detected
                              │
                    ┌─────────────────────┐
                    │  Run diagnostic     │
                    │  commands (Phase 1) │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
    ┌─────▼─────┐      ┌──────▼──────┐      ┌─────▼─────┐
    │ /var/log  │      │ /var/lib    │      │ /var/crash│
    │ is huge   │      │ is huge     │      │ is huge   │
    │(Scenario A)│      │(Scenario B) │      │(Scenario C)│
    └─────┬─────┘      └──────┬──────┘      └─────┬─────┘
          │                   │                    │
    [Log File Bloat]    [Cache/Buffer]      [Core Dumps/
                        Overflow             Journal Logs]
```

---

## Phase 1: Immediate Diagnostics

### Step 1: Check Overall Filesystem Usage
```bash
df -h
```
**Output example:**
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        64G   63G  1.0G  99% /
```

**What to look for:** Which partition is near full? Usually `/` (root).

### Step 2: Identify Largest Directories
```bash
sudo du -sh /* | sort -h
```
**Output example:**
```
4.0K    /boot
104M   /etc
256M   /home
512M   /opt
2.0G   /root
18G    /var
32G    /root/.cache
```

**What to look for:** Isolate which top-level directory is consuming most space (usually `/var` for NGINX).

### Step 3: Drill Down into /var
```bash
sudo du -sh /var/* | sort -h
```
**Output example:**
```
4.0K    /var/backups
8.0K    /var/cache
16M     /var/crash
98G     /var/log
```

**What to look for:** Which subdirectory is the culprit?

### Step 4: Inspect NGINX-specific Directories
```bash
sudo du -sh /var/log/nginx/*
sudo du -sh /var/lib/nginx/*
```

---

## Phase 2: Root Cause Analysis & Scenarios

### Scenario A: Log File Bloat (Most Common)

**Diagnosis:** `/var/log/nginx` is 20GB+

**Root Causes:**
1. **Misconfigured logrotate** - Log rotation script not running or disabled
2. **Traffic spike or DDoS attack** - Sudden flood of requests → massive access logs
3. **Application returning errors** - Error logs growing because upstream service is broken

**How to identify:**
```bash
# Check log sizes
sudo ls -lh /var/log/nginx/
sudo wc -l /var/log/nginx/access.log

# Check if logrotate ran recently
sudo cat /var/lib/logrotate/status | grep nginx

# Check for unusual traffic patterns
sudo tail -100 /var/log/nginx/access.log | cut -d' ' -f1 | sort | uniq -c | sort -rn
```

**Impacts:**
- ❌ NGINX cannot write new logs (disk full)
- ❌ Graceful reload fails (new worker processes need to write logs)
- ⚠️ Performance degradation as OS flushes buffers constantly
- ❌ Monitoring/audit trail is lost
- ❌ `apt` and system package updates fail

**Recovery Steps:**

1. **Immediate - Free up space** (choose one):
   ```bash
   # Option A: Truncate current logs (loses history, but fast)
   sudo truncate -s 0 /var/log/nginx/access.log
   sudo truncate -s 0 /var/log/nginx/error.log
   
   # Option B: Compress and archive (preserve history)
   sudo gzip /var/log/nginx/access.log
   sudo gzip /var/log/nginx/error.log
   ```

2. **Check logrotate configuration:**
   ```bash
   cat /etc/logrotate.d/nginx
   ```
   
   Expected output (good config):
   ```
   /var/log/nginx/*.log {
       daily
       missingok
       rotate 14
       compress
       delaycompress
       notifempty
       create 0640 www-data adm
       sharedscripts
   }
   ```

3. **Force logrotate to run immediately:**
   ```bash
   sudo logrotate -vf /etc/logrotate.d/nginx
   ```

4. **If logrotate is disabled, re-enable:**
   ```bash
   sudo systemctl enable logrotate
   sudo systemctl start logrotate
   ```

5. **Verify space was freed:**
   ```bash
   df -h
   ```

---

### Scenario B: Cache/Buffer Overflow

**Diagnosis:** `/var/lib/nginx` or `/var/lib/nginx/proxy` is 20GB+

**Root Causes:**
1. **Large request/response buffering** - Upstream services are slow; NGINX buffering requests to disk
2. **Proxy caching misconfigured** - NGINX caching files without size limits or cleanup
3. **Connection pooling** - Persistent connections holding buffer memory

**How to identify:**
```bash
# Check proxy buffer directory
sudo du -sh /var/lib/nginx/proxy
sudo ls -lR /var/lib/nginx/proxy | head -20

# Check nginx configuration for cache settings
sudo grep -r "proxy_cache_path\|proxy_max_temp_file" /etc/nginx/
sudo grep -r "proxy_buffers\|proxy_buffer_size" /etc/nginx/
```

**Impacts:**
- ⚠️ Slow upload/download performance (disk I/O bottleneck)
- ❌ 500 errors when disk is full (can't create temp files)
- ⚠️ Increased latency due to disk seeks
- ❌ May prevent NGINX reload

**Recovery Steps:**

1. **Immediate - Clear the cache:**
   ```bash
   sudo rm -rf /var/lib/nginx/proxy/*
   sudo rm -rf /var/lib/nginx/cache/*
   ```

2. **Review and adjust nginx.conf:**
   ```bash
   sudo nano /etc/nginx/nginx.conf
   ```
   
   Look for and adjust these settings:
   ```nginx
   # Limit how much temporary data NGINX buffers to disk
   proxy_max_temp_file_size 64m;  # Default is often 1024m; reduce this
   
   # Keep more data in RAM instead of disk
   proxy_buffers 8 16k;           # Increase these values
   proxy_buffer_size 24k;
   
   # If using caching, set size limits
   proxy_cache_path /var/lib/nginx/cache levels=1:2 keys_zone=my_cache:10m 
                    max_size=100m inactive=60m;
   ```

3. **Reload NGINX with new configuration:**
   ```bash
   sudo systemctl reload nginx
   ```

4. **Monitor the cache directory over time:**
   ```bash
   watch -n 5 'du -sh /var/lib/nginx/proxy'
   ```

---

### Scenario C: Core Dumps & Journal Logs

**Diagnosis:** `/var/crash` is 10GB+ or `journalctl` shows unlimited logging

**Root Causes:**
1. **Repeated crashes** - NGINX segfaults creating core dumps (memory images)
2. **Uncapped journald logs** - System journal growing without size limits
3. **Excessive debug logging** - Application logging at DEBUG level to journal

**How to identify:**
```bash
# Check for core dumps
sudo du -sh /var/crash
sudo ls -lh /var/crash/

# Check journald size
sudo journalctl --disk-usage

# Check journald configuration
cat /etc/systemd/journald.conf | grep -E "^[^#]"
```

**Impacts:**
- ❌ Prevents system updates and patches (`apt` operations fail)
- ⚠️ Regular backups cannot complete
- ⚠️ Disk monitoring alerts keep firing
- No direct impact on NGINX serving (it's separate), but affects OS health

**Recovery Steps:**

1. **Remove old core dumps:**
   ```bash
   sudo rm -rf /var/crash/*
   ```

2. **Clean up journald logs:**
   ```bash
   # Free space immediately (removes old logs)
   sudo journalctl --vacuum-size=500M
   
   # Or keep only last N days
   sudo journalctl --vacuum-time=7d
   ```

3. **Prevent future unbounded growth - edit journald.conf:**
   ```bash
   sudo nano /etc/systemd/journald.conf
   ```
   
   Add/uncomment these lines:
   ```
   # Limit journal size to 500MB
   SystemMaxUse=500M
   
   # Limit per-service journal size
   SystemMaxFileSize=100M
   
   # Keep only 7 days of logs
   MaxRetentionSec=7day
   ```

4. **Restart journald:**
   ```bash
   sudo systemctl restart systemd-journald
   ```

5. **Verify changes:**
   ```bash
   sudo journalctl --disk-usage
   df -h
   ```

---

## Phase 3: Impact Analysis

### Impact Matrix

| Scenario | NGINX Service | Configuration Reload | apt/Updates | Logging |
|----------|---------------|----------------------|-------------|---------|
| **A: Log Bloat** | ⚠️ Degraded | ❌ Fails | ❌ Fails | ❌ Lost |
| **B: Cache Overflow** | ⚠️ Slow | ⚠️ May fail | ⚠️ Slow | ✅ OK |
| **C: Dumps/Journal** | ✅ OK | ✅ OK | ❌ Fails | ⚠️ Lost |

**Legend:**
- ✅ OK = No impact
- ⚠️ Degraded = Slow/partial function
- ❌ Fails = Complete failure

---

## Phase 4: Long-Term Prevention

### 1. Monitoring & Early Alerts

**Set CloudWatch/Prometheus alerts:**
```bash
# Alert at 70% (plenty of time to investigate)
if (disk_usage > 70%) { send_warning_alert() }

# Alert at 85% (urgent action required)
if (disk_usage > 85%) { send_critical_alert() }
```

### 2. Automated Cleanup

**Set up a daily cron job** (if logrotate is insufficient):
```bash
# Add to crontab: crontab -e
0 3 * * * sudo find /var/log/nginx -name "*.log.*.gz" -mtime +30 -delete
0 4 * * * sudo journalctl --vacuum-time=7d
0 5 * * * sudo find /var/crash -type f -mtime +7 -delete
```

### 3. Log Externalization

**Send logs to CloudWatch instead of local disk:**

Install CloudWatch Logs agent:
```bash
sudo apt install awslogs
```

Configure `/etc/awslogs/awslogs.conf`:
```ini
[/var/log/nginx/access.log]
log_group_name = /aws/ec2/nginx-lb
log_stream_name = {instance_id}-access
datetime_format = %d/%b/%Y:%H:%M:%S %z
file = /var/log/nginx/access.log
```

Restart agent:
```bash
sudo systemctl restart awslogsd
```

**Benefits:**
- ✅ Local logs can be rotated safely
- ✅ Centralized log search and analysis
- ✅ Automatic retention policies (30 days, 7 days, etc.)
- ✅ Much easier debugging

### 4. Disk Right-Sizing

**Current:** 64GB disk with single 20GB service  
**Recommendation:** If logs are externalized, 64GB is fine. Otherwise, upgrade to:
- Light traffic (500 RPS): 100GB
- Medium traffic (5K RPS): 256GB
- High traffic (50K+ RPS): 512GB or use external logging

### 5. Systemd Service Hardening

Explicitly limit NGINX resource usage in `/etc/systemd/system/nginx.service.d/override.conf`:
```ini
[Service]
PrivateTmp=yes
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=yes

# Limit disk writes (prevents rogue processes filling disk)
IOWriteBandwidthMax=/dev/root 500m
```

---

## Quick Reference: Commands by Scenario

### Scenario A: Log Bloat
```bash
# Diagnose
sudo du -sh /var/log/nginx/*
sudo tail -50 /var/log/nginx/access.log

# Fix
sudo truncate -s 0 /var/log/nginx/access.log
sudo truncate -s 0 /var/log/nginx/error.log
sudo logrotate -vf /etc/logrotate.d/nginx

# Verify
df -h
```

### Scenario B: Cache Overflow
```bash
# Diagnose
sudo du -sh /var/lib/nginx/proxy
sudo grep "proxy_cache_path" /etc/nginx/nginx.conf

# Fix
sudo rm -rf /var/lib/nginx/proxy/*
sudo systemctl reload nginx

# Verify
df -h
du -sh /var/lib/nginx
```

### Scenario C: Dumps/Journal
```bash
# Diagnose
sudo du -sh /var/crash
sudo journalctl --disk-usage

# Fix
sudo rm -rf /var/crash/*
sudo journalctl --vacuum-size=500M
sudo systemctl restart systemd-journald

# Verify
df -h
sudo journalctl --disk-usage
```

---

## Summary

| Phase | Action | Time |
|-------|--------|------|
| **1: Diagnose** | Run `df -h`, `du -sh /var/*` to identify hot spot | 3-5 min |
| **2a: Log Bloat** | Truncate logs, verify logrotate | 5-10 min |
| **2b: Cache Bloat** | Clear /var/lib/nginx/proxy, tune nginx.conf | 5-10 min |
| **2c: Dumps** | Remove dumps, compress journals, set size limits | 5-10 min |
| **3: Prevent** | Set up monitoring alerts at 70% & 85% usage | 15 min |
| **4: Long-term** | Externalize logs to CloudWatch/ELK | 30-60 min |

**Total incident time:** 30-45 minutes (diagnose + fix + verify)
