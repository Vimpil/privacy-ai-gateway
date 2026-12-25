# Cipher Oracle

**Experiment: a gateway to a local language model, with encrypted messages and a chained log**

The browser encrypts a message with AES-GCM and sends it to a FastAPI gateway. The gateway decrypts it, answers with a local model (Ollama) or with Wikipedia text, and encrypts the answer. Each exchange adds an entry to a log in which every entry contains the hash of the one before.

> **This is not end-to-end encryption, and it does not protect you from the server.** The browser sends the passphrase in the same request as the encrypted message, because the server has to read the message to answer it. Whoever can read the request can also read the message. In practice the protection is that of HTTPS, which you have to add yourself. Do not use this project for real private data.

It shows how the browser's Web Crypto API and Python's `cryptography` package can work together, and how a hash chain behaves.

---

## Architecture Overview

```
┌─────────────┐      AES-GCM       ┌──────────────┐
│  Browser    │ ───────────────▶   │ FastAPI GW   │
│ (Encrypt)   │ ◀───────────────   │ (Decrypt)    │
└─────────────┘      AES-GCM       └──────┬───────┘
                                          │
                           ┌──────────────┼──────────────┐
                           │                             │
                    Wikipedia API                   Ollama (Local LLM)
                           │                             │
                           └──────────────┬──────────────┘
                                          │
                                   Oracle Layer
                                          │
                                 Audit Hash Chain
```

---

## System Flow

### 1. Encryption in the browser

* AES-256-GCM with a fresh nonce for every message
* The key is derived from a passphrase with PBKDF2 (SHA-256, 100,000 iterations) and a random salt, which the browser keeps in local storage
* The request contains the ciphertext, the nonce, the salt **and the passphrase**

### 2. Processing on the server

* Derives the same key and decrypts the message in memory
* Routes it by mode: `wikipedia_only` for public text, `ai` for the local model with optional Wikipedia text

### 3. Public Knowledge Enrichment

* Wikipedia REST API used for factual grounding
* Injected as optional context into AI prompts
* Fully independent of LLM availability

### 4. Oracle Transformation Layer

* Lightweight deterministic response transformation
* Adds structured stylistic framing without altering meaning
* Stateless and side-effect free

### 5. Response Encryption + Audit Logging

* Response encrypted again using AES-GCM
* Entry appended to the hash chain. The previews are short SHA-256 digests, not text:

```json
{
  "timestamp": "...",
  "event_type": "oracle_chat",
  "payload": {
    "request_preview": "...",
    "response_preview": "..."
  },
  "previous_hash": "...",
  "hash": "..."
}
```

### 6. Client Decryption

* Frontend decrypts response locally
* Displays final output and audit hash

---

## Key Features

### 🔐 Encryption in the browser

* AES-GCM through the Web Crypto API, PBKDF2 key derivation
* The Python side uses the same format, and tests cover the round trip

### 🤖 Local AI Inference

* Fully local LLM execution via Ollama
* No dependency on external AI APIs
* Graceful fallback when inference is unavailable

### 🌐 Wikipedia Knowledge Layer

* Public API enrichment for factual grounding
* Works independently of AI mode
* Improves reliability for general knowledge queries

### 🧠 Oracle Transformation Layer

* Lightweight deterministic response formatting
* Stateless and reversible-safe design
* Focused on presentation, not semantic modification

### ⛓️ Chained log

* Every entry contains the SHA-256 hash of the previous one, so a changed entry no longer fits the rest
* The code does not check the chain. A reader of the log has to do that
* The chain is not signed. Somebody who can write the file can recalculate all hashes

---

## What it protects, and what it does not

| Threat | Protected? |
|---|---|
| Somebody reads the network traffic | Only with HTTPS. Without it, the passphrase is readable next to the message |
| The operator of the server is curious | No. The server receives the passphrase and the message |
| Messages stay in the log | Yes. The log contains short digests, not text. Short or common messages could be guessed from them |
| Somebody changes one entry of the log | Visible, if the chain is checked |
| Somebody rewrites the whole log | No |
| Text goes to an outside service | The Wikipedia mode sends a search topic taken from your message to Wikipedia. The local model does not |

---

## Tech Stack

| Layer    | Technology                           |
| -------- | ------------------------------------ |
| Frontend | React + Vite + TypeScript            |
| Backend  | FastAPI + Uvicorn                    |
| Crypto   | Web Crypto API + Python cryptography |
| AI       | Ollama (local LLMs)                  |
| Audit    | SHA-256 hash chain                   |
| Testing  | Pytest + pytest-asyncio              |
| Styling  | Custom CSS (no UI frameworks)        |

---

## Project Structure

```
backend/
  app/
    api/            # Chat + audit endpoints
    ai/             # Ollama integration
    crypto/         # AES-GCM service
    audit/          # Hash chain logging
    services/       # Orchestration layer
    middleware.py
    main.py

frontend/
  src/
    pages/          # Oracle + Audit UI
    crypto/         # Web Crypto wrappers
    services/       # API client
    components/
```

---

## API Overview

### POST `/api/v1/chat`

Encrypted chat endpoint.

**Request:**

```json
{
  "mode": "wikipedia_only | ai",
  "encrypted": {
    "nonce": "...",
    "ciphertext": "..."
  },
  "passphrase": "...",
  "kdf_salt": "...",
  "kdf_iterations": 100000
}
```

**Response:**

```json
{
  "encrypted": {
    "nonce": "...",
    "ciphertext": "..."
  },
  "audit_hash": "sha256...",
  "public_api": {
    "provider": "wikipedia",
    "title": "...",
    "summary": "..."
  }
}
```

---

### GET `/api/v1/audit/logs`

Returns the hash chain.

---

### GET `/health`

Service liveness check.

---

## Testing

```bash
pytest -q
```

* Crypto round-trip validation
* API routing and fallback logic
* Middleware and rate limiting
* End-to-end pipeline tests

---

## Deployment Notes

* Backend: Python 3.12 + FastAPI
* Frontend: Vite build output
* Optional dependency: Ollama for local inference
* Fully functional without external AI APIs

---

## Future Improvements

### Privacy & Security

* Key rotation system
* Optional multi-hop encrypted routing
* A command that checks the hash chain, and signed entries
* A design in which the key does not travel with the message

### Scalability

* Distributed append-only audit storage
* Observability stack (Prometheus + OpenTelemetry)

### UX Improvements

* CLI client for automation
* Multi-model selector UI
* Encrypted conversation history (client-side)

---

## License

MIT
