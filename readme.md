# 🚀 Self-host Rustdesk Setup (Docker on Windows)

## ✅ Step 1: Run Rustdesk Server via Docker Compose

In the directory containing your `docker-compose.yml`:

```bash
docker compose up -d
```

---

## 🌐 Step 2: Router Port Forwarding

Forward the following ports on your router to your **Windows machine’s local IP** (e.g., `192.168.1.50`):

| **Port** | **Protocol** | **Description**                   |
|----------|--------------|-----------------------------------|
| 21115    | TCP          | NAT hole punching test            |
| 21116    | TCP/UDP      | Signal communication              |
| 21117    | TCP          | Relay server                      |
| 21118    | TCP          | Web client support *(optional)*   |
| 21119    | TCP          | Web relay *(optional)*            |

📍 *Go to your router's admin panel → Port Forwarding → Add these entries for the host IP.*

---

## 🖥️ Step 3: Configure Rustdesk Clients

Set the following in each **Rustdesk client**:

- **ID Server**: `kwarrior.servebeer.com`
- **Relay Server**: `kwarrior.servebeer.com:21117`
- **API Server**: `https://kwarrior.servebeer.com`
- **Key**: *(see below)*

🔑 **Public Key File**:
```
.\rustdesk\rustdesk_data\id_ed25519.pub
```

You can copy the contents of that `.pub` file into the Rustdesk client under **Custom Server > Key**.

---
