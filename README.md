# Cipher Oracle

[![tests](https://github.com/Vimpil/privacy-ai-gateway/actions/workflows/tests.yml/badge.svg)](https://github.com/Vimpil/privacy-ai-gateway/actions/workflows/tests.yml)

A FastAPI gateway in front of a local language model, with a React front end, AES-GCM encryption in the browser and in Python, and a log in which every entry contains the hash of the one before.

> **This is an experiment, and it does not protect you from the server.** The browser sends the passphrase in the same request as the encrypted message, because the server has to read the message to answer it. Whoever can read the request can also read the message. It is not end-to-end encryption. In practice the protection is that of HTTPS, which you have to add yourself. Do not use this project for real private data.

It shows how the browser's Web Crypto API and Python's `cryptography` package work with the same format, how a gateway keeps working when the model is not available, and how a hash chain behaves.

## How it works

```mermaid
flowchart LR
    B["Browser<br>encrypts"] -- "ciphertext and passphrase" --> G["FastAPI gateway<br>decrypts"]
    G --> M["Ollama<br>local model"]
    G --> W["Wikipedia<br>optional context"]
    G --> L[("Hash-chained log")]
    G -- "encrypted answer" --> B
```

- **Encryption:** AES-256-GCM with a fresh nonce for every message. The key is derived from the passphrase with PBKDF2 (SHA-256, 100,000 iterations).
- **Three modes:** `ai` (local model, with Wikipedia context when found), `wikipedia_only` (no model), and `client_only` (the browser asks Wikipedia itself and the gateway is not used).
- **When Ollama is not running,** the answer says that it is a fallback.
- **The log** stores short SHA-256 digests of request and response, not their text. A changed entry no longer fits the chain.

More: [architecture](docs/architecture.md), [API](docs/api-contract.md), [log format](docs/audit-log-format.md).

## Run it

You need Python 3.12 or newer and Node.js 22 or newer. [Ollama](https://ollama.com) with a model is optional.

On Windows, `.\start.ps1` sets up both parts and creates a key, and `.\run-dev.ps1` starts them. By hand:

```bash
cd backend
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Put your own key into `GATEWAY_SHARED_KEY_BASE64` in `backend/.env`. This prints one:

```bash
python -c "import os,base64;print(base64.b64encode(os.urandom(32)).decode())"
```

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

In a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open <http://localhost:5173>. The API answers at <http://127.0.0.1:8000>, with its description under `/docs`.

## Tests

```bash
cd backend
python -m pytest -q
```

27 tests cover the encryption round trip, routing and the fallback, the Wikipedia client, the rate limit and the log route. They do not need Ollama or a network. The front end is checked by building it.

## What it protects, and what it does not

| Threat | Protected? |
|---|---|
| Somebody reads the network traffic | Only with HTTPS. Without it, the passphrase is readable next to the message |
| The operator of the server is curious | No. The server receives the passphrase and the message |
| Messages stay in the log | Yes. The log contains short digests, not text. Short or common messages could be guessed from them |
| Somebody changes one entry of the log | Visible, if the chain is checked. The code does not check it |
| Somebody rewrites the whole log | No. The chain is not signed |
| Text goes to an outside service | The Wikipedia modes send a search topic taken from your message to Wikipedia. The local model does not |

## Limitations

- No authentication. Anybody who can reach the gateway can read the log entries.
- The rate limit (100 requests a minute for each address) is kept in memory, for one process.
- A design in which the key does not travel with the message, a command that checks the chain and signed entries are not built.

## License

[MIT](LICENSE)
