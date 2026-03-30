## Rule Ingestion

Import IP blocklists and User-Agent patterns from existing server configuration files. Drop rule files into the `rules/` directory, ingest them into a blocklist, and the proxy loads it on startup.

### Workflow

```bash
# 1. Place rule files in the rules/ directory
cp /path/to/.htaccess rules/
cp /path/to/robots.txt rules/

# 2. Ingest and generate a blocklist
infraguard ingest rules/.htaccess --format blocklist -o rules/banned_ips.txt

# 3. Restart the proxy to load the new rules
docker compose restart proxy
```

The `rules/` directory is mounted into Docker containers at `/app/rules/` (read-only). The config references the generated blocklist via `intel.banned_ip_file`. If the file doesn't exist yet, the proxy starts normally with just the built-in security vendor ranges.

### Commands

```bash
# Parse .htaccess deny rules, expr -R CIDRs, RewriteCond UA patterns
infraguard ingest rules/.htaccess

# Parse robots.txt bot names and disallowed paths
infraguard ingest rules/robots.txt

# Combine multiple files
infraguard ingest rules/.htaccess rules/robots.txt

# Output as a blocklist file (loaded by the proxy via intel.banned_ip_file)
infraguard ingest rules/.htaccess --format blocklist -o rules/banned_ips.txt

# Output as JSON for programmatic use
infraguard ingest rules/.htaccess rules/robots.txt --format json
```

### Supported `.htaccess` directives

- `Deny from` / `Allow from` -- IP/CIDR extraction
- `Require ip` / `Require not ip` -- IP whitelist/blacklist
- `RewriteCond expr "-R 'CIDR'"` -- Apache 2.4+ expression-based IP range matching
- `RewriteCond %{HTTP_USER_AGENT}` -- User-Agent pattern extraction (splits alternation groups)
- `SetEnvIfNoCase User-Agent` -- User-Agent pattern extraction

### Supported `robots.txt` directives

- `User-agent:` (non-wildcard) -- bot name extraction
- `Disallow:` -- blocked path extraction

