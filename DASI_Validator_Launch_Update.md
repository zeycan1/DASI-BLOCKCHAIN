# DASI Validator - Genişletilmiş Ağ Lansmanı Güncellemesi

Bu doküman, DASI Labs'tan gelen "genişletilmiş ağ" lansman mailiyle birlikte
yapılan güncellemeleri ve kurulum adımlarını özetler. İlk kurulum için
DASI_Validator_Kurulum_Rehberi.md dosyasına bakın.

## Değişiklik Özeti (Tarih: 27 Temmuz 2026)

- Fresh genesis reset yapıldı, yeni binary yayınlandı
- `dev@dasi.network` üzerinden 15 validator'e özel duyuru gönderildi
- Doğrulama: Telegram grubu + resmi X hesabı üzerinden teyit edildi

## 1. Binary Güncelleme

```bash
curl -L -o dasi-node-linux-amd64-new [MAİLDE GELEN BİNARY LİNKİNİ GİR]
curl -L -o dasi-node-linux-amd64-new.sha256 [MAİLDE GELEN CHECKSUM LİNKİNİ GİR]

# SHA256 checksum kontrolü zorunlu, atlamayın
HASH1=$(sha256sum dasi-node-linux-amd64-new | awk '{print $1}')
HASH2=$(awk '{print $1}' dasi-node-linux-amd64-new.sha256)
[ "$HASH1" = "$HASH2" ] && echo "✅ EŞLEŞTİ" || echo "❌ EŞLEŞMEDİ"

sudo systemctl stop dasi-node
chmod +x dasi-node-linux-amd64-new
sudo mv dasi-node-linux-amd64-new /usr/local/bin/dasi-node
dasi-node --version
```

## 2. config.toml Güncelleme

`validator_key` path'i değiştirilmeden korundu (`/etc/dasi/keys/validator_key.bin`).
`validators_path` artık aktif (yorumdan çıkarıldı).
`sync_peer_rpc_urls` ve `boot_nodes` gerçek peer bilgileriyle güncellendi:

- 209.97.182.66
- 161.35.42.0
- 143.110.162.241

`max_message_bytes`: 10485760 → 157286400 olarak güncellendi.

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
curl -L -o /tmp/validators.toml [MAİLDE GELEN VALIDATORS.TOML LİNKİNİ GİR]
cat /tmp/validators.toml

sudo cp /tmp/validators.toml /opt/dasi/data/validators.toml
sudo chown dasi:dasi /opt/dasi/data/validators.toml
sudo chmod 644 /opt/dasi/data/validators.toml
```

## 4. Servisi Yeniden Başlatma

```bash
sudo chown -R dasi:dasi /opt/dasi
sudo systemctl daemon-reload
sudo systemctl restart dasi-node
sudo systemctl status dasi-node --no-pager
```

## 5. Doğrulama

Loglar:

```bash
journalctl -u dasi-node -f
```

RPC ile durum kontrolü:

```bash
curl -s -X POST http://localhost:9933/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"dasi_getNodeStatus","params":{},"id":1}'
```

Beklenen alanlar ve anlamları:

| Alan | Açıklama |
|---|---|
| `head_height` | Zincirin en güncel, henüz kesinleşmemiş ucu |
| `justified_height` | Yeterli validator oyu almış, olası kesin nokta |
| `finalized_height` | Geri dönüşü olmayan, kesinleşmiş nokta |
| `peer_count` | Bağlı olunan peer sayısı |

Sağlıklı bir senkronizasyonda `head_height` sürekli artar, `justified_height` onu takip eder, `peer_count` stabil kalır (3 civarı). Ağ henüz tam validator setine ulaşmadığı için blok üretimi ve finality başlarda yavaş olabilir — bu beklenen bir durumdur.

## Sorun Giderme

| Sorun | Çözüm |
|---|---|
| `justified_height`/`finalized_height` ilerlemiyor | Ağın validator setine ulaşmasını bekleyin, normaldir |
| `peer_count` düşüyor/0'a iniyor | Firewall (30303/udp) ve peer URL'lerini kontrol edin |
| Node eski state ile başlıyor | Genelde sorun değil; sync mekanizması peer head'ine göre kendini düzeltir |

## ⚠️ Güvenlik Notu

- `validator_key.bin` dosyası ASLA bu repoya eklenmemelidir.
- Mailde gelen indirme linkleri kişiye özel olabileceğinden bu dosyada
  paylaşılmamıştır — linki her zaman kendi mail kutunuzdan alın.
- Yeni gelen mail/linkleri uygulamadan önce bağımsız bir kanaldan
  (Telegram grubu, resmi X hesabı vb.) doğrulayın.
