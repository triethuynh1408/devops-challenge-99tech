# Problem 4 Solution: API Reliability Issues

## Summary

The API was unreliable and sometimes inaccessible due to multiple critical configuration and code issues. All issues have been identified and fixed.

---

## Problems Found

### 1. **CRITICAL: Port Mismatch Between Nginx and API**

- **Issue**: Nginx was configured to proxy requests to `http://api:3001`, but the API was listening on port `3000`
- **Impact**: All API requests from the proxy would fail with connection refused errors, making the API completely inaccessible
- **Diagnosis**: Comparing `nginx/conf.d/default.conf` with `api/src/index.js` revealed the inconsistency
- **Root Cause**: Configuration mismatch during deployment

### 2. **Missing Health Checks**

- **Issue**: Docker Compose had no health checks configured for any service
- **Impact**:
  - Unhealthy containers (crashed, unresponsive) appeared as healthy
  - Services could be marked as ready before they were actually accepting connections
  - Nginx could route to a non-functional API container
- **Diagnosis**: Reviewing `docker-compose.yml` showed no `healthcheck` directives
- **Root Cause**: Incomplete Docker Compose configuration

### 3. **Unreliable Database Connections**

- **Issue**:
  - No connection pooling configured (unlimited connection attempts)
  - PostgreSQL already limited to 20 max connections, easily exhausted
  - No retry logic or timeout handling
- **Impact**:
  - Connection pool exhaustion after moderate traffic
  - Slow/failed requests due to connection timeouts
  - No graceful degradation
- **Diagnosis**: Examined `api/src/index.js` Pool configuration and compared with PostgreSQL settings in `docker-compose.yml`
- **Root Cause**: Missing pool configuration and insufficient database max_connections limit

### 4. **Missing Dependency Readiness Checks**

- **Issue**: Services depended on each other but never verified they were ready
- **Impact**:
  - API could start before PostgreSQL/Redis were accepting connections
  - Race conditions on first deployment
  - Sporadic connection failures on startup
- **Diagnosis**: Reviewed `docker-compose.yml` `depends_on` section - it only specified service names, not conditions
- **Root Cause**: Basic service dependencies without health check conditions

### 5. **No Graceful Shutdown**

- **Issue**: API had no SIGTERM handler for graceful shutdown
- **Impact**:
  - Active connections abruptly closed during container shutdown
  - Data loss potential
  - Dirty container exits
- **Diagnosis**: Missing signal handlers in `api/src/index.js`
- **Root Cause**: Incomplete error handling and lifecycle management

### 6. **Insufficient Redis Error Handling**

- **Issue**: No retry strategy or timeout configuration for Redis client
- **Impact**: Temporary Redis issues (restarts, network blips) would crash the API
- **Diagnosis**: Redis client initialization lacked resilience parameters
- **Root Cause**: Missing configuration for connection resilience

### 7. **Incorrect Content-Type for Root Endpoint**

- **Issue**: Nginx root endpoint (/) was missing `default_type text/plain` directive
- **Impact**: Browsers received `Content-Type: application/octet-stream`, causing automatic file downloads with `.dms` extension instead of displaying text response
- **Diagnosis**: Checked HTTP response headers with curl and found incorrect content type
- **Root Cause**: Missing `default_type` configuration in nginx location block

---

## Fixes Applied

### 1. **Fixed Port Mismatch**

```nginx
# Before:
proxy_pass http://api:3001;

# After:
proxy_pass http://api:3000;
```

Also added proxy timeouts for better error handling.

### 2. **Added Health Checks to All Services**

**Nginx**: Checks if `/api/status` endpoint responds
**API**: Checks if `/status` endpoint responds
**PostgreSQL**: Uses `pg_isready` utility
**Redis**: Uses `redis-cli ping` command

Each health check:

- Runs every 10 seconds
- Has 5-second timeout
- Requires 3-5 successful checks before marked as healthy

### 3. **Configured Connection Pooling**

```javascript
const pool = new Pool({
  max: 10,              // Max 10 connections per pool
  idleTimeoutMillis: 30000,      // Close idle connections after 30s
  connectionTimeoutMillis: 5000,  // Timeout after 5s
});
```

Also increased PostgreSQL `max_connections` from 20 to 30 to accommodate pool usage.

### 4. **Added Service Readiness Conditions**

```yaml
depends_on:
  postgres:
    condition: service_healthy
  redis:
    condition: service_healthy
```

With `condition: service_healthy`, services only start when dependencies are actually ready.

### 5. **Added Graceful Shutdown Handler**

```javascript
process.on('SIGTERM', async () => {
  console.log('SIGTERM received, closing...');
  await pool.end();
  redis.disconnect();
  process.exit(0);
});
```

Ensures all connections are properly closed before exit.

### 6. **Enhanced Redis Resilience**

```javascript
const redis = new Redis({
  retryStrategy: (times) => Math.min(times * 50, 2000),
  maxRetriesPerRequest: 3,
});
```

Configures automatic retry with exponential backoff.

### 7. **Added API Auto-Restart**

```yaml
api:
  restart: on-failure
```

Container automatically restarts if it exits unexpectedly.

### 8. **Improved Proxy Configuration**

Added timeouts to nginx proxy:

```nginx
proxy_connect_timeout 30s;
proxy_send_timeout 30s;
proxy_read_timeout 30s;
```

### 9. **Fixed Content-Type for Text Response**

Added `default_type` directive to nginx root location:

```nginx
location = / {
    default_type text/plain;
    return 200 "Welcome to the platform\n";
}
```

This ensures the response is served as plain text instead of binary, preventing unwanted file downloads.

---

## Testing the Fix

To verify the fixes work:

```bash
cd devops-challenge/src/problem4
docker compose up --build
```

Expected behavior:

1. All services start and show healthy status
2. API is immediately accessible at http://localhost:8080/status
3. Health checks pass every 10 seconds
4. Requests complete successfully

---

## Monitoring & Alerts to Add

### 1. **Health Check Failures**

- Alert when any service health check fails
- Action: Trigger container restart or escalate

### 2. **Connection Pool Exhaustion**

- Monitor PostgreSQL connection count
- Alert at 80% of max connections
- Action: Investigate slow queries, increase pool size if needed

### 3. **Response Time Degradation**

- Track API response times
- Alert if p95 latency exceeds threshold (e.g., 1000ms)
- Action: Scale API or optimize slow queries

### 4. **Redis Memory Usage**

- Monitor Redis memory consumption
- Alert if exceeding 80% of allocated memory
- Action: Increase allocation or clear old data

### 5. **Error Rate Monitoring**

- Track percentage of 5xx errors
- Alert if error rate exceeds 1%
- Action: Check logs, restart container if critical

### 6. **Container Restart Frequency**

- Monitor API container restart count
- Alert if >3 restarts in 5 minutes
- Action: Investigate root cause before auto-restart overcycles

### Recommended Stack:

- **Prometheus** for metrics collection
- **Grafana** for visualization
- **AlertManager** for alerting
- **ELK Stack** or **Loki** for centralized logging

---

## Production Prevention Strategies

### 1. **CI/CD Pipeline Validation**

- Automated tests checking port consistency between services
- Linting checks for Docker Compose syntax
- Integration tests running against docker-compose setup before deployment

### 2. **Infrastructure as Code**

- Use configuration management (Terraform, Helm) instead of manual docker-compose
- Version control all configurations
- Require peer review for all infra changes

### 3. **Comprehensive Testing**

- Unit tests for API code
- Integration tests with real PostgreSQL/Redis
- Load tests to find bottlenecks and proper pool sizing
- Health check tests as part of CI/CD

### 4. **Logging & Observability**

- Structured logging (JSON format) for all services
- Centralized log aggregation from day 1
- Distributed tracing (OpenTelemetry) for request tracking
- Request ID propagation through the stack

### 5. **Resource Limits**

- Set CPU and memory limits in docker-compose
- Monitor resource usage continuously
- Capacity plan based on metrics

### 6. **Documentation**

- Document all service dependencies and ports
- Create runbooks for common issues
- Document service startup order and timing requirements

### 7. **Staging Environment**

- Mirror production exactly in staging
- Run all deployments and tests in staging first
- Monitor staging as closely as production

### 8. **Configuration Management**

- Use environment variables for all configuration
- Never hardcode ports, hosts, or passwords
- Implement proper secrets management (not in env files in production)

### 9. **API Versioning & Backwards Compatibility**

- Version API endpoints
- Support multiple versions simultaneously
- Allow gradual migration of clients

### 10. **Database Migrations**

- Implement automated migration verification
- Test migrations in staging before production
- Plan for database schema changes

---

## Summary of Changes

| Component      | Issue                      | Fix                                                            |
| -------------- | -------------------------- | -------------------------------------------------------------- |
| nginx          | Port 3001 → 3000 mismatch | Changed proxy_pass to correct port                             |
| docker-compose | No health checks           | Added health checks for all services                           |
| docker-compose | No readiness conditions    | Added `condition: service_healthy`                           |
| api/index.js   | No connection pooling      | Set max: 10, idle/connect timeouts                             |
| api/index.js   | No graceful shutdown       | Added SIGTERM handler                                          |
| api/index.js   | No Redis resilience        | Added retry strategy                                           |
| postgres       | Low max_connections        | Increased from 20 to 30                                        |
| docker-compose | No auto-restart            | Added `restart: on-failure`                                  |
| nginx          | No proxy timeouts          | Added 30s timeouts                                             |
| nginx          | Incorrect Content-Type     | Added `default_type text/plain` to root location             |
| nginx          | `/status` not proxied    | Added `/status` location proxy to `http://api:3000/status` |

All fixes address the root causes of the unreliability and will significantly improve system stability.

## Verification & Final State

Commands used to verify the system (run from `src/problem4`):

```bash
docker compose up --build -d
curl -i http://localhost:8080/            # should return text/plain Welcome message
curl -i http://localhost:8080/status      # proxied to API -> {"status":"ok"}
curl -s  http://localhost:8080/api/users  # API endpoint -> JSON
docker ps --format "table {{.Names}}\t{{.Status}}"  # all services healthy
```

Final runtime state observed:

- `postgres`: healthy
- `redis`: healthy
- `api`: healthy and serving `/status` and `/api/users`
- `nginx`: healthy, proxies `/api/` and `/status`, and serves root as `text/plain`

Notes:

- The `/status` route was intentionally proxied to keep health checks and external checks working at `http://localhost:8080/status`.
- Nginx root now returns `Content-Type: text/plain` to prevent browsers downloading a `.dms` file.
