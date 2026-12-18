# Obiba Confidential on Starknet

**Confidential payments on Starknet, enforced in Cairo.** Send, receive, and manage stablecoin balances without exposing transfer amounts or balances on-chain. Every state transition is verified natively on Starknet using Stark-curve zero-knowledge proofs, with passkey smart accounts, business treasuries, and compliance controls built into the contracts.

No sidechain. No bridge. No off-chain decryption committee. Just Starknet.

---

## Why Obiba Confidential

| | |
|--|--|
| **Encrypted amounts and balances** | Balances and transfers are stored as ElGamal ciphertexts on the Stark curve and verified natively in Cairo — no external prover network required. |
| **Zero direct-call bypasses** | `ObibaTongoLedger` is write-once locked to `ObibaPrivacyGateway`, enforcing admission, caps, accounting deltas, and pause policy on every path. |
| **Passkey personal accounts** | `ObibaPersonalAccount` verifies Stark ECDSA and W3C WebAuthn (P-256) assertions on-chain, with delayed guardian recovery and owner veto. |
| **Maker-checker treasuries** | `ObibaBusinessAccount` enforces distinct maker and checker approvals, `calldata_hash` binding, spend caps, and read-only viewer roles. |
| **Optional shielded ingress** | `ObibaShieldedPool` batches equal-value deposits behind an 8-slot Semaphore Merkle tree verified on-chain via Garaga BN254 Groth16. |
| **Compliance with user control** | `ObibaComplianceRegistry` manages timelocked auditor key epochs, user-revocable scoped disclosures, credentials, and hash-only access logs. |

---

## Architecture

```mermaid
flowchart LR
    subgraph Accounts ["Smart Accounts"]
        PA["ObibaPersonalAccount\nStark + WebAuthn P-256"]
        BA["ObibaBusinessAccount\nMaker / Checker Treasury"]
    end

    subgraph Policy ["Policy & Compliance"]
        GW["ObibaPrivacyGateway\nRBAC, Caps, Timelock, Router"]
        CR["ObibaComplianceRegistry\nAuditor Epochs & Disclosures"]
        SP["ObibaShieldedPool\n8-Slot Semaphore Ingress"]
        GV["Groth16VerifierBN254\nGaraga Verifier"]
    end

    subgraph Settlement ["Caller-Gated Confidential Settlement"]
        TL["ObibaTongoLedger\nSHE Proofs & Encrypted Balances"]
        TV["ObibaTongoVault\nPer-Ledger ERC-20 Backing"]
        ERC["ERC-20 Asset\ne.g. Native USDC"]
    end

    PA --> GW
    BA --> GW
    PA --> SP
    SP --> GV
    SP -->|authorized outside_fund| TL
    GW -->|locked owner| TL
    GW -. policy & roles .-> CR
    TL --> TV --> ERC
```

All confidential operations flow through `ObibaPrivacyGateway` (or an explicitly timelock-authorized `ObibaShieldedPool` for `outside_fund`). Smart accounts block direct calls to the underlying ledger, and the ledger rejects any caller other than the locked gateway.

---

## How a confidential payment works

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Alice's Account
    participant GW as ObibaPrivacyGateway
    participant TL as ObibaTongoLedger
    participant TV as ObibaTongoVault
    actor Bob as Bob's Account

    Note over Alice,Bob: Register once
    Alice->>GW: register_key(pubkey, Schnorr PoP)
    GW-->>Alice: pubkey bound to account class

    Note over Alice,Bob: Fund confidential balance
    Alice->>GW: deposit_to_confidential(amount)
    GW->>TL: outside_fund (exact ERC-20 delta)
    TL->>TV: deposit backing tokens

    Note over Alice,Bob: Pay privately
    Alice->>GW: confidential_transfer(proof, ciphertexts)
    GW->>TL: transfer (caller == locked gateway)
    TL->>TL: verify SHE, range & audit proofs
    TL-->>Bob: encrypted pending balance credited
    Bob->>GW: confidential_rollover(proof)
    GW->>TL: rollover into spendable balance

    Note over Alice,Bob: Cash out
    Bob->>GW: confidential_withdraw(proof, recipient)
    GW->>GW: enforce daily exit cap
    GW->>TL: withdraw
    TL->>TV: release exact ERC-20 payout to recipient
```

### What the network sees

| Public on Starknet | Encrypted on Starknet |
|--|--|
| Account addresses and registered public keys | Transfer amounts |
| Transaction timestamps and operation type | Spendable and pending balances |
| Deposit and withdrawal amounts | Auditor ciphertexts |

Only the account holder (and the assigned auditor for the active epoch) can open a balance or transfer amount.

---

## Contracts

| Contract | File | Responsibility |
|--|--|--|
| `ObibaPrivacyGateway` | `contracts/src/gateway.cairo` | Entrypoint for key registration (Schnorr PoP), confidential/public routing, idempotency, daily exit caps, granular pauses, RBAC, and 2-party timelocked governance. |
| `ObibaTongoLedger` | `contracts/src/tongo_ledger.cairo` | Caller-gated Tongo v2 confidential ledger (`fund`, `outside_fund`, `transfer`, `rollover`, `withdraw`, `ragequit`) with write-once `lock_gateway` and zero-fee enforcement. |
| `ObibaTongoVault` | `contracts/src/tongo_vault.cairo` | Admin-gated ledger factory and ERC-20 vault enforcing `known_tongo` callers, per-ledger backing isolation, exact balance deltas, and reentrancy protection. |
| `tongo_verifier` | `contracts/src/tongo_verifier.cairo` | Native Cairo Stark-curve SHE proof, bit/range proof, audit proof, and canonical scalar verification. |
| `ObibaShieldedPool` | `contracts/src/shielded_pool.cairo` | 8-slot fixed-denomination Semaphore ingress with nullifier replay protection, underfilled refunds, and delayed payer reclaims that remain open during halts. |
| `ObibaPersonalAccount` | `contracts/src/personal_account.cairo` | SRC-6 personal smart account supporting Stark ECDSA and on-chain W3C WebAuthn (P-256), delayed guardian recovery with owner veto, and direct-ledger anti-bypass. |
| `ObibaBusinessAccount` | `contracts/src/business_account.cairo` | Isolated business treasury (`class = 2`) with bitmap RBAC (`ADMIN`, `MAKER`, `CHECKER`, `VIEWER`, `PAUSER`), proposal expiry, `calldata_hash` checks, and spender restrictions. |
| `ObibaComplianceRegistry` | `contracts/src/compliance_registry.cairo` | Timelocked auditor key rotation with immutable epoch history, purpose-scoped revocable disclosures (7-day cap for Support, 90-day max), credentials, and hash-only access logs. |
| `Groth16VerifierBN254` | `verifier/src/groth16_verifier.cairo` | Garaga v1.1.0 BN254 Groth16 verifier for depth-3 Semaphore membership proofs, using packed 96-bit limbs to fit Starknet class constant limits. |

---

## Security & governance design

| Control | On-chain enforcement |
|--|--|
| **Strict accounting** | Exact `before`/`after` ERC-20 balance deltas across gateway, vault, and recipient reject fee-on-transfer tokens, callback leaks, and `fee_to_sender != 0`. |
| **Separation of duties** | 8 bitmask roles (`OWNER`, `GOV_CHECKER`, `SECURITY_ADMIN`, `OPS_ADMIN`, `SUPPORT`, `COMPLIANCE`, `ATTESTER`, `RELAYER`) with enforced conflict checks (`roles.cairo`). |
| **2-party timelocked changes** | Upgrades, role grants, cap updates, auditor rotations, and pool authorizations require proposal, distinct checker approval, and timelock expiry. |
| **Granular circuit breakers** | 6 independent pause flags (`DEPOSITS`, `TRANSFERS`, `WITHDRAWALS`, `PUBLIC_TRANSFERS`, `KEY_OPS`, `SHIELDED`); revocations, refunds, and delayed reclaims stay reachable. |
| **Immutable account classes** | Personal (`1`) and Business (`2`) classes cannot be mutated after admission; business treasuries restrict `ERC-20.approve` to the gateway or allowlisted pools. |

---

## Build and test

Requires **Scarb 2.22.0** (Cairo 2.22.0 / Sierra 1.10.0).

```bash
cd contracts
scarb test
scarb --release build
```

To build the BN254 Groth16 Semaphore verifier (fetches Garaga `v1.1.0`):

```bash
cd verifier
scarb build
```

The Cairo test suite (`contracts/src/tests.cairo` and `contracts/src/tests_phase2.cairo`) covers **84 unit, adversarial, and stateful-invariant tests** — including real Tongo v2 SHE/range/audit proofs, 16 ledger bypass/fee/vault attack scenarios, 6-decimal USDC lifecycle flows, real Chromium WebAuthn P-256 assertions, business treasury cap/threshold checks, and a 100-step multi-day conservation fuzz test.

---

## Starknet Sepolia deployment

All 7 release classes are declared and deployed live on Starknet Sepolia (`SN_SEPOLIA`), configured for Circle Native USDC (`0x0512feac6339ff7889822cb5aa2a86c848e9d392bb0e3e237c008674feed8343`, 6 decimals, confidential unit rate `1000` = `0.001 USDC`, `bit_size = 32`).

| Contract | Sepolia Address | Class Hash |
|--|--|--|
| Circle Native USDC | `0x0512feac6339ff7889822cb5aa2a86c848e9d392bb0e3e237c008674feed8343` | `0x78a357382d29a07ab7e32c5ce3ffae20021abee67c353b8885737b1d643eac9` |
| Garaga Semaphore Verifier | `0x36898f647ac18579a25a5044a06d3e7d5b207dc1513721acc239ca7eeb6e465` | `0x13884f25f6d63f02eba8271ebb094b515efd5076a8691bd78efb7b9059ec14a` |
| `ObibaTongoVault` | `0x3fd733e73efdd8df3a256f9a1ccce5f32f4090b51cc3683bfeaea3d934a6420` | `0xa93975bf160aaa64cf8afe6541fc93c0fc97fbcdd86344cafcf4a9ee4d4357` |
| `ObibaTongoLedger` | `0x5125e8d06875b9bc8d86eff48a0c047cdfa7b33a2eb5a2f3bfe1e0286e5b605` | `0x2b6db3594749b746faf762453d6822f9c4c284d9d7db0b19298b7b3f925863b` |
| `ObibaPrivacyGateway` | `0x394e0a4fbcc13c41e316f211f540fb50b653e42e20610daddae287edf7e2f61` | `0x4457370898bc92af2fef8e825d7539df1d9d0afadd35decbd98d1a2bd464e8` |
| `ObibaShieldedPool` | `0xeae8e64b775146d213d06868ad6b64b164bdb8c545728298cf393b9f6df4de` | `0x4092d98f3b675cb9b56b44d03542736fa702b3efd017c60455addc9fd0344e` |
| `ObibaComplianceRegistry` | `0x605d2fe43805cdde3d2139904377490a1c4b82abc347c335f6b43e57b8588b9` | `0x56f4ff3bb412431be36c72ee56beea0dc229c51b4c93e31d159333117969350` |
| `ObibaPersonalAccount` | `0x754d986250c345e087637c0ba2913af4e3ef9890cf3320f5193c6c2d6b665f1` | `0x70aecf0307aa835a8bd356fd8790e90c164c5e1fb795e6ef080362c3cc346f` |
| `ObibaBusinessAccount` | `0x6c481af6ddce5ea2b3cc9cd068327360f261ae276b89ca2df99af80f3335e8f` | `0x63dafb6f5c0ae49f192ca2356244214565ed2b5f3785abb9e04e726fee73a54` |

<details>
<summary>Compiled release classes (SN_SEPOLIA)</summary>

| Contract | Sierra Felts | Class Hash | Compiled Class Hash |
|--|--:|--|--|
| `ObibaTongoVault` | 3,348 | `0xa93975bf160aaa64cf8afe6541fc93c0fc97fbcdd86344cafcf4a9ee4d4357` | `0x5dcad04516d2a9d265b03ec213920c8034b0995da46e926ffdcd5931ff0ce0e` |
| `ObibaTongoLedger` | 14,712 | `0x2b6db3594749b746faf762453d6822f9c4c284d9d7db0b19298b7b3f925863b` | `0x8f29f2d983937e293376a59086e05edc625651b4d7379040ec81ca92465ca7` |
| `ObibaPrivacyGateway` | 17,655 | `0x4457370898bc92af2fef8e825d7539df1d9d0afadd35decbd98d1a2bd464e8` | `0x57bdcaf02b5f1b28b6802f77027ae44c584a0abab950bda5de26904140f438b` |
| `ObibaShieldedPool` | 11,195 | `0x4092d98f3b675cb9b56b44d03542736fa702b3efd017c60455addc9fd0344e` | `0x717fb5c1d103c34410b9d9ae22d3f06cef6afb3d908327cba4bf32771c67a46` |
| `ObibaPersonalAccount` | 11,088 | `0x70aecf0307aa835a8bd356fd8790e90c164c5e1fb795e6ef080362c3cc346f` | `0x7806ca28c13617e026f3c83bdfc3fc857cd1408fbded994ef4f9994e130efbd` |
| `ObibaBusinessAccount` | 9,445 | `0x63dafb6f5c0ae49f192ca2356244214565ed2b5f3785abb9e04e726fee73a54` | `0x67a78a15a1c99ba2b35d81ffb42e067177dba9b8a42264c929041612971971f` |
| `ObibaComplianceRegistry` | 7,398 | `0x56f4ff3bb412431be36c72ee56beea0dc229c51b4c93e31d159333117969350` | `0x1bf040af77a5f25cd6c653ee3129645fd4acc59bd8be196c4ed6e800738f6ff` |

</details>

> Testnet release. Production deployment requires multisig/HSM role custody, raised timelock and recovery delays, and independent third-party review.

---

## Built on

- [Tongo](https://github.com/fatlabsxyz/tongo) by FatSolutions — Stark-curve ElGamal confidential balance model and SHE proof system, adapted into Obiba's caller-gated ledger and vault.
- [Garaga](https://github.com/keep-starknet-strange/garaga) by Keep Starknet Strange — BN254 pairing and Groth16 verification in Cairo.
- [Semaphore](https://semaphore.pse.dev/) — zero-knowledge group membership protocol powering `ObibaShieldedPool`.
- [Starknet & Cairo](https://www.starknet.io/) — native account abstraction, secp256r1 verification, and Sierra/CASM execution.
