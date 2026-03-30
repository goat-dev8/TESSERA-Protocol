# TESSERA Protocol — System Architecture

---

## Overview

TESSERA is a three-layer encrypted credential protocol built on Fhenix CoFHE. It introduces **double-blind verification** — a novel pattern where both the user's credential AND the protocol's verification threshold are encrypted, and the comparison produces only an encrypted boolean result decryptable exclusively by the querying party.

The architecture separates concerns into: **Credential Layer** (encrypted storage + user ACL), **Verification Layer** (double-blind FHE comparison engine), and **Market Layer** (fees, issuance, governance).

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                │
│                                                                      │
│  ┌───────────────┐   ┌──────────────────┐   ┌────────────────────┐  │
│  │ Credential     │   │ External Protocol│   │ Credential Issuer  │  │
│  │ Owner dApp     │   │ (DeFi/DAO/etc)   │   │ (Bank/KYC/etc)     │  │
│  │                │   │                  │   │                    │  │
│  │ @cofhe/sdk     │   │ @cofhe/sdk       │   │ @cofhe/sdk         │  │
│  │ encrypt creds  │   │ encrypt threshold│   │ issue encrypted    │  │
│  │ decrypt own    │   │ decrypt result   │   │ credentials        │  │
│  └──────┬────────┘   └────────┬─────────┘   └────────┬───────────┘  │
│         │                     │                       │              │
└─────────┼─────────────────────┼───────────────────────┼──────────────┘
          │                     │                       │
          ▼                     ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      SMART CONTRACT LAYER                            │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    TesseraVault.sol                            │  │
│  │  - depositCredential(type, InEuint64 encValue)                │  │
│  │  - updateCredential(type, InEuint64 newValue)                 │  │
│  │  - revokeCredential(type)                                     │  │
│  │  - getCredential(user, type) → euint64 [internal]             │  │
│  │  - Storage: mapping(address => mapping(string => euint64))    │  │
│  │  - ACL: FHE.allowThis() + FHE.allow(user)                    │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │               TesseraVerifier.sol (CORE ENGINE)               │  │
│  │  - verifyGTE(user, type, InEuint64 encThreshold) → ebool      │  │
│  │  - verifyLTE(user, type, InEuint64 encThreshold) → ebool      │  │
│  │  - verifyEQ(user, type, InEuint64 encThreshold)  → ebool      │  │
│  │  - verifyRange(user, type, encMin, encMax)        → ebool      │  │
│  │  - verifyComposite(user, types[], thresholds[], ops[]) → ebool│  │
│  │                                                                │  │
│  │  DOUBLE-BLIND LOGIC:                                           │  │
│  │    threshold = FHE.asEuint64(encThreshold)   // from protocol  │  │
│  │    credential = vault.getCredential(user, type) // from user   │  │
│  │    result = FHE.gte(credential, threshold)   // on ciphertext  │  │
│  │    FHE.allow(result, msg.sender)             // only caller    │  │
│  │                                                                │  │
│  │  Neither credential value NOR threshold is ever plaintext.     │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                  TesseraRegistry.sol                           │  │
│  │  - registerCredentialType(name, description, range)            │  │
│  │  - authorizeIssuer(type, issuerAddress)                        │  │
│  │  - deactivateType(type)                                       │  │
│  │  - getTypeMetadata(type) → public schema                      │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                  TesseraMarket.sol                             │  │
│  │  - payForVerification(user, type) → escrow fees               │  │
│  │  - claimEarnings() → user + issuer withdraw                   │  │
│  │  - Fee split: User 40% | Treasury 40% | Issuer 20%           │  │
│  │  - Privara integration for stablecoin settlement              │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                  TesseraToken.sol ($TESS FHERC20)              │  │
│  │  - Encrypted balances for all holders                         │  │
│  │  - Transfer, approve, allowance — all on ciphertext           │  │
│  │  - Governance + staking + payment utility                     │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │              ICredentialGate.sol (Interface)                   │  │
│  │  - Universal interface for external protocol integration      │  │
│  │  - verifyGTE / verifyLTE / verifyEQ / verifyRange             │  │
│  │  - Three-line integration for any smart contract              │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
          │                     │                       │
          ▼                     ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    FHENIX CoFHE COPROCESSOR                          │
│                                                                      │
│  ┌──────────┐  ┌──────────────┐  ┌────────────────┐  ┌──────────┐  │
│  │ Task     │  │  ZK          │  │   Threshold    │  │  CT      │  │
│  │ Manager  │  │  Verifier    │  │   Network      │  │ Registry │  │
│  │          │  │              │  │   (5-node MPC)  │  │          │  │
│  └──────────┘  └──────────────┘  └────────────────┘  └──────────┘  │
│                                                                      │
│  Executes FHE.gte(), FHE.lte(), FHE.eq() on ciphertext.            │
│  Returns encrypted boolean via threshold decryption.                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## The Double-Blind Innovation

Traditional credential verification is one-directional:

```
TRADITIONAL (ZK Proofs):
  User knows threshold → constructs proof → protocol verifies
  Problem: Protocol's threshold is PUBLIC. Competitors see your risk appetite.

TESSERA (Double-Blind FHE):
  User submits encrypted credential
  Protocol submits encrypted threshold
  Contract computes FHE.gte(encrypted, encrypted) → ebool
  Neither value is EVER plaintext
  
  Result: User doesn't know the threshold. Protocol doesn't know the credential.
          Only the boolean "eligible / not eligible" is produced.
```

This is architecturally impossible without FHE. Zero-knowledge proofs require the prover (user) to know the verification condition (threshold) in order to construct the proof. In TESSERA, neither party knows the other's value — the comparison happens entirely in ciphertext space.

---

## Credential Lifecycle

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   DEPOSIT    │────▶│   STORED     │────▶│   VERIFIED   │────▶│  EARN FEES   │
│              │     │              │     │              │     │              │
│ User encrypts│     │ euint64 on   │     │ Protocol runs│     │ User earns   │
│ credential   │     │ chain as     │     │ FHE.gte()    │     │ per-query    │
│ client-side  │     │ ciphertext   │     │ comparison   │     │ revenue      │
│              │     │ handle       │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
       │                    │                    │                    │
 cofhe.encrypt()    FHE.allowThis()      FHE.gte() → ebool    claimEarnings()
                    FHE.allow(user)      FHE.allow(caller)
```

---

## Composite Verification

Wave 3 adds multi-credential composite proofs:

```solidity
// Verify: credit_score ≥ 700 AND income ≥ 50000 AND kyc_status = 1
function verifyComposite(
    address user,
    string[] calldata types,      // ["credit_score", "income", "kyc_status"]
    InEuint64[] calldata thresholds, // [enc(700), enc(50000), enc(1)]
    ComparisonOp[] calldata ops   // [GTE, GTE, EQ]
) external returns (ebool) {
    ebool combined = FHE.asEbool(true);
    
    for (uint i = 0; i < types.length; i++) {
        euint64 cred = vault.getCredential(user, types[i]);
        euint64 thresh = FHE.asEuint64(thresholds[i]);
        
        ebool check;
        if (ops[i] == ComparisonOp.GTE) check = FHE.gte(cred, thresh);
        if (ops[i] == ComparisonOp.LTE) check = FHE.lte(cred, thresh);
        if (ops[i] == ComparisonOp.EQ)  check = FHE.eq(cred, thresh);
        
        combined = FHE.and(combined, check);
    }
    
    FHE.allow(combined, msg.sender);
    return combined;
}
```

A single call verifies three encrypted credentials against three encrypted thresholds — 6 ciphertext values, zero plaintext, one boolean output.

---

## Encrypted Reputation Accumulation

Wave 3 also introduces portable on-chain reputation:

```solidity
// Protocol reports positive interaction with user
function reportPositive(address user) external onlyIntegrator {
    euint64 currentRep = vault.getCredential(user, "reputation");
    euint64 increment = FHE.asEuint64(1);
    FHE.allowThis(increment);
    
    euint64 newRep = FHE.add(currentRep, increment);
    FHE.allowThis(newRep);
    FHE.allow(newRep, user);
    
    vault.setCredential(user, "reputation", newRep);
}
```

Reputation accumulates on-chain as encrypted state. The user knows their own score. Protocols can verify "reputation ≥ X" via double-blind comparison. Nobody else can see the raw number.

---

## Access Control Model

| Data | Who can decrypt | FHE primitive |
|------|----------------|---------------|
| User's credential value | User only | `FHE.allow(handle, user)` |
| Credential for computation | TESSERA contract | `FHE.allowThis(handle)` |
| Protocol's threshold | NEVER stored | Ephemeral — used once in comparison |
| Verification result (ebool) | Querying protocol only | `FHE.allow(result, msg.sender)` |
| Raw credentials | NEVER public | No `FHE.allowPublic()` on credentials |

### Security Invariants

1. **Credential values never public** — `FHE.allowPublic()` is never called on credential handles
2. **Thresholds are ephemeral** — protocol's threshold exists only for the duration of the FHE comparison, never stored
3. **Results are caller-exclusive** — only `msg.sender` receives `FHE.allow()` on the ebool result
4. **Cross-query isolation** — two protocols querying the same credential get independent ebool handles
5. **Gas side-channel resistance** — FHE.gte() uses identical gas regardless of outcome (true/false)

---

## Integration Patterns

### Pattern 1: DeFi Lending Gate
```solidity
ebool eligible = tessera.verifyGTE(borrower, "credit_score", encMinScore);
euint64 loan = FHE.select(eligible, requestedAmount, zero);
```

### Pattern 2: DAO Membership Gate
```solidity
ebool member = tessera.verifyGTE(voter, "governance_participation", encMinActivity);
euint64 weight = FHE.select(member, FHE.asEuint64(1), FHE.asEuint64(0));
```

### Pattern 3: KYC Compliance Gate
```solidity
ebool verified = tessera.verifyEQ(user, "kyc_status", encVerifiedCode);
// Proceed only if KYC is verified — without seeing KYC documents
```

### Pattern 4: Insurance Risk Gate
```solidity
ebool acceptable = tessera.verifyLTE(applicant, "risk_score", encMaxRisk);
euint64 premium = FHE.select(acceptable, standardRate, highRate);
```

---

## 5-Wave Roadmap

| Wave | Focus | Key Deliverable | New FHE Capabilities |
|------|-------|-----------------|---------------------|
| **1** | Foundation | Architecture, whitepaper, specs | Design phase |
| **2** | Core Protocol | Vault + Verifier + Demo integration | `gte`, `lte`, `eq`, `allow`, `allowThis` |
| **3** | Composability | Composite proofs + Reputation | `and`, `or`, `not`, `add` |
| **4** | Institutional | KYC-as-a-service + Batch verification | `publishDecryptResult`, `eaddress` |
| **5** | Universal | Cross-chain + SDK + Marketplace | Cross-chain messaging |

---

## Why This Architecture Requires FHE

The double-blind verification engine is the core innovation. It requires computing a comparison (`≥`, `≤`, `=`) on two values that are BOTH encrypted — one from the user (credential) and one from the protocol (threshold). The output is an encrypted boolean.

No other cryptographic primitive achieves this:

- **ZK**: The prover must know the threshold to construct the proof. One side is always exposed.
- **MPC**: Both parties must be online and engaged in an interactive protocol for every single verification.
- **TEE**: Values are decrypted inside the enclave. Hardware trust is required.
- **Commit-Reveal**: The reveal phase exposes the committed value. Privacy is temporary.

FHE is the only technology where two encrypted values can be compared without either being decrypted, producing an encrypted result that only the authorized party can read. This is the mathematical foundation of TESSERA.
