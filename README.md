# 🖥️ Virtual RDP — GitHub Actions

Run a **Windows RDP instance** for free on GitHub Actions runners.  
Supports **Windows Server 2025**, **Windows Server 2022**, and **Windows 11 ARM**.  
Exposes port **3389** via **ngrok TCP tunnel** — no public IP needed.

> Built for quick testing, dev environments, and remote access — all on GitHub's free runners.

---

## ✨ Features

| Feature                        | Description                                          |
| ------------------------------ | ---------------------------------------------------- |
| 🪟 **3 OS Options**            | `windows-2025`, `windows-2022`, `windows-11-arm`     |
| 🔗 **ngrok TCP Tunnel**        | Auto-provisions `tcp://<random>.ngrok-free.app:PORT` |
| ⏱️ **Configurable Keep-Alive** | 1–5 hours (default: 2h)                              |
| 👤 **Dual Credentials**        | Primary: `runneradmin` / Backup: `rdpuser`           |
| 🔐 **Secure by Default**       | NLA enabled, firewall configured, strong passwords   |
| 📦 **Zero Config**             | All setup inlined — no external scripts              |

---

## 🚀 Quick Start

### Prerequisites

- GitHub account
- **ngrok auth token** (free at [ngrok.com](https://dashboard.ngrok.com/get-started/your-authtoken))

### Run the Workflow

1. Go to **Actions** → **Virtual RDP** → **Run workflow**
2. Fill in the inputs:

   | Input                  | Required | Description                                                   |
   | ---------------------- | -------- | ------------------------------------------------------------- |
   | **OS**                 | ✅       | `windows-2025` (default), `windows-2022`, or `windows-11-arm` |
   | **Ngrok Token**        | ✅       | Your ngrok auth token                                         |
   | **Keep Alive (hours)** | ✅       | 1–5 (default: 2)                                              |

3. Click **Run workflow**
4. Wait ~2–3 minutes for the runner to start
5. Check **Workflow logs** → **Get tunnel URL** step for:
   - `Tunnel URL: tcp://abc123.ngrok-free.app:12345`
   - Primary credentials
   - Backup credentials

### Connect via Remote Desktop

| Field        | Value                                                 |
| ------------ | ----------------------------------------------------- |
| **Computer** | `tcp://abc123.ngrok-free.app:12345` (remove `tcp://`) |
| **Username** | `runneradmin`                                         |
| **Password** | `RunAdm@1234`                                         |

> **Tip:** If `runneradmin` fails, try `.\runneradmin` or `RUNNERNAME\runneradmin` (check logs for computer name)

---

## 📋 Workflow Inputs

```yaml
on:
  workflow_dispatch:
    inputs:
      os_selection:
        description: "Choose OS"
        required: true
        type: choice
        default: "windows-2025"
        options:
          - "windows-2025" # Windows Server 2025 (latest)
          - "windows-2022" # Windows Server 2022 (LTS)
          - "windows-11-arm" # Windows 11 ARM64
      ngrok_token:
        description: "Ngrok auth token"
        required: true
        type: string
      keep_alive_hours:
        description: "Keep-alive duration (hours)"
        required: true
        type: choice
        default: "2"
        options: ["1", "2", "3", "4", "5"]
```

---

## 🔧 OS Comparison

| OS                      | Runner Label     | Use Case                                        |
| ----------------------- | ---------------- | ----------------------------------------------- |
| **Windows Server 2025** | `windows-2025`   | Latest features, best performance, ARM64 native |
| **Windows Server 2022** | `windows-2022`   | Stable LTS, broad compatibility                 |
| **Windows 11 ARM**      | `windows-11-arm` | ARM64 app testing, native ARM workloads         |

> **Note:** `windows-11-arm` runs on ARM64 runners. Some x64 apps may run via emulation (slower).

---

## 🔐 Credentials

| User          | Password       | Role                                        |
| ------------- | -------------- | ------------------------------------------- |
| `runneradmin` | `RunAdm@1234`  | Primary (pre-configured, in Administrators) |
| `rdpuser`     | `RdpUsr@1234!` | Backup (created fresh each run)             |

Both users:

- Added to **Administrators** group
- Password never expires
- RDP access enabled (NLA required)

---

## 🛠️ What the Workflow Does

```mermaid
flowchart TD
    A[Workflow Triggered] --> B[Download ngrok v3]
    B --> C[Enable RDP + Firewall]
    C --> D[Configure Users + Passwords]
    D --> E[Verify User Setup]
    E --> F[Start ngrok TCP Tunnel :3389]
    F --> G[Poll ngrok API for Public URL]
    G --> H[Output Tunnel URL + Credentials]
    H --> I[Keep-Alive Loop]
```

---

## ⚠️ Limits & Caveats

| Limit                 | Value                       |
| --------------------- | --------------------------- |
| **Max job time**      | 6 hours (GitHub hard limit) |
| **Keep-alive max**    | 5 hours (configurable)      |
| **Free runner quota** | 2000 min/mo (public repos)  |
| **Concurrent jobs**   | 20 (public repos)           |
| **ngrok free tier**   | 1 TCP tunnel, 40 conns/min  |

- ❌ Not for production workloads
- ❌ No persistence — VM destroyed after job ends
- ✅ Perfect for: testing, demos, CI debugging, quick remote access

---

## 🛡️ Security Notes

- Ngrok token passed via **workflow_dispatch input** (not stored in repo)
- Credentials shown **only in workflow logs** (private by default)
- NLA (Network Level Authentication) enforced
- Firewall rule limited to **Remote Desktop** group
- Cleanup: `installer` user removed, temp permissions tightened

---

## 🐛 Troubleshooting

| Issue                          | Fix                                                         |
| ------------------------------ | ----------------------------------------------------------- |
| `FAILED - no tunnel URL found` | Check ngrok token validity; wait longer; re-run             |
| `Authentication failed`        | Use `.\runneradmin` or `COMPUTERNAME\runneradmin`           |
| `Connection timeout`           | Wait 30–60s after URL appears; verify ngrok process running |
| `ARM64 app crashes`            | Use `windows-2025` or `windows-2022` for x64 apps           |

---

## 📄 License

MIT — Free to use, modify, distribute.

---

## 👤 Author

**Ahmad Hafizh** — [@hapis1703](https://github.com/hapis1703)

> If this helped you, ⭐ the repo and share it!
