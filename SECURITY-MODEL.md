# The Abolitus Security Model

Abolitus is built around a narrow trust boundary. The browser may see plaintext while you are using the app. The backend is not supposed to.

That is the real claim. The server still does a small number of operational jobs: it verifies ownership proofs, stores encrypted blobs, confirms payments, and coordinates short-lived relay sessions. The guarantee is narrower and stronger than "the server does nothing": it never needs plaintext chats, vault keys, or provider API keys.

## What the backend can see

The backend can see:

- encrypted object bodies
- sync-slot identifiers and storage paths
- ownership proofs derived from the vault key
- payment and entitlement metadata
- relay session metadata that is already encrypted before storage
- minimal operational diagnostics for sync and billing reliability

The backend should not be expected to see:

- plaintext chat history
- provider API keys
- the vault key itself
- local retrieval memory
- prompt assembly internals
- a legal identity profile

## 1. Local Key Custody

The master key is created or unlocked in the browser. The current implementation derives an AES-256-GCM CryptoKey from a BIP-39 mnemonic and a local salt, then imports it as non-extractable WebCrypto material. JavaScript can use the key, but it cannot read the raw key bytes back out of the runtime.

When data is prepared for cloud sync, it is padded to 1 KB boundaries before encryption. That reduces the amount of information a network observer can learn from ciphertext size. A tiny scene edit should not reveal itself as a tiny network object.

If you lose the vault key, Abolitus cannot recover that data. That is not a recovery bug. It is the price of zero knowledge.

## 2. E2EE Cloud Sync

Cloud sync is for encrypted continuity, not cloud-readable storage.

The flow is:

1. The browser creates or unlocks your master key locally.
2. The vault snapshot is serialized on the device.
3. The payload is encrypted with AES-256-GCM before any upload happens.
4. The encrypted payload is padded to 1 KB boundaries.
5. The browser derives a storage write token from the vault key and sync slot to prove ownership without exposing the key.
6. Supabase verifies the owner proof and stores the ciphertext blob.
7. Another device downloads the same blob and decrypts it locally with the same vault key.

The storage write token matters because it proves the writer owns the vault without turning the server into a reader. The server stores a hash-based proof in the auth slot, verifies it in the `vault-write` path, and then accepts or rejects the write. It does not get the vault key.

What the server may see:

- object paths and sync-slot identifiers
- ownership proofs and write attempts
- entitlement state and checkout state when Premium features are involved

What it should not see:

- plaintext chats
- provider API keys
- the vault key itself
- local vector memory or prompt assembly content

## 3. Direct Provider Communication

Abolitus does not route provider traffic through a plaintext app backend.

Provider keys stay on the device. When you use a browser-safe route such as OpenRouter, NanoGPT, or a local OpenAI-compatible server like Ollama or LM Studio, the browser sends the request directly. If a model provider cannot be reached safely from the browser, Abolitus should not pretend that a proxy-free path exists.

This keeps the trust boundary simple:

- your browser handles the request
- the provider sees the prompt
- Abolitus does not sit in the middle

## 4. Desktop Tunnel and Device Handoff

Desktop Tunnel is a Premium control-plane feature, not a public hosting product.

The desktop still runs the model. The remote device only supplies the conversation surface. The relay session is short-lived, encrypted, and coordinated through the premium continuity layer. It is designed to move a live session to or from your own devices, not to expose your home machine to the public internet.

Desktop Tunnel is not:

- a public hosted model service
- a permanent peer-to-peer mesh
- a replacement for a desktop that is asleep or offline
- a router-forwarding tool that forces you to expose your home network

Device Handoff is related but different. Handoff moves the active chat view between trusted devices. Desktop Tunnel routes generation through the desktop model itself. One is continuity of the scene. The other is remote use of the model host.

## 5. Billing and Identity

Abolitus is crypto-only. There is no card checkout and no bank-account billing path.

Premium is wallet-based and prepaid. The codebase currently supports multiple crypto rails, but the canonical client checkout path is Solana USDC and Solana USDT. Other rails may be wallet-connected or server-verified depending on the route.

Billing tracks entitlement state, not a legal identity record. Abolitus can distinguish wallet- and session-level entitlement state, but it does not ask for a name, physical address, or KYC file as part of normal checkout.

What this means in practice:

- you pay with a wallet
- you receive entitlement state
- the app does not build a cardholder profile
- the app does not need a civil identity record to unlock Premium

## 6. Logging and Operational Metadata

Abolitus does not depend on analytics, ad tracking, or plaintext content logging.

Operational services may still emit minimal diagnostics for checkout, sync, and relay reliability. That is normal for software. The important boundary is that those diagnostics are not supposed to contain chat plaintext, vault keys, or provider secrets.

A useful rule of thumb is simple: if a log would need your chat transcript to be useful, it should not exist.

## Summary

The security model is not "trust us." It is:

- keep plaintext in the browser
- encrypt before upload
- prove ownership without leaking the key
- route model requests directly
- keep premium continuity features encrypted
- keep identity out of the billing path
