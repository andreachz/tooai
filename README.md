# tooai-cli

> ChatGPT from your terminal. No API key. No account. No bullshit.

`tooai-cli` is a pure Bash script that speaks ChatGPT's private protocol natively — full SSE streaming, Sentinel PoW bypass, cookie session management, multimodal uploads, and Tor anonymization. No wrappers, no SDKs, no Python. Just `curl`, `awk`, and raw HTTP.

---

## Why this is different

Most "ChatGPT CLI" tools either wrap the official API (requires a paid key) or scrape the HTML (breaks every week). `tooai-cli` does neither. It reverse-engineers the browser's exact request flow — headers, token exchange, proof-of-work, TLS fingerprint — and replicates it in shell. The server sees it as a browser.

**What that means in practice:**
- Zero cost. No API key, no account required.
- Works as long as chatgpt.com works.
- Fully scriptable. Pipe it, cron it, chain it.

---

## Features

### 🔐 Sentinel Proof-of-Work bypass
ChatGPT's anti-bot system (`openai-sentinel`) requires solving a PoW challenge before every conversation. The script implements the full FNV-1a hash loop in Bash — same algorithm as the browser's JS, same token format (`gAAAAAB...~S`). Supports both the standard `/chat-requirements` flow and the multi-step `/prepare` + `/finalize` flow.

### 📡 Real-time SSE streaming
Responses stream token by token to your terminal as they are generated. The SSE parser handles all four chunk formats emitted by the backend:
- `{"o":"append","v":"..."}` — standard delta append
- `[{"o":"append","v":"..."},...]` — batched patch list
- `message` objects with `parts[]` arrays — fallback full-text
- `{"v":"text"}` — generic value chunks

Full `\uXXXX` / surrogate pair / `\n` / `\t` decoding via a self-contained `awk` UTF-8 encoder. No `jq` in the hot path.

### 🧅 Tor integration
Tor is auto-downloaded and managed by the script — no system install needed. On first run with `-a`, it fetches the official Tor Expert Bundle for your OS/arch, starts a daemon, and routes all traffic through SOCKS5. IP rotation via the Tor control port (`SIGNAL NEWNYM`) with configurable cooldown.

```
TOR_SOCKS_PORT=9050
TOR_CONTROL_PORT=9051
ROTATION_INTERVAL=500   # seconds between rotations
```

TLS fingerprinting is also hardened — cipher suites and curves are locked to match Chromium:
```
--tls13-ciphers 'TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256'
--curves 'X25519:P-256'
```

### 📎 Multimodal file uploads
Upload images, documents, or arbitrary files alongside your prompt. The script handles the full three-step upload protocol: request slot → PUT to Azure Blob → finalize. Supports:
- Local file paths (`paths::` prefix)
- Raw base64 data (`b64::` prefix)
- Multiple files via `|` separator
- Auto MIME detection, auto width/height extraction for images

### 💬 Persistent sessions
Conversation ID and parent message ID are persisted to disk across invocations, so multi-turn conversations work seamlessly between calls — even from different shell sessions.

```
/tmp/tooai_/cid       # conversation_id
/tmp/tooai_/pmi       # parent_message_id
/tmp/tooai_/oaidid    # oai-device-id
/tmp/tooai_/cookie.XXXXXX  # cookie jar
```

Session cookies are refreshed automatically if older than 30 minutes.

### 🤖 Agent mode (`-g`)
Wraps your prompt in a zero-prose shell-agent system prompt. The model receives full context (cwd, OS, shell, user) and is instructed to output only raw POSIX shell — no markdown, no explanation, no fences. The output is optionally executed directly via `$SHELL` after confirmation.

---

## Requirements

```bash
gawk        # SSE parser, UTF-8 decoder
jq          # JSON building (request bodies, token extraction)
curl        # HTTP (with TLS fingerprint flags)
nc          # Tor control port signaling
base64      # token encoding
file        # MIME detection
xxd         # Tor cookie authentication
wget        # Tor bundle download (first run only)
```

Optional:
```bash
identify    # (ImageMagick) image dimensions for uploads
tor         # auto-installed by the script if not found
```

---

## Installation

```bash
git clone https://github.com/your-username/tooai-cli.git
cd tooai-cli
chmod +x tooai-cli.sh
```

---

## Usage

### Flags

```
-p "text"   One-shot prompt (also works as bare argument)
-s          Streaming mode (default: on)
-g          Agent mode — output is raw shell, optionally executed
-a          Anonymous mode (route through Tor)
-f          Force Tor IP rotation immediately
-t          Test Tor connection (print current exit IP)
-x          Kill Tor daemon
-r          Reset session (new conversation, new device ID, clear cookies)
-q          Quiet — suppress all stderr logs
-h          Help
```

### One-shot

```bash
./tooai-cli.sh -p "Explain TLS 1.3 handshake"
./tooai-cli.sh "Explain TLS 1.3 handshake"    # bare arg works too
```

### Interactive

```bash
./tooai-cli.sh
```

```
/exit    quit
/reset   start new conversation (keeps daemon running)
```

### Anonymous

```bash
./tooai-cli.sh -a -p "What is my IP?"
./tooai-cli.sh -f          # rotate exit node now
./tooai-cli.sh -t          # verify Tor is working
```

### Agent mode

```bash
./tooai-cli.sh -g -p "write a Makefile for a C project with tests"
# → generates shell commands → asks [y/N] before executing
```

### File upload

```bash
# One file
./tooai-cli.sh -p 'paths::/tmp/report.pdf::Summarize this'

# Multiple files
./tooai-cli.sh -p 'paths::diagram.png|notes.txt::Explain the diagram using the notes'

# Base64 inline
./tooai-cli.sh -p "b64::$(base64 -w0 image.jpg),image.jpg::What is in this image?"
```

### Pipe / scripting

```bash
echo "Write a haiku about TCP" | ./tooai-cli.sh
cat error.log | xargs -I{} ./tooai-cli.sh -p "What does this error mean: {}"
```

---

## How the request flow works

```
1. bootstrap_session
   └─ GET chatgpt.com → set cookies (30-min cache)

2. get_chat_requirements  (POST /backend-anon/sentinel/chat-requirements)
   └─ sends requirements token (gAAAAAC... base64 array)
   └─ receives: req_token, proofofwork {required, seed, difficulty}

3. make_proof_token  (if required)
   └─ FNV-1a hash loop: find attempt where fnv1a(seed+b64(arr))[0:len(diff)] <= diff
   └─ returns gAAAAAB{base64(arr)}~S

4. build_conv_body
   └─ JSON payload with message, conversation_id, parent_message_id, model, tz

5. POST /backend-anon/f/conversation
   └─ headers: oai-device-id, sentinel tokens, sec-ch-ua, referer, TLS ciphers
   └─ response: SSE stream → stream_tokens → decode_json_escapes → stdout
```

---

## ⚠️ Disclaimer

Unofficial. Experimental. Reverse-engineered. May break when OpenAI changes their frontend. Use responsibly and at your own risk.
