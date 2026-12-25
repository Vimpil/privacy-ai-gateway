# Cipher Oracle Architecture (MVP)

## Flow

1. Frontend encrypts plaintext with AES-GCM.
2. Frontend sends ciphertext to FastAPI gateway.
3. Backend decrypts and forwards prompt to Ollama.
4. Backend applies oracle transformation to model output.
5. Backend encrypts the transformed response.
6. Backend appends a log record that contains the SHA-256 hash of the previous one.
7. Frontend decrypts and displays final response.

## Separation of concerns

- `frontend/src/crypto`: browser-side AES-GCM helpers.
- `frontend/src/services`: HTTP gateway calls only.
- `backend/app/crypto/crypto_service.py`: backend AES-GCM helper.
- `backend/app/ai/ollama_client.py`: local model gateway client.
- `backend/app/services/oracle_service.py`: presentation transformation.
- `backend/app/audit/audit_service.py`: append-only hash-chain auditing.

