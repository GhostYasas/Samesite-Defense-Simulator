<div align="center">

```
╔═══════════════════════════════════════════════════════╗
║   ██████╗ ██████╗  ██████╗  ██████╗██╗  ██╗███████╗  ║
║   ██╔══██╗██╔══██╗██╔═══██╗██╔════╝██║ ██╔╝██╔════╝  ║
║   ██████╔╝██████╔╝██║   ██║██║     █████╔╝ █████╗    ║
║   ██╔══██╗██╔══██╗██║   ██║██║     ██╔═██╗ ██╔══╝    ║
║   ██████╔╝██║  ██║╚██████╔╝╚██████╗██║  ██╗███████╗  ║
║   ╚═════╝ ╚═╝  ╚═╝ ╚═════╝  ╚═════╝╚═╝  ╚═╝╚══════╝  ║
║                                                       ║
║          SESSION HIJACKING — LIVE AUTOPSY             ║
╚═══════════════════════════════════════════════════════╝
```

### *The attack fires. The browser blocks it. You watch it happen.*

![Status](https://img.shields.io/badge/Attack%20Status-BLOCKED-brightgreen?style=for-the-badge&logo=shield)
![Demo](https://img.shields.io/badge/Type-Live%20Demo-red?style=for-the-badge)
![Node](https://img.shields.io/badge/Node.js-Required-339933?style=for-the-badge&logo=nodedotjs)
![Browser](https://img.shields.io/badge/Chrome%20%7C%20Safari%20%7C%20Firefox-Supported-blue?style=for-the-badge&logo=googlechrome)

</div>

---

## 🧬 What This Actually Is

> Most security demos show you an attack succeeding. This one shows you an attack *dying in real time.*

This is a **live, browser-level proof** that `SameSite` cookies work exactly as advertised. Not a slideshow. Not a video. A real attack attempt — from a real "malicious" page — intercepted by your browser's own security engine.

You get two outcomes depending on *where* you click the link from:

```
┌─────────────────────────────────┬─────────────────────────────────┐
│  Same device (your laptop)      │  Cross-site (phone / other PC)  │
│                                 │                                 │
│  SameSite rule: not triggered   │  SameSite rule: TRIGGERED       │
│  Cookies: transmitted ✓         │  Cookies: stripped empty ✓      │
│  Dashboard: 🔴 VULNERABLE       │  Dashboard: 🟢 BLOCKED          │
└─────────────────────────────────┴─────────────────────────────────┘
```

Same link. Same attack code. **Completely different result** — because of one cookie attribute.
<img width="1071" height="686" alt="image" src="https://github.com/user-attachments/assets/ff03188a-4b6c-4e80-b8fa-ec489f9abdee" />
<img width="1563" height="406" alt="Screenshot 2026-05-27 140427" src="https://github.com/user-attachments/assets/1e9e8e5e-0986-4899-83aa-d4ffc84500d6" />
<img width="1123" height="117" alt="image" src="https://github.com/user-attachments/assets/9776257b-f415-476c-8f96-7f644b6f7c72" />



---

## 🎭 The Players

| Role | File | What it does |
|---|---|---|
| ☠️ **Malicious Page** | `index.html` | Grabs `document.cookie`, fires it to the server, reports outcome |
| 🕵️ **Attacker Dashboard** | `dashboard.html` | Real-time display — sees stolen data the moment victim clicks |
| ⚙️ **Server** | `server.js` | Node.js backend — receives data, sets cookies, serves pages |

---

## 📁 Project Structure

```
session-demo/
├── index.html          # The malicious page that tries to steal cookies
├── dashboard.html      # The real-time attacker dashboard
├── server.js           # The Node.js server that powers the dashboard
└── README.md           # This file
```

---

## ⚙️ Installation & Setup

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/samesite-defense-demo.git
cd samesite-defense-demo
```

**2. Install dependencies**
```bash
npm install express
```

**3. Start the server**
```bash
node server.js
```

**4. Open the Dashboard**

Navigate to `http://localhost:8080/dashboard.html`

**5. Generate a public link** (to test from other devices)
```bash
ssh -R 80:localhost:8080 serveo.net
```

---

## 🧪 How to See the `SameSite` Block in Action

### Test 1 — The Vulnerable Scenario 🔴

1. On the **same computer** running the server, open the `serveo.net` public link
2. Dashboard shows → **`Security Status: VULNERABLE`** + full cookie string visible

### Test 2 — The Blocked Scenario 🟢 *(The Proof)*

1. On your **phone** (or another computer), open the same link — via Instagram, Facebook, or any other browser
2. Dashboard shows → **`Security Status: BLOCKED_BY_SAMESITE`** + cookie field is empty

> 💡 Same link. Same code. The only variable is *where* the request came from.

---

## ⚙️ How `SameSite` Actually Works

When a cookie is marked `SameSite=Lax` or `SameSite=Strict`, the browser applies a simple but powerful rule:

```
Request Origin == Cookie Origin?
        │
        ├── YES (same site) ──→ Cookie attached ──→ 🔴 VULNERABLE
        │
        └── NO  (cross-site) ─→ Cookie stripped ──→ 🟢 BLOCKED
```

### The Three Modes

| Mode | Behaviour | Our Demo |
|---|---|---|
| `SameSite=Strict` | Cookie only sent from exact same origin | Would block even link clicks |
| `SameSite=Lax` *(default)* | Blocks unsafe cross-site `fetch()` requests | **This is what blocks our demo** |
| `SameSite=None` | Always sent — requires `Secure` + HTTPS | Used by Google Analytics etc. |

Our `index.html` uses `fetch('/collect', {...})` — a cross-site JavaScript request. Under `Lax`, the browser strips the cookie before it ever leaves the device.

**Chrome, Safari, and Firefox now default every cookie to `SameSite=Lax`** — meaning billions of sessions are already protected without developers doing anything extra.

---

## 🧠 Key Takeaway

This demo teaches three things at once:

**1. Context is everything** — the *same* malicious link has *opposite* outcomes depending on request origin

**2. Browsers are already protecting you** — no WAF, no server-side fix needed for this attack class

**3. Seeing beats reading** — no blog post about `SameSite` will convince a developer the way watching their own cookie get blocked in real time will

---

## 🔬 Key Concepts Demonstrated

- `SameSite=Lax` — default browser behaviour since Chrome 80 (Feb 2020)
- `SameSite=Strict` — full cross-site lockdown
- **CSRF** — the attack class this attribute defends against
- **Session Hijacking** — stealing authenticated session cookies via `document.cookie`
- **`fetch()` API** — why cross-site JavaScript requests are the attack vector

---

## ⚠️ Disclaimer

Educational use only. All attack simulation runs locally against your own browser session. No real user data is collected, transmitted, or stored anywhere. Please use responsibly.

---

## 📄 License

MIT — learn from it, teach with it, break things safely.

---

<div align="center">

**The attack ran. The browser won.**

*Built to make invisible security visible.*

</div>
