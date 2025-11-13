# NDJSON Generator Documentation

## Overview

The `gen_ndjson.py` script generates realistic synthetic security event data in NDJSON format. It creates intelligent event records by pairing specific event types with appropriate applications to simulate realistic security scenarios.

## How It Works

The generator creates realistic data by:
- **Smart App-Event Pairing**: SSH apps generate SSH login/exec events, HTTP apps create web traffic with status codes, firewalls produce network security events
- **User Reuse**: 70% chance to reuse existing users from a pool, simulating realistic user behavior patterns  
- **Contextual Event Types**: Each app type has preferred event categories (e.g., DB apps focus on queries/auth, IDS apps generate alerts)
- **Attack Simulation**: Includes realistic attack patterns like SQL injection, port scans, brute force attempts with appropriate failure reasons

## Usage

### Basic Commands

```bash
# Generate 100 random records to stdout
python gen_ndjson.py

# Generate 200 records and save to file
python gen_ndjson.py 200 --out sample.ndjson

# Generate 50 records for specific apps
python gen_ndjson.py 50 --apps "SSH-Daemon,HTTP-App"

# Generate separate files per app (50 records each)
python gen_ndjson.py 50 --apps "Firewall,IDS" --mode separate --out-dir ./datasets
```

### Available Applications

- `SSH-Daemon` - SSH login/exec/file operations
- `HTTP-App` - Web requests with status codes, auth, attacks
- `SFTP-Service` - Secure file transfers
- `DB-Proxy` - Database queries, auth, admin operations  
- `FTP-Service` - File transfer protocol events
- `DNS-Server` - DNS queries and responses
- `Mail-Server` - SMTP/email events including phishing
- `NTP-Server` - Network time protocol events
- `Firewall` - Network traffic filtering, scans, DDoS
- `IDS` - Intrusion detection alerts and security events
- `Server-Events` - System operations, service management
- `System-Logs` - Host-level logs, resource alerts
- `Alerts` - Dedicated security alert records

### Options

- `--apps APP1,APP2` - Filter to specific apps (case-insensitive)
- `--mode combined|separate` - Single file or per-app files  
- `--out FILE` - Output file for combined mode
- `--out-dir DIR` - Output directory for separate mode
- `--seed N` - Set RNG seed for reproducible output

## Example Output Format

```json
{
  "id": "evt-0001",
  "app": "HTTP-App", 
  "evt_type": "http.post",
  "message": "POST /api/v1/auth",
  "timestamp": "2025-01-15T14:30:25+00:00",
  "src_ip": "192.168.1.100",
  "dest_ip": "10.0.1.50", 
  "user": "secure-wolf-42@sentinelhive.com",
  "severity": "none",
  "src_port": 45123,
  "dest_port": 443,
  "status": "success",
  "host": "web-15",
  "http_status_code": 200,
  "httpMethod": "POST",
  "path": "/api/v1/auth"
}
```

### Firewall Event Example
```json
{
  "id": "evt-0042",
  "app": "Firewall",
  "evt_type": "tcp.scan", 
  "message": "Port scan detected from 203.45.67.89",
  "timestamp": "2025-01-15T14:31:12+00:00",
  "src_ip": "203.45.67.89",
  "dest_ip": "10.0.1.100",
  "user": "network-hawk-91@sentinelhive.com",
  "severity": "high",
  "src_port": 54321,
  "dest_port": 22,
  "status": "fail", 
  "host": "fw-8"
}
```

### Alert Event Example  
```json
{
  "id": "evt-0123",
  "app": "Alerts",
  "evt_type": "alert.security",
  "message": "Multiple failed logins observed from single IP", 
  "timestamp": "2025-01-15T14:32:05+00:00",
  "src_ip": "10.0.1.25",
  "dest_ip": "10.0.1.50",
  "user": "admin-user-07@sentinelhive.com",
  "severity": "critical",
  "src_port": 0,
  "dest_port": 0,
  "status": "info",
  "host": "ids-3",
  "type": "alert",
  "title": "Suspicious login activity", 
  "source": "ids",
  "tags": ["security", "auth"]
}
```