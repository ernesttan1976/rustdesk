# 🚀 Self-host Rustdesk Setup (Docker on Windows)

## ✅ Step 1: Run Rustdesk Server via Docker Compose

In the directory containing your `docker-compose.yml`:

```bash
docker compose up -d
```

---

## 🌐 Step 2: Router Port Forwarding

**Use router port forwarding with direct IP addresses (NOT Cloudflare Tunnel).**

Forward the following ports on your router to your **Windows machine's local IP** (e.g., `192.168.50.195`):

| **Port** | **Protocol** | **Description**                   |
|----------|--------------|-----------------------------------|
| 21115    | TCP          | NAT hole punching test            |
| 21116    | TCP          | Signal server (TCP)               |
| 21116    | **UDP**      | Signal server (UDP) ⚠️ **Required** |
| 21117    | TCP          | Relay server                      |
| 21118    | TCP          | Web client support *(optional)*   |
| 21119    | TCP          | Web relay *(optional)*            |

📍 *Go to your router's admin panel → Port Forwarding → Add these entries. **Don't forget UDP on port 21116!***

**Important Settings:**
- ✅ Enable UDP hole punching: **Yes**
- ✅ Disable UDP: **False**
- ✅ Use **direct IP addresses** (not DNS names)
- ✅ Use **router port forwarding** (not Cloudflare Tunnel)

---

## 🖥️ Step 3: Configure Rustdesk Clients

Set the following in each **Rustdesk client**:

- **ID Server**: `101.100.162.119` (your public IP - use direct IP, not DNS)
- **Relay Server**: `101.100.162.119:21117` (use direct IP, not DNS)
- **API Server**: *(leave empty - not applicable for OSS version)*
- **Key**: `WxO+WtZCj106Oat6y10Fkw5hF6zK6aMGj2COgdSSzY4=`

🔑 **Public Key File Location:**
```
.\rustdesk_data\id_ed25519.pub
```

You can copy the contents of that `.pub` file into the RustDesk client under **Custom Server > Key**.

---

## ✅ Verify Setup

1. **Check services are running:**
   ```bash
   docker ps --filter "name=hbbs" --filter "name=hbbr"
   ```

2. **Check logs:**
   ```bash
   docker logs hbbs --tail 20
   docker logs hbbr --tail 20
   ```

3. **Test connection** from a RustDesk client on a different network

---

## 🔒 Security Note

Port forwarding exposes your RustDesk server to the internet. The encryption key provides security, but consider:
- Using strong firewall rules if needed
- Monitoring connection logs
- Keeping RustDesk server updated
