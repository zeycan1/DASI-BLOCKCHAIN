# DASI Validator Setup Guide (Contabo VPS)

After connecting to a fresh server via SSH, run the blocks below in sequence.

---

## 1. Server Hardening (First login, one-time)

```bash
apt update && apt upgrade -y
apt install -y fail2ban ufw curl
systemctl enable --now fail2ban
systemctl status fail2ban --no-pager
```

The last line should show `active (running)`.

**Password:** Set a strong password via Contabo panel or `passwd` that you don't use elsewhere.

**Firewall:**

```bash
ufw allow 22/tcp
ufw allow 30303/udp
ufw --force enable
ufw status
```

- `22/tcp`: SSH access
- `30303/udp`: DASI's libp2p peer-to-peer port
- We're not opening `9933` (RPC) externally — it's not required for network synchronization, only if you want to accept RPC queries from outside

---

## 2. Download and Verify dasi-node Binary

Use the private distribution link provided by DASI. You'll find the binary download link and checksum in your onboarding email.

```bash
cd ~
# Paste the link from DASI's email here
curl -L -o dasi-node-linux-amd64 [DASI_PRIVATE_DOWNLOAD_LINK]
curl -L -o dasi-node-linux-amd64.sha256 [DASI_CHECKSUM_LINK]
```

**Hash verification (don't skip this step):**

```bash
HASH1=$(sha256sum dasi-node-linux-amd64 | awk '{print $1}')
HASH2=$(awk '{print $1}' dasi-node-linux-amd64.sha256)
echo "Downloaded : $HASH1"
echo "Published  : $HASH2"
if [ "$HASH1" = "$HASH2" ]; then
  echo "✅ MATCH - proceed"
else
  echo "❌ MISMATCH - DO NOT PROCEED"
  exit 1
fi
```

If it matches, continue:

```bash
chmod +x dasi-node-linux-amd64
sudo mv dasi-node-linux-amd64 /usr/local/bin/dasi-node
dasi-node --version
```

---

## 3. Generate Validator Keypair

Create the directory:

```bash
sudo mkdir -p /etc/dasi/keys
sudo chmod 700 /etc/dasi/keys
```

Generate the validator keypair:

```bash
dasi-node keygen -o /etc/dasi/keys/validator_key.bin
```

Note the information from the output:
- **Validator Address** (40-character hex starting with 0x)
- **Public Key** (3904-character hex)

Set permissions:

```bash
sudo chmod 600 /etc/dasi/keys/validator_key.bin
```

### 🔴 BACKUP — Don't skip this step

Immediately after key generation, before running the node, from **your own computer's terminal**:

```bash
scp root@SERVER_IP:/etc/dasi/keys/validator_key.bin ~/dasi-validator-key-backup.bin
```

Store the downloaded file securely (password manager, encrypted USB). The documentation is clear: *"Do not lose this key. It is the only proof of your validator's identity to the network. There is currently no key recovery mechanism."*

---

## 4. Data Directory and Config File

```bash
sudo mkdir -p /opt/dasi/data
sudo chown -R root:root /opt/dasi
```

**IMPORTANT:** Create the validators.toml file empty at first (it will be updated when DASI responds):

```bash
sudo touch /opt/dasi/data/validators.toml
sudo chmod 644 /opt/dasi/data/validators.toml
```

Create the config file:

```bash
sudo nano /opt/dasi/data/config.toml
```

Paste the following content:

```toml
chain_id = 42
data_dir = "/opt/dasi/data"
log_level = "info"
is_validator = true
validator_key = "/etc/dasi/keys/validator_key.bin"
# validators_path specified below - will remain commented until validators.toml arrives from DASI
# validators_path = "/opt/dasi/data/validators.toml"

# Placeholder peer URLs - will be updated in Step 8
sync_peer_rpc_urls = [
  "http://<peer-1-ip>:9933",
  "http://<peer-2-ip>:9933",
]

[network]
listen_addr = "/ip4/0.0.0.0/udp/30303/quic-v1"
# Placeholder boot nodes - will be updated in Step 8
boot_nodes = [
  "/ip4/<boot-node-1-ip>/udp/30303/quic-v1/p2p/<peer-id>",
  "/ip4/<boot-node-2-ip>/udp/30303/quic-v1/p2p/<peer-id>",
]
max_message_bytes = 10485760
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
```

Save: `Ctrl+O`, `Enter`, `Ctrl+X`.

---

## 5. systemd Service

```bash
sudo useradd -r -s /bin/false dasi
sudo chown -R dasi:dasi /opt/dasi
```

Create the service file:

```bash
sudo tee /etc/systemd/system/dasi-node.service > /dev/null << 'EOF'
[Unit]
Description=DASI Blockchain Node (validator)
After=network.target

[Service]
Type=simple
User=dasi
Group=dasi
ExecStart=/usr/local/bin/dasi-node run --config /opt/dasi/data/config.toml
Restart=on-failure
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF
```

Start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now dasi-node
sudo systemctl status dasi-node --no-pager
```

---

## 6. Initial Startup and Health Check

Watch the logs:

```bash
journalctl -u dasi-node -f
```

Expected output:
- "Node initialization complete"
- "Node is running"
- "Block producer started"

Exit with `Ctrl+C` (service continues running in the background).

Health check:

```bash
curl -s -X POST http://localhost:9933/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"dasi_getNodeStatus","params":{},"id":1}'
```

The response may seem unexpected because you're not connected to the network yet. This is normal.

---

## 7. Information to Send to DASI

You need to send the following information to DASI Network (dev@dasi.network):

Note the information from keygen output and peer ID from logs:

```bash
# Find your peer ID
journalctl -u dasi-node -n 100 --no-pager | grep "local_peer_id"
```

Information required in your email:
- **Validator Address:** (from keygen output, 40-character hex starting with 0x)
- **Public Key (hex):** (from keygen output, 3904 characters)
- **libp2p Peer ID:** (from logs, starting with 12D3KooW)
- **Public IP:** (your server's public IP)

To find your public IP:

```bash
curl -4 ifconfig.me
```

---

## 8. When DASI Responds

Once all 15 validators have submitted their information, DASI will send the real `validators.toml` and boot node list.

Copy the received validators.toml to:

```bash
sudo nano /opt/dasi/data/validators.toml
# Paste the content and save
```

Update the config file:

```bash
sudo sed -i 's/^# validators_path = /validators_path = /' /opt/dasi/data/config.toml
```

Replace the placeholder peer URLs and boot nodes with the real values:

```bash
sudo nano /opt/dasi/data/config.toml
# Update sync_peer_rpc_urls and boot_nodes with DASI's provided values
```

Restart the service:

```bash
sudo systemctl restart dasi-node
```

Synchronization should now begin. Check the logs:

```bash
journalctl -u dasi-node -f
```

`head_height` and `finalized_height` should start increasing.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Node won't start: "failed to read validator set file"** | validators.toml file is missing. Check Step 4 and create the empty file. |
| **"unrecognized config field" error** | There's a typo in config.toml. Check which field the error message mentions. |
| **Node starts but won't sync** | Normal if DASI hasn't responded yet. You're waiting for Step 8. |
| **`head_height` not increasing** | Wait a few minutes. If it persists, run `sudo systemctl restart dasi-node`. |
| **Sync error: "no block found for hash"** | That peer has incomplete data. Add another peer or wait. |
| **RPC connection error (port 9933)** | Normal if not yet connected to network. Check firewall: `sudo ufw status` |

---

## Quick Command Reference

```bash
# Check status
sudo systemctl status dasi-node

# View logs (last 100 lines)
journalctl -u dasi-node -n 100 --no-pager

# Watch live logs
journalctl -u dasi-node -f

# Restart node
sudo systemctl restart dasi-node

# Edit config
sudo nano /opt/dasi/data/config.toml

# RPC health check
curl -s -X POST http://localhost:9933/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"dasi_getNodeStatus","params":{},"id":1}'

# Check public IP
curl -4 ifconfig.me
```

---

## Security Recommendations

- ✅ Backup your private key outside the server
- ✅ Ensure firewall rules are properly applied
- ✅ Keep your SSH password strong
- ✅ Keep fail2ban enabled (configured in Step 1)
- ✅ Update your server regularly

---

## Official Resources

- **Validator Documentation:** Specified in your onboarding email
- **DASI Network:** Specified in your onboarding email
- **Contact:** dev@dasi.network
