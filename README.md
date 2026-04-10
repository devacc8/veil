<p align="center">
  <img src="assets/logo.png" alt="VEIL" width="180" />
</p>

<h1 align="center">VEIL</h1>

<p align="center"><strong>Confidential RWA Issuance SDK for Solana</strong></p>

> Cloak hides who you are. Umbra hides what you do. **Veil hides what you have.**

---

## The Problem

$1.85B of Real-World Assets on Solana have **fully public balances**. Institutional holders — funds, treasuries, OTC desks — won't hold tokenized assets when competitors can see their exact positions.

The current workaround? **Omnibus custody accounts.** But omnibus destroys the cap table and eliminates on-chain transparency — the very thing blockchain was built for.

## The Solution

VEIL enables RWA issuers to deploy tokens with **encrypted balances** using Solana's native Token-2022 Confidential Transfers.

- **Confidentiality ≠ Anonymity** — addresses are visible, amounts are encrypted
- **Mandatory Auditor Key** — baked in at token creation, no opt-out. Regulators and compliance officers can always decrypt all balances
- **Zero External Infrastructure** — no relayers, no MPC networks, no privacy pools. Pure Token-2022
- **No Tornado Cash Risk** — no mixers, no anonymity sets. The opposite of what got sanctioned

## How It Works

```
Issuer                          Holder                         Auditor
  │                               │                              │
  ├─ veil init ──────────────────►│                              │
  │  (deploy token +              │                              │
  │   set auditor key)            │                              │
  │                               │                              │
  ├─ veil mint ──────────────────►│                              │
  │  (encrypted balance)          │  On-chain: 0x7f3a...        │
  │                               │  (ciphertext only)           │
  │                               │                              │
  │                               ├─ veil transfer ────►         │
  │                               │  (encrypted → encrypted)     │
  │                               │                              │
  │                               │                    ◄─────────┤
  │                               │                  veil audit  │
  │                               │               (decrypt all   │
  │                               │                balances)     │
```

## Components

### CLI SDK
One command to deploy a confidential RWA token:
```bash
npx veil init --name "USD Bond Fund" --symbol UBF --auditor <AUDITOR_PUBKEY>
veil mint --amount 1000000 --to <HOLDER>
veil transfer --amount 50000 --to <RECIPIENT>
veil audit --mint <TOKEN> --auditor-key <KEY>
```

### Auditor Dashboard
Real-time cap table viewer where compliance officers decrypt all holder balances using the auditor key. See every position, export reports, verify compliance — without exposing data to the public.

### On-Chain Registry (Anchor)
Tracks token metadata, compliance configuration, and whitelists. Every VEIL token is registered with its auditor key immutably set at creation.

## Tech Stack

- **Blockchain:** Solana (Token-2022 Confidential Transfers)
- **Smart Contracts:** Anchor (Rust)
- **Encryption:** ElGamal + AES + range proofs (native to Token-2022)
- **CLI:** TypeScript + Commander.js
- **Dashboard:** Next.js 14

## Why Now?

1. **Solana shipped Confidential Transfers** in Token-2022 — the cryptographic primitive is now native
2. **xStocks (Backed Finance)** pre-configured Confidential Balances for tokenized stocks on Solana — proving institutional demand
3. **Tornado Cash precedent** clarified the regulatory line: mixers are high-risk, confidentiality with mandatory audit is safe
4. **a16z framework** explicitly recommends "privacy-preserving solutions with selective de-anonymization" — exactly what VEIL provides

## Competitive Landscape

| Feature | VEIL | Cloak | Umbra (Arcium) | MagicBlock PP |
|---------|------|-------|----------------|---------------|
| What's hidden | Balances | Identities | Computation | Payments |
| Mandatory auditor | ✅ Always on | ❌ | ❌ | ❌ |
| Issuer dashboard | ✅ Cap table | ❌ | ❌ | ❌ |
| External infra | None | Relayers, PoW | MPC network | MPC network |
| Regulatory risk | Low | High | Medium | Medium |
| Target | RWA issuers | Privacy users | DeFi protocols | dApp devs |

## Status

🏗️ **Building for [Colosseum Frontier Hackathon](https://www.colosseum.org/)** (April–May 2026)

> **Note:** Full codebase is currently in private repository. Will be open-sourced after hackathon submission.

## License

MIT

---

Built with ❤️ on Solana
