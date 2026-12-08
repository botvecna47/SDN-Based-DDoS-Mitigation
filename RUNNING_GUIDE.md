# 🛡️ SDN DDoS Mitigation — Running & Attack Simulation Guide

A complete, up-to-date guide for launching the SDN-Based DDoS Detection & Mitigation stack and simulating multi-vector DDoS attacks on Open vSwitch (`s1`) with Mininet, Ryu, Flask, and the React Dashboard.

---

## 1. Architecture & Components

| Component | Port / Interface | Script / Entrypoint | Notes |
|---|---|---|---|
| **Ryu SDN Controller** | `127.0.0.1:6653` | `controller/simple_monitor.py` | OpenFlow 1.3 controller + Tier-1 CIC-DDoS2019 Decision Tree (`1.0s` polling) |
| **Flask REST API** | `0.0.0.0:5000` | `backend_api/app.py` | Reads `backend_api/shared_state.json` via `FileLock`; serves `/api/network-stats` |
| **Mininet Topology (10-Host)** | OVS `s1` (`OpenFlow13`) | `network/topo_botnet.py` | Full botnet + same-IP mixed traffic + target server `h3` (`10.0.0.3`) |
| **Mininet Topology (3-Host)** | OVS `s1` (`OpenFlow13`) | `network/topo.py` | Lightweight `h1` (user), `h2` (attacker), `h3` (server) |
| **React Dashboard (Vite)** | `*:5173` | `npm run dev -- --host` | Starts in **Demo** mode; switch to **Live** for real-time VM telemetry |

### Three Golden Rules
1. **Strict Startup Order:** **Ryu → Flask → Mininet → React Dashboard**. Always start Ryu before Mininet so `s1` registers immediately on `6653`.
2. **Always Clean Before Mininet:** Run `sudo mn -c` before starting a topology to clear leftover OVS bridges/veth interfaces.
3. **Use the Python 3.9 Virtualenv:** Always activate `ryu39_env` (`source ryu39_env/bin/activate`) before running Ryu, Flask, or Python tests (`ryu` requires Python 3.9 with `setuptools==59.6.0` and `eventlet==0.30.2`).

---

## 2. New PC Setup (From Scratch)

Follow these steps once on a fresh Ubuntu machine (tested on Ubuntu 22.04 / 24.04 / 26.04):

### Step 1 — Install System Packages & Start Open vSwitch
```bash
sudo apt update
sudo apt install -y git mininet openvswitch-switch hping3 iperf xterm curl software-properties-common

# Ensure Open vSwitch daemon is running
sudo systemctl enable --now openvswitch-switch
```

Install **Python 3.9** (required because `ryu` breaks on Python 3.10+):
```bash
# If python3.9 is not in default apt repos, add deadsnakes PPA first:
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update
sudo apt install -y python3.9 python3.9-venv python3.9-distutils python3.9-dev
```

Install **Node.js 20+ & npm** (required for Vite 6 + React 19 dashboard):
```bash
# Skip if `node -v` already prints v20+
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### Step 2 — Clone Repo & Install Python / Frontend Dependencies
```bash
git clone https://github.com/botvecna47/SDN-Based-DDoS-Mitigation.git
cd SDN-Based-DDoS-Mitigation

# Create Python 3.9 virtual environment and install pinned Ryu + ML + Flask deps
python3.9 -m venv ryu39_env
source ryu39_env/bin/activate
pip install setuptools==59.6.0 wheel==0.37.1
pip install -r requirements.txt

# Install React / Vite frontend dependencies
npm install
```

### Step 3 — Create & Configure `.env`
Copy the template and set your machine's IP (check with `hostname -I`):
```bash
cp .env.example .env
hostname -I
```
Edit `.env`:
```env
VITE_DEFENSE_API_URL="http://<YOUR_MACHINE_IP>:5000/api/network-stats"
```
> **Notes:**
> - If running everything on one PC locally, you can also use `http://127.0.0.1:5000/api/network-stats` (or your LAN IP like `10.14.173.147`).
> - If running the React dashboard from a **separate Windows/macOS host** while Ryu/Flask/Mininet run on an Ubuntu VM, run `npm install` on that host, set `VITE_DEFENSE_API_URL` in `.env` to the Ubuntu VM's IP, and open ports `5000` / `5173` on the VM firewall if enabled.
> - When opened in a browser, `src/data.ts` automatically targets `http://<window.location.hostname>:5000/api/network-stats` and falls back to `VITE_DEFENSE_API_URL`. Always restart Vite after editing `.env`.

### Step 4 — Verify Installation (Pre-Flight Health Check)
```bash
./ryu39_env/bin/python3 controller/diagnose_environment.py
```
Confirm it reports `12/12 CHECKS PASSED` before proceeding.

---

## 3. Running the Project (Step-by-Step)

Open **4 terminals** in the project root (`SDN-Based-DDoS-Mitigation`):

### Terminal 1 — Start Ryu SDN Controller
```bash
source ryu39_env/bin/activate
ryu-manager controller/simple_monitor.py
```
Wait until you see:
```text
[DDoSDetector] Tier 1 Active: CIC-DDoS2019 Decision Tree (99.99% Acc, ANOVA)
```
*(Once Mininet boots, it will also print `Registering datapath: 0000000000000001`.)*

### Terminal 2 — Start Flask REST API
```bash
source ryu39_env/bin/activate
cd backend_api
python3 app.py
```
Verify the API is alive:
```bash
curl http://localhost:5000/api/health
```

### Terminal 3 — Start Mininet Topology
Choose **Option A** (full 10-host botnet & mixed traffic) or **Option B** (simple 3-host demo):

**Option A: 10-Host Botnet Topology (Recommended)**
```bash
sudo mn -c

# Interactive CLI mode (starts legit baseline traffic; trigger attacks on demand):
sudo python3 network/topo_botnet.py

# OR hands-free instant demo mode (boots network + launches all 6 attack vectors immediately):
sudo python3 network/topo_botnet.py --attack
```

**Option B: 3-Host Classic Topology**
```bash
sudo mn -c
sudo python3 network/topo.py
```

### Terminal 4 — Start React Dashboard
```bash
npm run dev -- --host
```
Open `http://localhost:5173/` (or `http://<VM_IP>:5173/` from another machine on the LAN), then switch the toggle in the top header from **Demo** to **Live**.

*(Shortcut: You can also launch individual components interactively with `./start.sh`.)*

---

## 4. Mininet Host & Traffic Profiles (`topo_botnet.py`)

`network/topo_botnet.py` creates 10 hosts connected to OpenFlow 1.3 switch `s1`:

| Host | IP | MAC | Role | Traffic Profile |
|---|---|---|---|---|
| `h3` | `10.0.0.3` | `00:00:00:00:00:03` | Protected Target Server | Runs `network/server_h3.py` (HTTP `:80`, `:8080`, UDP `:5001`, `:5002`, `:53`) |
| `h1` | `10.0.0.1` | `00:00:00:00:00:01` | Pure Legit Client | UDP streaming `:5001` @ `~820 PPS` **[ALLOWED]** |
| `h11` | `10.0.0.11` | `00:00:00:00:00:11` | Pure Legit Client | HTTP web client `:80` @ `~310 PPS` **[ALLOWED]** |
| `h12` | `10.0.0.12` | `00:00:00:00:00:12` | Pure Legit Client | DNS UDP queries `:53` @ `~185 PPS` **[ALLOWED]** |
| `h2` | `10.0.0.2` | `00:00:00:00:00:02` | Mixed Attacker + User | Volumetric UDP flood `:80` @ `~9,500 PPS` **[DROPPED]** + Legit UDP `:5001` @ `~440 PPS` **[ALLOWED]** |
| `h4` | `10.0.0.4` | `00:00:00:00:00:04` | Mixed Attacker + User | TCP SYN flood `:80` @ `~6,800 PPS` **[DROPPED]** + Legit DNS `:53` @ `~230 PPS` **[ALLOWED]** |
| `h5` | `10.0.0.5` | `00:00:00:00:00:05` | Attacker (Low-and-Slow) | Slowloris HTTP starvation `:80` (`90` sockets, `~45 PPS`) **[DROPPED]** |
| `h6` | `10.0.0.6` | `00:00:00:00:00:06` | Attacker (L3) | High-rate ICMP Echo flood @ `~5,200 PPS` **[DROPPED]** |
| `h7` | `10.0.0.7` | `00:00:00:00:00:07` | Attacker (High-Port) | High-port UDP flood `:8080` @ `~11,400 PPS` **[DROPPED]** |
| `h8` | `10.0.0.8` | `00:00:00:00:00:08` | Attacker (Pulsing) | Pulsing Wave UDP `:53` (`10s ON` @ `~7,600 PPS` / `5s OFF`) **[DROPPED]** |

> On boot, `topo_botnet.py` automatically runs ARP/MAC learning and starts the baseline legitimate streams on `h1`, `h11`, and `h12` (`~1,315 PPS` total).

---

## 5. Simulating Attacks

You have three ways to run attack simulations depending on whether you want one-command automation, interactive Mininet control, or standalone script execution.

### Method 1: Built-In `mininet-botnet>` CLI Commands (Recommended)
Inside the `mininet-botnet>` prompt from `sudo python3 network/topo_botnet.py`:

```text
mininet-botnet> botnet       # Launches all 6 attack vectors + same-IP mixed legit streams (~40.5k attack + ~1.98k clean PPS)
mininet-botnet> mixed        # Same-IP mixed traffic only (h2 and h4 carry both attack + legit streams)
mininet-botnet> udp          # h2: Volumetric UDP flood (:80 @ ~9,500 PPS)
mininet-botnet> syn          # h4: TCP SYN handshake flood (:80 @ ~6,800 PPS)
mininet-botnet> slowloris    # h5: Slowloris HTTP starvation (:80 @ ~45 PPS)
mininet-botnet> icmp         # h6: High-rate ICMP echo flood (@ ~5,200 PPS)
mininet-botnet> highport     # h7: High-port UDP flood (:8080 @ ~11,400 PPS)
mininet-botnet> pulse        # h8: Pulsing wave DDoS (:53, 10s ON ~7,600 PPS / 5s OFF)
mininet-botnet> legit        # Start/restart baseline legitimate streams (h1, h11, h12)
mininet-botnet> status       # Show active generator processes per host
mininet-botnet> stop_attack  # Halt all attacks while preserving legitimate streams
mininet-botnet> stop_all     # Halt all attack and legitimate traffic
mininet-botnet> menu         # Open interactive numbered menu [0-11]
```

### Method 2: Interactive Attack Launchpad (`network/attack_menu.sh`)
Run in a separate terminal (or pass an option number directly for non-interactive execution):

```bash
sudo bash network/attack_menu.sh
```

Menu options:
- `[1]` Volumetric UDP Flood (`h2` → `:80`, `~9,500 PPS`)
- `[2]` TCP SYN Handshake Flood (`h4` → `:80`, `~6,800 PPS`)
- `[3]` Slowloris HTTP Starvation (`h5` → `:80`, `~45 PPS`)
- `[4]` High-Rate ICMP Ping Flood (`h6`, `~5,200 PPS`)
- `[5]` Dynamic Pulsing Wave DDoS (`h8` → `:53`, `10s ON ~7,600 PPS / 5s OFF`)
- `[6]` Coordinated Botnet Assault (`h2`, `h4–h8` + concurrent mixed legit streams)
- `[7]` Same-IP Mixed Traffic Demo (`h2` & `h4`)
- `[8]` High-Port UDP Flood (`h7` → `:8080`, `~11,400 PPS`)
- `[9]` Start Legitimate Streams (`h1`, `h11`, `h12`)
- `[10]` Stop Attack Traffic (retains legitimate streams)
- `[11]` Stop All Traffic

Non-interactive examples:
```bash
sudo bash network/attack_menu.sh 6    # Launch coordinated botnet
sudo bash network/attack_menu.sh 10   # Stop attacks, keep legitimate traffic
```

### Method 3: Standalone Dynamic Suite (`network/dynamic_traffic_suite.py`)
Run specific scenarios directly via `hping3` / `slowloris.py`:

```bash
sudo python3 network/dynamic_traffic_suite.py --mode <MODE>
```
Supported `--mode` values:
`legit_only`, `volumetric`, `syn_flood`, `slowloris`, `icmp_flood`, `high_port_udp`, `pulsing`, `mixed_same_ip`, `botnet`.

### Method 4: Manual Commands in 3-Host Topology (`network/topo.py`)
If using the minimal 3-host `mininet>` CLI (`h1` is already streaming `iperf` UDP at `~820 PPS`):

```text
# Volumetric UDP Flood from h2:
mininet> h2 hping3 --flood --udp -p 80 10.0.0.3 &

# TCP SYN Flood from h2:
mininet> h2 hping3 --flood -S -p 80 10.0.0.3 &

# Slowloris from h2:
mininet> h2 python3 network/slowloris.py 10.0.0.3 80 150 &

# ICMP Flood from h2:
mininet> h2 hping3 --flood --icmp 10.0.0.3 &

# Verify h1 legitimate reachability during an attack:
mininet> h1 ping -c 5 10.0.0.3

# Stop manual attacks on h2:
mininet> h2 pkill -9 -f hping3; h2 pkill -9 -f slowloris
```

---

## 6. Verifying Mitigation & Dashboard Behavior

### 1. Inspect OpenFlow Rules on Switch `s1`
```bash
sudo ovs-ofctl dump-flows s1 -O OpenFlow13
```
You should see:
- **Malicious flow tuples** installed with `priority=65535` and `actions=drop` (`idle_timeout=15` seconds — auto-expires 15s after the attack stops).
- **Legitimate flows** (including benign ports `:5001` on `h2` and `:53` on `h4` in mixed mode) continuing through `priority=10` forwarding rules.

### 2. Query the REST API Directly
```bash
# Full dashboard telemetry snapshot
curl -s http://localhost:5000/api/network-stats | python3 -m json.tool

# Human-readable ALLOWED vs BLOCKED OpenFlow breakdown
curl -s http://localhost:5000/api/flow-table | python3 -m json.tool
```

### 3. Expected React Dashboard States
- **Baseline (Legit Only):** Green `Operational` banner, `~1,315 PPS` Clean Forwarded, `0` Dropped, empty Threats Blocked table, `h1`/`h11`/`h12` marked `ALLOWED`.
- **Active Attack / Botnet:** `Under Attack` (`degraded`) banner, Incoming & Dropped lines spike together while Clean Forwarded stays steady (`~1,315`–`1,985 PPS`), blocked flow tuples listed with `ACTIVE DROP`, and mixed hosts `h2`/`h4` marked `MIXED` (showing both forwarded and dropped PPS).
- **Post-Attack Recovery:** After running `stop_attack`, incoming/dropped PPS return to baseline; drop rules show `RULE RETAINED` until the 15-second OpenFlow `idle_timeout` expires and `s1` removes the rule.

---

## 7. Automated Verification & Tests

Run inside the activated `ryu39_env`:
```bash
source ryu39_env/bin/activate

# Unit tests (ML engine & failure modes)
python3 -m unittest discover tests -v

# Monte Carlo accuracy & latency SLA benchmark
python3 controller/test_model_accuracy.py
```

---

## 8. Clean Shutdown

1. Stop traffic in Mininet (`stop_all` in `mininet-botnet>`, or `Ctrl+C` if using `--attack`).
2. Exit Mininet (`exit`) and clean OVS state:
   ```bash
   sudo mn -c
   ```
3. Stop **Vite** (`Ctrl+C`), **Flask** (`Ctrl+C`), and **Ryu** (`Ctrl+C`).

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Dashboard stuck offline / cannot reach API | Flask not running or `.env` IP mismatch | Check `hostname -I`, update `VITE_DEFENSE_API_URL` in `.env`, restart Vite with `npm run dev -- --host` |
| Mininet `pingall` drops 100% of packets | Ryu wasn't running first or stale OVS state | Stop Mininet, run `sudo mn -c`, start Ryu first, then restart Mininet |
| Port `6653` or `5000` already in use | Previous Ryu/Flask instance still running | `sudo fuser -k 6653/tcp 5000/tcp` |
| `ryu-manager` fails with `collections` or `setuptools` errors | Wrong Python version or env not activated | Activate `ryu39_env` (`source ryu39_env/bin/activate`) — must be Python 3.9 |
| `xterm` fails to open in VM | Headless / no X11 display | Use `mininet-botnet>` CLI commands or `sudo bash network/attack_menu.sh` directly |
