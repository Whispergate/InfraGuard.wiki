## Configuration

InfraGuard uses YAML configuration with environment variable support (`${ENV_VAR}` syntax).

### Minimal example

```yaml
listeners:
  - bind: "0.0.0.0"
    port: 443
    tls:
      cert: "${INFRAGUARD_TLS_CERT}"
      key: "${INFRAGUARD_TLS_KEY}"
    domains:
      - "cdn.example.com"

domains:
  cdn.example.com:
    upstream: "https://10.0.0.5:8443"
    profile_path: "examples/jquery-c2.3.14.profile"
    profile_type: "cobalt_strike"
    whitelist_cidrs:
      - "192.168.1.0/24"
    drop_action:
      type: "redirect"
      target: "https://jquery.com"
```

### Full configuration reference

```yaml
# ── Listeners ─────────────────────────────────────────────────────────
# Each listener binds a port for one protocol. Multiple listeners run
# simultaneously in the same process, sharing IP intelligence and tracking.
listeners:
  # HTTPS listener for C2 beacon traffic
  - protocol: "https"                        # https | http | dns | mqtt | wss | ws
    bind: "0.0.0.0"
    port: 443
    tls:
      cert: "/path/to/fullchain.pem"
      key: "/path/to/privkey.pem"
    domains:
      - "cdn.example.com"
      - "static.example.com"

  # HTTP listener (no TLS)
  - protocol: "http"
    bind: "0.0.0.0"
    port: 80
    domains:
      - "cdn.example.com"

  # DNS listener for DNS-based C2 (requires: pip install infraguard[dns-listener])
  - protocol: "dns"
    bind: "0.0.0.0"
    port: 53
    domains:
      - "dns.example.com"
    options:
      upstream: "8.8.8.8:53"                # Forward allowed queries here
      allowed_types: ["A", "AAAA", "TXT"]   # Block other query types

  # MQTT listener for MQTT-based C2 (requires: pip install infraguard[mqtt-listener])
  - protocol: "mqtt"
    bind: "0.0.0.0"
    port: 1883
    options:
      upstream: "mqtt://10.0.0.5:1883"      # Upstream MQTT broker
      allowed_topics: ["sensors/#", "data/#"]

  # WebSocket listener for WS-based C2
  - protocol: "wss"
    bind: "0.0.0.0"
    port: 8443
    tls:
      cert: "/path/to/fullchain.pem"
      key: "/path/to/privkey.pem"
    domains:
      - "ws.example.com"
    options:
      upstream: "wss://10.0.0.5:9443"       # Upstream WebSocket server
      path: "/ws"                            # WebSocket endpoint path

# ── Domains ───────────────────────────────────────────────────────────
# Each domain has its own C2 profile, upstream, and filtering rules.
domains:
  cdn.example.com:
    upstream: "https://10.0.0.5:8443"          # C2 teamserver address
    profile_path: "profiles/jquery-c2.profile"  # Path to C2 profile
    profile_type: "cobalt_strike"               # cobalt_strike | mythic
    whitelist_cidrs:                             # Only these IPs allowed (if set)
      - "192.168.1.0/24"
      - "10.0.0.0/8"
    decoy_dir: "decoys/jquery/"                 # Static files served to blocked requests
    drop_action:
      type: "redirect"                          # redirect | reset | proxy | tarpit
      target: "https://jquery.com"              # Redirect URL or proxy target
    rules: []                                   # Additional rule references

  static.example.com:
    upstream: "https://10.0.0.5:8443"
    profile_path: "profiles/mythic-http.json"
    profile_type: "mythic"
    drop_action:
      type: "proxy"
      target: "https://example.com"

# ── IP Intelligence ───────────────────────────────────────────────────
intel:
  geoip_db: "/usr/share/GeoIP/GeoLite2-City.mmdb"  # MaxMind DB path
  blocked_countries: ["CN", "RU", "KP"]
  blocked_asns: [14061, 16276]                       # e.g. DigitalOcean, OVH
  auto_block_scanners: true                          # Block known security vendor IPs
  dynamic_whitelist_threshold: 3                     # Auto-whitelist after N valid requests
  banned_ip_file: "data/banned_ips.txt"              # Additional CIDR blocklist file
  banned_words_file: "data/banned_words.txt"         # Header keyword blocklist file
  feeds:
    enabled: true                                    # Auto-update from threat intel feeds
    refresh_interval_hours: 6                        # How often to refresh
    cache_dir: ".infraguard/feeds"                   # Disk cache for fetched feeds
    urls: []                                         # Empty = use built-in defaults

# ── Filter Pipeline ───────────────────────────────────────────────────
pipeline:
  block_score_threshold: 0.7    # Cumulative score above this = blocked
  enable_ip_filter: true        # IP whitelist/blacklist checks
  enable_bot_filter: true       # User-Agent bot/scanner detection
  enable_header_filter: true    # Banned keywords in HTTP headers
  enable_geo_filter: true       # GeoIP-based filtering
  enable_dns_filter: true       # Reverse DNS hostname checks
  enable_replay_filter: true    # Anti-replay (duplicate request rejection)
  enable_profile_filter: true   # C2 profile conformance validation

# ── Tracking ──────────────────────────────────────────────────────────
tracking:
  db_path: "infraguard.db"      # SQLite database path
  retention_days: 30            # How long to keep request logs

# ── Dashboard API ─────────────────────────────────────────────────────
api:
  bind: "127.0.0.1"
  port: 8080
  auth_token: "${INFRAGUARD_API_TOKEN}"              # Bearer token (env var recommended)
  health_path: "/health"                             # Customize to avoid fingerprinting

# ── Logging ───────────────────────────────────────────────────────────
logging:
  level: "INFO"                 # DEBUG | INFO | WARNING | ERROR
  format: "json"                # json | console

# ── Plugins ───────────────────────────────────────────────────────────
plugins:
  - "infraguard.plugins.builtin.example"
```

### Drop actions

| Action | Behavior |
|---|---|
| `redirect` | HTTP 302 redirect to the target URL |
| `reset` | Immediately close the TCP connection (HTTP 444) |
| `proxy` | Fetch and serve content from the target URL (look like a real site) |
| `tarpit` | Slow-drip response to waste scanner/bot time |

### Profile types

| Type | File format | Description |
|---|---|---|
| `cobalt_strike` | `.profile` | Cobalt Strike malleable C2 profile DSL |
| `mythic` | `.json` | Mythic HTTPX profile JSON |

Profile type is auto-detected from the file extension. Use `--type` to override.

### TLS Certificate Resolution

InfraGuard resolves TLS certificates in this order:

1. **Configured paths** -- if `tls.cert` and `tls.key` exist on disk, use them
2. **Let's Encrypt** -- if running via Docker with `INFRAGUARD_LETSENCRYPT=true`, certbot places certs at the configured paths
3. **Self-signed fallback** -- if neither exists, a self-signed certificate is auto-generated for the domain and saved to `.infraguard/tls/`

Self-signed certs include SANs for the domain, its wildcard, `localhost`, and `127.0.0.1`.

### Threat Intel Feeds

When `intel.feeds.enabled` is `true`, InfraGuard periodically fetches IP blocklists from public threat intelligence sources and merges them into the blocklist. Fetched data is cached to disk so it survives restarts.

Built-in feed sources (used when `urls` is empty):
- Feodo Tracker (Dridex, Emotet, TrickBot C2s)
- Emerging Threats compromised IPs
- CI Army bad IPs
- Spamhaus DROP (Don't Route Or Peer)
- Binary Defense IP banlist

Add custom feeds by providing URLs that serve plain-text IP/CIDR lists (one per line):

```yaml
intel:
  feeds:
    urls:
      - "https://example.com/custom-blocklist.txt"
      - "https://example.com/another-feed.txt"
```

### Configurable Health Endpoint

By default, the proxy exposes a health check at `/health`. Change this to avoid fingerprinting:

```yaml
api:
  health_path: "/${INFRAGUARD_HEALTH_PATH}"
```

```bash
# .env
INFRAGUARD_HEALTH_PATH=api/v1/status
```
