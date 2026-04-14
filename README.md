# 🧠 tooai-cli

**Hack the web. Talk to AI. Stay anonymous.**

`tooai-cli` is a powerful, zero-API-key Bash tool that lets you interact with ChatGPT directly from your terminal — just like a browser, but faster, scriptable, and fully under your control.

Built for hackers, tinkerers, and power users, it brings together anonymity, automation, and raw terminal power in a single script.

✨ Features at a glance:
- 🧅 Seamless Tor integration (anonymous requests + IP rotation)
- 🔐 Built-in Proof-of-Work bypass (Sentinel compatible)
- 📡 Real-time streaming responses (SSE)
- 📎 Multimodal file uploads (images, files, base64)
- 🤖 Agent mode (generate & execute shell commands)
- 💬 Persistent conversations across sessions

---

## ⚙️ Requirements

Make sure you have:

```bash
gawk
jq
curl
nc (netcat)
base64
file
```

Optional but recommended:

```bash
identify (ImageMagick)
tor (auto-installed by the script if missing)
```

---

## 🚀 Installation

```bash
git clone https://github.com/your-username/tooai-cli.git
cd tooai-cli
chmod +x tooai-cli.sh
```

---

## 🧪 Usage

### One-shot

```bash
./tooai-cli.sh -p "Write a bash function for..."
```

### Streaming (default)

```bash
./tooai-cli.sh -s -p "Explain what a kernel is"
```

### Interactive mode

```bash
./tooai-cli.sh
```

Commands:

```
/exit    → quit
/reset   → reset session
```

---

## 🧅 Anonymous Mode (Tor)

```bash
./tooai-cli.sh -a -p "Hello"
```

Force IP rotation:

```bash
./tooai-cli.sh -f
```

Test Tor:

```bash
./tooai-cli.sh -t
```

---

## 🤖 Agent Mode

```bash
./tooai-cli.sh -g -p "create a python hello world script"
```

---

## 📎 File Upload

```bash
./tooai-cli.sh -p 'paths::file1.txt|image.png::Analyze these files'
```

---

## ⚠️ Disclaimer

This project is unofficial, experimental, and may break at any time.

Use responsibly.
