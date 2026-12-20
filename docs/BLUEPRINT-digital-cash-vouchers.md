# Application Blueprint: Portable Encrypted "Digital Cash" Vouchers

* **Status:** Proposed / Architecture & Security Blueprint (Not yet implemented in live app)
* **Target Standard:** Kaleidoscope Glyph (`kvGl` PNG Chunk Format)
* **Target Network (v1 Testnet):** Base Sepolia (`Chain ID: 84532`) / Test-USDC

---

## 1. Overview & Motivation

**Kaleidoscope Glyph** currently encrypts private AI memory and notes inside standalone, client-side PNG files. That same zero-backend, steganographic PNG container can also serve as a **non-custodial, privacy-preserving bearer voucher** for small peer-to-peer stablecoin transfers (such as USDC on Base).

### The Problem This Solves
* **Wallet History Exposure:** On public blockchains, sending USDC directly to someone reveals your main public wallet address (`0x...`), exposing your full balance and transaction history.
* **Onboarding Friction:** Senders must normally ask recipients for a wallet address before sending funds.
* **Phishing & Spoofing:** Plain-text payment links in chat apps are easily intercepted, scraped, or spoofed.

### How Kaleidoscope Glyph Solves It
A sender's browser generates a single-use EVM burner wallet, funds it with USDC on Base (plus a tiny ETH gas buffer), and locks the private key inside a password-protected PNG file. The sender shares the PNG as an uncompressed file attachment and sends the auto-generated passphrase via a separate channel.

---

## 2. Scope & Trust Model

* **100% Client-Side & Non-Custodial:** Runs entirely in the browser on static hosting (GitHub Pages). Zero backend servers, zero custody, zero fund pooling/mixing, and zero fee collection in v1.
* **Intended Use:** Small everyday P2P tips, chat transfers, and gifts (recommended under $100 in UI).
* **Privacy Boundaries:**
  * **Hides** the sender's main wallet history from the recipient (and vice versa).
  * **Does not hide** network-level metadata (the public RPC endpoint sees the burner address and user IP).
  * **Bearer Instrument:** Whoever holds both the PNG file and the passphrase can sweep the funds first—including the sender, who retains a copy until claimed.

---

## 3. Technical & Cryptographic Specification

* **Modular Architecture:** Split into four self-contained ES modules (`crypto`, `png`, `chain`, `ui`) bundled locally via `esbuild` with lockfile-pinned dependencies (`viem`, `@noble/hashes`)—zero runtime CDNs.
* **Passphrase Generation:** 6 words selected from the 7,776-word EFF Large Diceware list (~77.5 bits of entropy) using `crypto.getRandomValues` with strict rejection sampling (zero modulo bias).
* **Key Derivation & Encryption:**
  * **Argon2id** (`@noble/hashes/argon2`) with OWASP baseline parameters (`m = 19456` KiB, `t = 2`, `p = 1`) stored in the chunk header for future upgradability.
  * **AES-256-GCM** (WebCrypto API) with a fresh 16-byte salt, 12-byte nonce, and the binary header bound as Additional Authenticated Data (AAD).
* **PNG Container (`kvGl` Chunk):**
  * Generated as raw PNG bytes without `<canvas>` re-encoding.
  * Stores magic header (`KVMS`), format version, Argon2 parameters, salt, nonce, ciphertext, and IEEE 802.3 CRC32 checksum inside a private ancillary `kvGl` chunk.
  * Uses neutral random filenames (`glyph_XXXXXXXX.png`).

---

## 4. Safety Guardrails & User Flows

### Create Flow (Sender)
1. **Generate & Encrypt:** Browser generates a fresh Base Sepolia burner key and auto-fills a 6-word EFF Diceware passphrase, encrypting the key into in-memory PNG bytes and persisting only the *encrypted* bytes in `IndexedDB`.
2. **Full Passphrase Confirmation Gate:** Sender copies the passphrase (receiving a split-channel reminder) and must re-enter all 6 words before unlocking download.
3. **Upload-Back Verification Gate:** Sender downloads the PNG and must drag/select that exact saved file back into the app. Only after verifying `SHA-256(uploaded) === SHA-256(generated)` does the deposit address appear—preventing accidental funding before the file is safely on disk.
4. **Deposit:** Sender funds the burner address with Test-USDC (`0x036CbD53842c5426634e7929541eC2318f3dCF7e`) and a `~0.001` Sepolia ETH gas buffer.

### Claim Flow (Recipient)
1. **Load & Verify:** Recipient drops the PNG and enters the 6-word passphrase. If chat-app image compression stripped the `kvGl` chunk, the loader surfaces a clear error instructing them to request the uncompressed Document/File.
2. **In-App ERC-20 Sweep:** Recipient pastes their destination `0x...` address (validated with strict EIP-55 checksums, blocking the burner, zero, and USDC contract addresses). The app signs and broadcasts the full-balance USDC `transfer` in-browser without exporting raw private keys to extensions.

---

## 5. Client Security & Hosting Hardening

* **GitHub Pages `<meta>` CSP:**
```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self'; style-src 'self'; connect-src 'self' https://base.org; img-src 'self' blob: data:; object-src 'none'; base-uri 'none'; form-action 'none'">
<meta name="referrer" content="no-referrer">
```
* **Memory & Input Hygiene:** Zero inline scripts/styles, `autocomplete="off"` and `spellcheck="false"` on passphrase inputs, zero logging of keys or passphrases, and `.fill(0)` zeroing on `Uint8Array` key buffers after use.

---

## 6. Future Roadmap (Post-v1)

* **v1.1:** Reproducible builds, published build hash in footer, and cross-platform messaging metadata-survival report (WhatsApp, Telegram, Discord, Email).
* **Phase 2:** Multi-image split mode (using diceware-strength secrets across channels) and optional non-custodial EIP-3009 (`transferWithAuthorization`) gasless sweeps following legal review.
* **Phase 3:** Optional third-party fiat on-ramp/off-ramp integrations (e.g., Coinbase Onramp / MoonPay) subject to compliance review.
