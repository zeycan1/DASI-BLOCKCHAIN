# DASI Validator Kurulum Rehberi (Contabo VPS)

Yeni, temiz sunucuya SSH ile bağlandıktan sonra aşağıdaki blokları sırayla çalıştırın.

---

## 1. Sunucu Sertleştirme (ilk giriş, bir kere)

```bash
apt update && apt upgrade -y
apt install -y fail2ban ufw curl
systemctl enable --now fail2ban
systemctl status fail2ban --no-pager
```

Son satır `active (running)` göstermeli.

**Parola:** Contabo panelinden ya da `passwd` ile, başka hiçbir yerde kullanmadığınız uzun bir parola belirleyin.

**Güvenlik duvarı:**

```bash
ufw allow 22/tcp
ufw allow 30303/udp
ufw --force enable
ufw status
```

- `22/tcp`: SSH girişi
- `30303/udp`: DASI'nin libp2p peer-to-peer portu
- `9933` (RPC) portunu dışarı açmıyoruz — ağ senkronizasyonu için gerekli değil, sadece dışarıdan RPC sorgusu almak isterseniz gerekir

---

## 2. dasi-node İkilisini İndirme ve Doğrulama

DASI'nin gönderdiği özel dağıtım linkini kullanın. Onboarding emailinizde binary indirme linki ve checksum'u bulunacaktır.

```bash
cd ~
# DASI'nin gönderdiği linki buraya yapıştırın
curl -L -o dasi-node-linux-amd64 [DASI_ÖZEL_DOWNLOAD_LINKI]
curl -L -o dasi-node-linux-amd64.sha256 [DASI_CHECKSUM_LINKI]
```

**Hash kontrolü (bu adımı atlamayın):**

```bash
HASH1=$(sha256sum dasi-node-linux-amd64 | awk '{print $1}')
HASH2=$(awk '{print $1}' dasi-node-linux-amd64.sha256)
echo "İndirilen  : $HASH1"
echo "Yayınlanan : $HASH2"
if [ "$HASH1" = "$HASH2" ]; then
  echo "✅ EŞLEŞTİ - devam edebilirsiniz"
else
  echo "❌ EŞLEŞMEDİ - DEVAM ETMEYİN"
  exit 1
fi
```

Eşleştiyse devam:

```bash
chmod +x dasi-node-linux-amd64
sudo mv dasi-node-linux-amd64 /usr/local/bin/dasi-node
dasi-node --version
```

---

## 3. Doğrulayıcı Anahtarını Üretme

Klasörü oluşturun:

```bash
sudo mkdir -p /etc/dasi/keys
sudo chmod 700 /etc/dasi/keys
```

Doğrulayıcı anahtarını üretin:

```bash
dasi-node keygen -o /etc/dasi/keys/validator_key.bin
```

Çıktıda göreceğiniz bilgileri not edin:
- **Validator Address** (0x ile başlayan 40 karakter hex)
- **Public Key** (3904 karakter hex)

İzni ayarlayın:

```bash
sudo chmod 600 /etc/dasi/keys/validator_key.bin
```

### 🔴 YEDEKLEME — bu adımı atlamayın

Anahtar üretilir üretilmez, düğümü çalıştırmadan önce, **kendi bilgisayarınızın** terminalinden:

```bash
scp root@SUNUCU_IP:/etc/dasi/keys/validator_key.bin ~/dasi-validator-key-backup.bin
```

İndirdiğiniz dosyayı şifreli bir yerde saklayın (parola yöneticisi, şifreli USB). Dokümantasyon açık: *"Bu anahtarı kaybetmeyin. Ağa karşı doğrulayıcınızın kimliğinin tek kanıtıdır. Şu anda bir anahtar kurtarma mekanizması yoktur."*

---

## 4. Veri Dizini ve Config Dosyası

```bash
sudo mkdir -p /opt/dasi/data
sudo chown -R root:root /opt/dasi
```

**ÖNEMLİ:** Validators.toml dosyasını başında boş oluşturun (DASI'den cevap gelene kadar):

```bash
sudo touch /opt/dasi/data/validators.toml
sudo chmod 644 /opt/dasi/data/validators.toml
```

Config dosyasını oluşturun:

```bash
sudo nano /opt/dasi/data/config.toml
```

Aşağıdaki içeriği yapıştırın:

```toml
chain_id = 42
data_dir = "/opt/dasi/data"
log_level = "info"
is_validator = true
validator_key = "/etc/dasi/keys/validator_key.bin"
# validators_path aşağıda belirtilmiştir - DASI'den validators.toml gelene kadar commented kalacak
# validators_path = "/opt/dasi/data/validators.toml"

# Placeholder peer URLs - Adım 8'de güncellenecek
sync_peer_rpc_urls = [
  "http://<peer-1-ip>:9933",
  "http://<peer-2-ip>:9933",
]

[network]
listen_addr = "/ip4/0.0.0.0/udp/30303/quic-v1"
# Placeholder boot nodes - Adım 8'de güncellenecek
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

Kaydedin: `Ctrl+O`, `Enter`, `Ctrl+X`.

---

## 5. systemd Servisi

```bash
sudo useradd -r -s /bin/false dasi
sudo chown -R dasi:dasi /opt/dasi
```

Service dosyasını oluşturun:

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

Servisi başlatın:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now dasi-node
sudo systemctl status dasi-node --no-pager
```

---

## 6. İlk Başlatma ve Sağlık Kontrolü

Logları izleyin:

```bash
journalctl -u dasi-node -f
```

Beklenecek çıktı:
- "Node initialization complete"
- "Node is running"
- "Block producer started"

Çıkmak için `Ctrl+C` (servis arka planda çalışmaya devam eder).

Sağlık kontrolü:

```bash
curl -s -X POST http://localhost:9933/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"dasi_getNodeStatus","params":{},"id":1}'
```

Yanıt beklenmeyen olabilir çünkü henüz network'e bağlanmadınız. Bu normal.

---

## 7. DASI'ye Gönderilecek Bilgiler

DASI Network'e (dev@dasi.network) şu bilgileri göndermeniz gerekir:

Keygen çıktısından alınan bilgileri ve loglardan peer ID'yi not edin:

```bash
# Peer ID'yi bulmak için
journalctl -u dasi-node -n 100 --no-pager | grep "local_peer_id"
```

Mail içeriğinde bulunması gereken bilgiler:
- **Validator Address:** (keygen çıktısından 0x ile başlayan 40 karakter)
- **Public Key (hex):** (keygen çıktısından 3904 karakter)
- **libp2p Peer ID:** (loglardan 12D3KooW ile başlayan)
- **Public IP:** (sunucunuzun genel IP'si)

Genel IP'yi öğrenmek için:

```bash
curl -4 ifconfig.me
```

---

## 8. DASI'den Yanıt Geldiğinde

15 doğrulayıcının tamamı cevap verince DASI gerçek `validators.toml` ve boot node listesini gönderecek.

Gelen validators.toml'u şuraya kopyalayın:

```bash
sudo nano /opt/dasi/data/validators.toml
# İçeriği yapıştırın ve kaydedin
```

Config dosyasını güncelleyin:

```bash
sudo sed -i 's/^# validators_path = /validators_path = /' /opt/dasi/data/config.toml
```

Placeholder peer URLs ve boot nodes'ları gerçek değerlerle değiştirin:

```bash
sudo nano /opt/dasi/data/config.toml
# sync_peer_rpc_urls ve boot_nodes'ı DASI'nin gönderdiği değerlerle güncelleyin
```

Servisi yeniden başlatın:

```bash
sudo systemctl restart dasi-node
```

Sync başlamıştır. Logları kontrol edin:

```bash
journalctl -u dasi-node -f
```

`head_height` ve `finalized_height` artmaya başlayacak.

---

## Sorun Giderme

| Sorun | Çözüm |
|-------|-------|
| **Node başlamıyor: "failed to read validator set file"** | `validators.toml` dosyası eksik. Adım 4'ü kontrol edin ve boş dosyayı oluşturun. |
| **"unrecognized config field" hatası** | `config.toml`'da yazım hatası var. Hata mesajı hangi alanı söylüyor kontrol edin. |
| **Node başlatılıyor ama sync olmuyor** | Henüz DASI yanıtı gelmemişse normal. Adım 8'i bekliyorsunuz. |
| **`head_height` ilerlemiyor** | Birkaç dakika bekleyin. Sürerse `sudo systemctl restart dasi-node`. |
| **Sync sırasında "no block found for hash"** | O peer'ın verisinde boşluk var. Diğer peer ekleyin veya bekleyin. |
| **RPC bağlantı hatası (port 9933)** | Henüz network'e bağlanmadıysa normal. Firewall'ı kontrol edin: `sudo ufw status` |

---

## Hızlı Komut Referansı

```bash
# Status kontrol
sudo systemctl status dasi-node

# Logları izle (son 100 satır)
journalctl -u dasi-node -n 100 --no-pager

# Canlı log izle
journalctl -u dasi-node -f

# Node'u yeniden başlat
sudo systemctl restart dasi-node

# Config dosyasını düzenle
sudo nano /opt/dasi/data/config.toml

# RPC sağlık kontrolü
curl -s -X POST http://localhost:9933/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"dasi_getNodeStatus","params":{},"id":1}'

# Genel IP kontrol
curl -4 ifconfig.me
```

---

## Güvenlik Önerileri

- ✅ Private key'i sunucunun dışında bir yerde yedekleyin
- ✅ Firewall kurallarını kesinlikle uygulamış olun
- ✅ SSH parolasını güçlü tutun
- ✅ Fail2ban'ı etkin tutun (Adım 1'de yapılmış)
- ✅ Sunucu güncellemelerini düzenli yapın

---

## Resmi Kaynaklar

- **Validator Dokümantasyonu:** Onboarding emailinizde belirtilmiştir
- **DASI Network:** Onboarding emailinizde belirtilmiştir
- **İletişim:** dev@dasi.network
