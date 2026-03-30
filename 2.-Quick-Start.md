## Quick Start

### 1. Set up environment

```bash
cp .env.example .env
```

Edit `.env` with your domain, teamserver address, and API token:

```bash
INFRAGUARD_DOMAIN=cdn.example.com
INFRAGUARD_DOMAIN_EMAIL=operator@example.com
INFRAGUARD_CS_UPSTREAM=https://10.0.0.5:8443
INFRAGUARD_API_TOKEN=your-secret-token
```

### 2. Generate a starter configuration

```bash
infraguard init -o config.yaml
```

This creates a `config.yaml` with annotated defaults. Environment variables like `${INFRAGUARD_API_TOKEN}` are resolved from your `.env` file automatically.

### 3. Parse and inspect your C2 profile

```bash
# Cobalt Strike malleable profile
infraguard profile parse examples/jquery-c2.3.14.profile

# Mythic HTTPX profile (JSON)
infraguard profile parse examples/mythic-httpx.json

# Output as JSON
infraguard profile parse examples/jquery-c2.3.14.profile --format json

# Convert CS profile to InfraGuard JSON format
infraguard profile convert examples/jquery-c2.3.14.profile -o profiles/jquery.json
```

### 4. Start the redirector proxy

```bash
infraguard run -c config.yaml
```

InfraGuard will:
- Load each domain's C2 profile
- Build the filter pipeline (IP, bot, header, DNS, profile conformance, replay detection)
- Connect to the tracking database and start recording events
- Auto-generate a self-signed TLS certificate if the configured cert paths don't exist
- Start the ASGI reverse proxy on the configured listener

### 5. Start the web dashboard (optional)

```bash
infraguard dashboard -c config.yaml
```

Open `http://127.0.0.1:8080` in your browser. Pass `?token=YOUR_TOKEN` if auth is configured. The dashboard shows live stats, request logs, domain breakdowns, and top blocked IPs.

### 6. Launch the terminal UI (optional)

```bash
# With login screen
infraguard tui

# Auto-connect to a dashboard
infraguard tui --url http://127.0.0.1:8080 --token your-secret-token

# Read connection details from config
infraguard tui -c config.yaml
```

The TUI shows a login screen where you enter the dashboard URL and API token. If `--url` and `--token` are provided (or read from config), it skips login and connects directly.

### 7. Import existing server rules (optional)

Place `.htaccess` or `robots.txt` files in the `rules/` directory, then ingest them:

```bash
# Ingest .htaccess into a blocklist (loaded by the proxy on startup)
infraguard ingest rules/.htaccess --format blocklist -o rules/banned_ips.txt

# Ingest robots.txt bot names
infraguard ingest rules/robots.txt

# Ingest multiple files
infraguard ingest rules/.htaccess rules/robots.txt --format json

# Restart proxy to load the new rules
docker compose restart proxy
```

The generated `rules/banned_ips.txt` is mounted into Docker at `/app/rules/` and loaded via `intel.banned_ip_file`.

### 8. Generate web server configs (optional)

```bash
# Basic generation from config
infraguard generate nginx -c config.yaml -o nginx.conf

# With operator overrides
infraguard generate nginx -c config.yaml \
  --listen-port 8443 \
  --redirect-url "https://decoy.example.com" \
  --alias "cdn.example.com:static.example.com" \
  --header "X-Frame-Options:DENY" \
  --header "X-Content-Type-Options:nosniff"

# Other backends
infraguard generate caddy -c config.yaml -o Caddyfile
infraguard generate apache -c config.yaml -o vhost.conf
```

Generated configs include TLS paths, IP allow/deny blocks from whitelists, User-Agent validation, header checks, and proxy rules -- all derived from your C2 profile and InfraGuard config.

## Environment Variables

InfraGuard auto-loads a `.env` file from the config file's directory or the current working directory. Copy `.env.example` to `.env` and fill in your values.

The `${VAR}` syntax works everywhere in `config.yaml` -- including dictionary keys, list values, and nested strings. Real environment variables take precedence over `.env` file values.

| Variable | Purpose | Example |
|---|---|---|
| `INFRAGUARD_DOMAIN` | Primary redirector domain | `cdn.example.com` |
| `INFRAGUARD_DOMAIN_EMAIL` | Email for Let's Encrypt registration | `operator@example.com` |
| `INFRAGUARD_LETSENCRYPT` | Enable auto-cert via certbot | `true` / `false` |
| `INFRAGUARD_TLS_CERT` | Path to TLS certificate | `/app/certs/live/.../fullchain.pem` |
| `INFRAGUARD_TLS_KEY` | Path to TLS private key | `/app/certs/live/.../privkey.pem` |
| `INFRAGUARD_API_TOKEN` | Dashboard API bearer token | `your-secret-token` |
| `INFRAGUARD_CS_UPSTREAM` | Cobalt Strike teamserver address | `https://10.0.0.5:8443` |
| `INFRAGUARD_MYTHIC_UPSTREAM` | Mythic teamserver address | `https://10.0.0.6:443` |
| `INFRAGUARD_GEOIP_DB` | Path to MaxMind GeoLite2 database | `/usr/share/GeoIP/GeoLite2-City.mmdb` |
| `INFRAGUARD_BANNED_IP_FILE` | Path to ingested IP blocklist | `/app/rules/banned_ips.txt` |
| `INFRAGUARD_HEALTH_PATH` | Custom health endpoint path (OPSEC) | `status`, `api/ping`, `.well-known/health` |
| `INFRAGUARD_LOG_LEVEL` | Log level | `DEBUG` / `INFO` / `WARNING` |

