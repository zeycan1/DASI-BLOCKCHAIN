# DASI Validator - Expanded Network Launch Update

This document summarizes the changes and setup steps carried out following
the "expanded network" launch email from DASI Labs. For the initial setup,
see DASI_Validator_Kurulum_Rehberi.md (installation guide).

## Change Summary (Date: July 27, 2026)

- A fresh genesis reset was performed, and a new binary was released
- A launch announcement was sent to 15 validators via `dev@dasi.network`
- Verified via Telegram group + official X account

## 1. Binary Update

```bash
curl -L -o dasi-node-linux-amd64-new [ENTER BINARY LINK FROM EMAIL]
curl -L -o dasi-node-linux-amd64-new.sha256 [ENTER CHECKSUM LINK FROM EMAIL]

# SHA256 checksum verification is mandatory, do not skip
HASH1=$(sha256sum dasi-node-linux-amd64-new | awk '{print $1}')
HASH2=$(awk '{print $1}' dasi-node-linux-amd64-new.sha256)
[ "$HASH1" = "$HASH2" ] && echo "✅ MATCH" || echo "❌ MISMATCH"

sudo systemctl stop dasi-node
chmod +x dasi-node-linux-amd64-new
sudo mv dasi-node-linux-amd64-new /usr/local/bin/dasi-node
dasi-node --version
```

## 2. config.toml Update

The `validator_key` path was kept unchanged (`/etc/dasi/keys/validator_key.bin`).
`validators_path` is now active (uncommented).
`sync_peer_rpc_urls` and `boot_nodes` were updated with the real peer information:

- 209.97.182.66
- 161.35.42.0
- 143.110.162.241

`max_message_bytes`: updated from 10485760 → 157286400.

```bash
sudo tee /opt/dasi/data/config.toml > /dev/null << 'EOF'
chain_id = 42
data_dir = "/opt/dasi/data"
log_level = "info"
is_validator = true
validator_key = "/etc/dasi/keys/validator_key.bin"
validators_path = "/opt/dasi/data/validators.toml"
sync_peer_rpc_urls = ["http://209.97.182.66:9933", "http://161.35.42.0:9933", "http://143.110.162.241:9933"]

[network]
listen_addr = "/ip4/0.0.0.0/udp/30303/quic-v1"
boot_nodes = [
  "/ip4/209.97.182.66/udp/30303/quic-v1/p2p/12D3KooWBWxSGXfurLrQbFiNcgfri83XoEYXW2PznbLTg99Zrzjs",
  "/ip4/161.35.42.0/udp/30303/quic-v1/p2p/12D3KooWRwr35xreNiFhnDx59mt68pGSiziyRXB2epK1sV8F6y98",
  "/ip4/143.110.162.241/udp/30303/quic-v1/p2p/12D3KooWLLQRHDMsEcNk5j6zqHojJ5ZVFCrcUb6NCT3nXzL8xT5e"
]
max_message_bytes = 157286400
ban_duration_secs = 3600
min_peer_score = -100
node_key_path = "/opt/dasi/data/node_key"

[rpc]
listen_addr = "0.0.0.0:9933"
ws_enabled = true
cors_origins = []

[pool]
max_transactions = 100000
min_gas_price = 952380952
max_future_nonces = 20000
EOF
```

## 3. validators.toml

```bash
curl -L -o /tmp/validators.toml [ENTER VALIDATORS.TOML LINK FROM EMAIL]
cat /tmp/validators.toml

sudo cp /tmp/validators.toml /opt/dasi/data/validators.toml
sudo chown dasi:dasi /opt/dasi/data/validators.toml
sudo chmod 644 /opt/dasi/data/validators.toml
```

## 4. Restart the Service

```bash
sudo chown -R dasi:dasi /opt/dasi
sudo systemctl daemon-reload
sudo systemctl restart dasi-node
sudo systemctl status dasi-node --no-pager
```

## 5. Verification

Logs:

```bash
journalctl -u dasi-node -f
```

RPC status check:

```bash
curl -s -X POST http://localhost:9933/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"dasi_getNodeStatus","params":{},"id":1}'
```

Expected fields and meaning:

| Field | Description |
|---|---|
| `head_height` | The most recent, not-yet-finalized tip of the chain |
| `justified_height` | Point that has received enough validator votes, likely final |
| `finalized_height` | Irreversible, finalized point |
| `peer_count` | Number of connected peers |

In a healthy sync, `head_height` should keep increasing, `justified_height`
should follow it, and `peer_count` should remain stable (around 3). Since
the network hasn't reached its full validator set yet, block production
and finality may be slower at first — this is expected.

## Troubleshooting

| Issue | Fix |
|---|---|
| `justified_height`/`finalized_height` not advancing | Wait for the network to reach its full validator set, this is normal |
| `peer_count` dropping / at 0 | Check firewall (30303/udp) and peer URLs |
| Node starts with old state | Usually not an issue; sync mechanism self-corrects based on peer's head |

## ⚠️ Security Note

- The `validator_key.bin` file must NEVER be added to this repository.
- Download links from the email may be validator-specific, so they are
  not shared in this file — always retrieve them from your own inbox.
- Verify any new email/links through an independent channel (Telegram
  group, official X account, etc.) before applying them.
