## Filter Pipeline

Requests flow through the filter chain in order. Each filter returns a score (0.0 = legitimate, 1.0 = malicious). Scores accumulate, and if the total exceeds `block_score_threshold`, the request is blocked.

```
Request
  |
  v
[IP Filter]       Block known bad IPs, enforce whitelists
  |
  v
[Bot Filter]      Detect scanner/bot User-Agents, header anomalies
  |
  v
[Header Filter]   Check for banned keywords in header names/values
  |
  v
[DNS Filter]      Reverse DNS lookup, check for security vendor hostnames
  |
  v
[Profile Filter]  Validate URI, HTTP verb, headers, metadata, transforms
  |
  v
[Replay Filter]   Reject duplicate requests within time window
  |
  v
ALLOW or BLOCK (based on cumulative score)
```

Hard blocks (score = 1.0) short-circuit immediately. Soft signals (score < threshold) accumulate.

### Filter pipeline per protocol

Not all filters apply to every protocol. HTTP-specific filters (ProfileFilter, HeaderFilter, BotFilter) are skipped for non-HTTP listeners:

| Filter | HTTP/S | DNS | MQTT | WebSocket |
|---|---|---|---|---|
| IP Filter | Yes | Yes | Yes | Yes |
| Bot Filter | Yes | -- | -- | Yes |
| Header Filter | Yes | -- | -- | Yes |
| DNS Filter | Yes | Yes | Yes | Yes |
| Profile Filter | Yes | -- | -- | -- |
| Replay Filter | Yes | Yes | Yes | Yes |

DNS and MQTT listeners use protocol-specific filtering (allowed query types, allowed topics) in addition to IP intelligence.

