# 🖥️ Virtual Cloud — GitHub Actions

Free **Windows RDP** or **Linux VPS (SSH)** on GitHub Actions runners.  
Supports **Windows Server 2025/2022**, **Windows 11 ARM**, **Ubuntu 26.04/24.04/22.04**.  
Exposes port **3389 (RDP)** or **22 (SSH)** via **ngrok TCP tunnel** — no public IP needed.

> Built for quick testing, dev environments, and remote access — all on GitHub's free runners.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🪟 **3 Windows OS** | windows-2025, windows-2022, windows-11-arm → **RDP** |
| 🐧 **3 Ubuntu OS** | ubuntu-26.04, ubuntu-24.04, ubuntu-22.04 → **SSH/VPS** |
| 🔗 **ngrok TCP Tunnel** | Auto-provisions tcp://<random>.ngrok-free.app:PORT |
| ⏱️ **Configurable Keep-Alive** | 1–5 hours (default: 2h) |
| 👤 **Windows Credentials** | Primary: runneradmin / Backup: rdpuser |
| 🐧 **Ubuntu Credentials** | vpsuser with **sudo** access |
| 🔐 **Secure by Default** | NLA / SSH key auth, firewall, strong passwords |
| 📦 **Zero Config** | All setup inlined — no external scripts |

---

## 🚀 Quick Start

### Prerequisites

- GitHub account
- **ngrok auth token** (free at https://dashboard.ngrok.com/get-started/your-authtoken)

### Run the Workflow

1. Go to **Actions** → **Virtual Cloud** → **Run workflow**
2. Fill in the inputs:

   | Input | Required | Description |
   |-------|----------|-------------|
   | **OS** | ✅ | Windows: windows-2025 (default), windows-2022, windows-11-arm |
   | | | Linux: ubuntu-26.04, ubuntu-24.04, ubuntu-22.04 |
   | **Ngrok Token** | ✅ | Your ngrok auth token |
   | **Keep Alive (hours)** | ✅ | 1–5 (default: 2) |

3. Click **Run workflow**
4. Wait ~2–3 minutes for the runner to start
5. Check **Workflow logs** → **Get tunnel URL** step for:
   - Tunnel URL: tcp://abc123.ngrok-free.app:12345
   - Credentials for chosen OS

### Connect

| OS | Protocol | Command / Client | Credentials |
|----|----------|------------------|-------------|
| **Windows** | RDP | Remote Desktop → tcp://host:port | runneradmin / RunAdm@1234 |
| **Ubuntu** | SSH | ssh vpsuser@host -p port | vpsuser / VpsUsr@1234 (sudo) |

> **Windows tip:** If runneradmin fails, try .
unneradmin or COMPUTERNAME
unneradmin (check logs)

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
          - "windows-2025"
          - "windows-2022"
          - "windows-11-arm"
          - "ubuntu-26.04"
          - "ubuntu-24.04"
          - "ubuntu-22.04"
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

| OS | Runner Label | Mode | Use Case |
|----|-------------|------|----------|
| **Windows Server 2025** | windows-2025 | RDP | Latest features, best performance, ARM64 native |
| **Windows Server 2022** | windows-2022 | RDP | Stable LTS, broad compatibility |
| **Windows 11 ARM** | windows-11-arm | RDP | ARM64 app testing, native ARM workloads |
| **Ubuntu 26.04** | ubuntu-26.04 | SSH/VPS | Latest LTS, newest packages |
| **Ubuntu 24.04** | ubuntu-24.04 | SSH/VPS | Stable LTS, broad compatibility |
| **Ubuntu 22.04** | ubuntu-22.04 | SSH/VPS | Older LTS, legacy support |

> **Note:** windows-11-arm runs on ARM64 runners. Some x64 apps run via emulation (slower).

---

## 🔐 Credentials

### Windows (RDP)

| User | Password | Role |
|------|----------|------|
| runneradmin | RunAdm@1234 | Primary (pre-configured, in Administrators) |
| rdpuser | RdpUsr@1234! | Backup (created fresh each run) |

Both users: **Administrators group**, password never expires, NLA required.

### Ubuntu (SSH/VPS)

| User | Password | Role |
|------|----------|------|
| vpsuser | VpsUsr@1234 | **sudo** access, fresh each run |

User created per run, added to sudo group, password auth enabled.

---

## 🛠️ What the Workflow Does

```mermaid
flowchart TD
    A[Workflow Triggered] --> B[Download ngrok v3]
    B --> C{OS Type?}
    C -->|Windows| D[Enable RDP + Firewall]
    C -->|Ubuntu| E[Install & Start SSH]
    D --> F[Configure Users + Passwords]
    E --> G[Create vpsuser + sudo]
    F --> H[Verify User Setup]
    G --> I[Start ngrok TCP Tunnel]
    H --> I
    I --> J[Poll ngrok API for Public URL]
    J --> K[Output Tunnel URL + Credentials]
    K --> L[Keep-Alive Loop]
```

---

## ⚠️ Limits & Caveats

| Limit | Value |
|-------|-------|
| **Max job time** | 6 hours (GitHub hard limit) |
| **Keep-alive max** | 5 hours (configurable) |
| **Free runner quota** | 2000 min/mo (public repos) |
| **Concurrent jobs** | 20 (public repos) |
| **ngrok free tier** | 1 TCP tunnel, 40 conns/min |

- ❌ Not for production workloads
- ❌ No persistence — VM destroyed after job ends
- ✅ Perfect for: testing, demos, CI debugging, quick remote access

---

## 🛡️ Security Notes

- Ngrok token passed via **workflow_dispatch input** (not stored in repo)
- Credentials shown **only in workflow logs** (private by default)
- Windows: NLA enforced, firewall limited to Remote Desktop group
- Ubuntu: SSH password auth enabled, host keys generated per run
- Cleanup: installer user removed (Windows), temp permissions tightened

---

## 🐛 Troubleshooting

| Issue | Fix |
|-------|-----|
| FAILED - no tunnel URL found | Check ngrok token validity; wait longer; re-run |
| Authentication failed (Windows) | Use .
unneradmin or COMPUTERNAME
unneradmin |
| Authentication failed (Ubuntu) | Use vpsuser with password VpsUsr@1234 |
| Connection timeout | Wait 30–60s after URL appears; verify ngrok process running |
| ARM64 app crashes | Use windows-2025 or windows-2022 for x64 apps |
| SSH connection refused | Verify sshd running: sudo systemctl status ssh |

---

## 📄 License

MIT — Free to use, modify, distribute.

---

## 👤 Author

**Ahmad Hafizh** — @hapis1703 (https://github.com/hapis1703)

> If this helped you, ⭐ the repo and share it!
