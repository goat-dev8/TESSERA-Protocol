# TESSERA Protocol — Encrypted Credential Infrastructure

### *"Your proof exists. Your data doesn't."*

---

> In ancient Rome, a **tessera** was a small tablet carried as a token of identity — a credential. TESSERA Protocol brings this concept on-chain with FHE: your credentials exist as encrypted state, provable to any protocol, readable by no one.

---

## The Problem

Every meaningful action in Web3 requires trust in identity attributes: lending protocols need to know creditworthiness, DAOs need to verify membership eligibility, compliance systems need KYC status, insurance protocols need risk profiles. Today, these checks require exposing raw personal data — credit scores, income levels, identity documents, transaction histories — to every protocol that asks.

This creates three critical failures:

**1. Over-exposure.** A user applying for an undercollateralized loan must reveal their exact credit score, income, and financial history. The lending protocol, its operators, and anyone reading on-chain state can see these values permanently.

**2. Non-composability.** Every protocol builds its own credential verification from scratch. A user verified on one lending platform must re-verify on every other platform. There is no shared credential layer.

**3. One-directional privacy.** Even in privacy-focused protocols, only the user's data is hidden. The protocol's own verification thresholds (minimum credit score, income floor, risk appetite) are public — exposing competitive strategy to the market.

FHE solves all three simultaneously. Credentials are stored as encrypted ciphertext. Verification compares two encrypted values — the user's credential AND the protocol's threshold — and returns only an encrypted boolean. Neither side reveals their number.

---

## How TESSERA Works

TESSERA is a three-layer credential infrastructure:

### Layer 1: Encrypted Credential Vault

Users deposit encrypted credentials through the TESSERA dApp. Each credential is encrypted client-side using the CoFHE SDK before submission. On-chain, every credential exists as a `euint64` ciphertext handle.

Supported credential types:
- **Financial**: Credit score, income level, net worth, debt-to-income ratio
- **Identity**: Age, jurisdiction code, KYC verification level, accreditation status
- **Behavioral**: Governance participation count, protocol interaction history, repayment record
- **Custom**: Any uint64-representable attribute defined by ecosystem partners

Access control follows Fhenix ACL patterns:
- `FHE.allowThis(handle)` — the TESSERA contract can use the credential for verification
- `FHE.allow(handle, user)` — only the user can decrypt their own credential
- Raw credential values are **never** granted public access

### Layer 2: Double-Blind Verification Engine

The core innovation. When an external protocol needs to verify a user's credential, BOTH sides submit encrypted values:

```
EXTERNAL PROTOCOL                    TESSERA CONTRACT                    USER
─────────────────                    ────────────────                    ────
                                                                         
"Is this user's credit              User's credit score stored          Credential deposited
 score ≥ our threshold?"            as euint64 (encrypted)              earlier as euint64
                                                                         
Submit encrypted threshold ────────▶                                    
  InEuint64(threshold)              Convert to euint64 handle           
                                                                         
                                    FHE.gte(                            
                                      userCredential,  // encrypted     
                                      protocolThreshold // encrypted    
                                    ) → ebool                           
                                                                         
                                    FHE.allow(result, protocol)         
                                                                         
◀─────────────── ebool result       Neither value revealed.             
                                    Only the boolean.                   
Protocol decrypts:                                                      
  true = eligible                                                       
  false = not eligible                                                  
                                                                         
Protocol's threshold:                                                   
  NEVER revealed to user                                                
User's score:                                                           
  NEVER revealed to protocol                                            
```

This is **double-blind verification** — neither the user's credential value NOR the protocol's threshold is revealed to the other party. The only output is an encrypted boolean, decryptable exclusively by the querying protocol.

This cannot exist without FHE:
- **ZK proofs**: The user must know the threshold to construct a proof. The protocol's criteria become public.
- **MPC**: Both parties must be online simultaneously for every verification.
- **TEE**: Raw data exists in plaintext inside the hardware enclave.
- **FHE**: Compares two ciphertexts. Neither side decrypts. Only the boolean result is produced.

### Layer 3: Composable Verification Interface

TESSERA exposes a universal `ICredentialGate` interface that any smart contract can call:

```solidity
interface ICredentialGate {
    /// @notice Verify a user's encrypted credential against an encrypted threshold
    /// @param user The address being verified
    /// @param credentialType The type identifier (e.g., "credit_score")
    /// @param encThreshold Encrypted threshold from the querying protocol
    /// @return ebool Encrypted result — only caller can decrypt
    function verifyGTE(
        address user,
        string calldata credentialType,
        InEuint64 calldata encThreshold
    ) external returns (ebool);
    
    function verifyLTE(
        address user,
        string calldata credentialType,
        InEuint64 calldata encThreshold
    ) external returns (ebool);
    
    function verifyEQ(
        address user,
        string calldata credentialType,
        InEuint64 calldata encThreshold
    ) external returns (ebool);
}
```

Any DeFi protocol, DAO, marketplace, or compliance system can integrate TESSERA with a single contract call. The integration is three lines of Solidity:

```solidity
ICredentialGate tessera = ICredentialGate(TESSERA_ADDRESS);
ebool eligible = tessera.verifyGTE(borrower, "credit_score", encMinScore);
// Use FHE.select(eligible, approveAmount, zero) for conditional logic
```

---

## Smart Contract Architecture

### TesseraVault.sol — Credential Storage

The primary storage contract. Users deposit encrypted credentials organized by type.

```solidity
// Storage model
mapping(address => mapping(string => euint64)) private credentials;
// user => credentialType => encrypted value

// Key functions
function depositCredential(
    string calldata credentialType,
    InEuint64 calldata encValue
) external;

function updateCredential(
    string calldata credentialType,
    InEuint64 calldata encValue
) external;

function revokeCredential(
    string calldata credentialType
) external;
```

**FHE operations**:
- `FHE.asEuint64(InEuint64)` — convert encrypted input to persistent handle
- `FHE.allowThis(handle)` — contract retains compute access
- `FHE.allow(handle, msg.sender)` — user retains decrypt access
- `FHE.isInitialized(handle)` — validate credential exists

### TesseraVerifier.sol — Double-Blind Verification Engine

The core computation contract. Receives verification requests and executes FHE comparisons.

```solidity
struct VerificationRequest {
    address user;
    address requester;
    string  credentialType;
    ebool   result;
    bool    fulfilled;
    uint256 timestamp;
}

// Key functions
function verifyGTE(
    address user,
    string calldata credentialType,
    InEuint64 calldata encThreshold
) external returns (ebool) {
    euint64 credential = vault.getCredential(user, credentialType);
    euint64 threshold = FHE.asEuint64(encThreshold);
    FHE.allowThis(threshold);
    
    ebool result = FHE.gte(credential, threshold);
    FHE.allow(result, msg.sender); // Only requester can decrypt
    
    return result;
}

function verifyLTE(...) external returns (ebool) { ... }
function verifyEQ(...) external returns (ebool) { ... }
function verifyRange(...) external returns (ebool) { ... }
```

**FHE operations**:
- `FHE.gte(euint64, euint64) → ebool` — greater-than-or-equal comparison on ciphertext
- `FHE.lte(euint64, euint64) → ebool` — less-than-or-equal comparison on ciphertext
- `FHE.eq(euint64, euint64) → ebool` — equality check on ciphertext
- `FHE.and(ebool, ebool) → ebool` — combine multiple verification results
- `FHE.allow(ebool, address)` — grant decrypt access on result to requester
- `FHE.select(ebool, euint64, euint64)` — conditional execution based on verification

### TesseraRegistry.sol — Credential Type Management

Manages the registry of recognized credential types, their issuers, and validation rules.

```solidity
struct CredentialType {
    string  name;           // e.g., "credit_score"
    string  description;    // e.g., "FICO-equivalent credit score (300-850)"
    address issuer;         // authorized issuer address
    uint64  minRange;       // minimum valid value
    uint64  maxRange;       // maximum valid value
    bool    active;
}

function registerCredentialType(...) external onlyAdmin;
function authorizeIssuer(string credentialType, address issuer) external;
function deactivateType(string credentialType) external;
```

### TesseraMarket.sol — Fee Distribution

Handles payment for verification queries. Protocols pay per verification; users earn a share for making their credentials available.

```solidity
// Fee structure
uint256 public verificationFee;      // per-query fee
uint256 public userShare = 4000;     // 40% to credential owner
uint256 public protocolShare = 4000; // 40% to TESSERA treasury
uint256 public issuerShare = 2000;   // 20% to credential issuer

function payForVerification(address user, string credentialType) external payable;
function claimEarnings() external;
```

### TesseraToken.sol — $TESS FHERC20

Governance and utility token with encrypted balances. Used for verification fees, staking, and protocol governance.

---

## FHE Operations Matrix

| Operation | Contract | Purpose |
|-----------|----------|---------|
| `FHE.asEuint64(InEuint64)` | TesseraVault | Convert encrypted input to handle |
| `FHE.asEuint64(uint64)` | TesseraVerifier | Create encrypted constants |
| `FHE.gte(a, b) → ebool` | TesseraVerifier | Greater-than-or-equal comparison |
| `FHE.lte(a, b) → ebool` | TesseraVerifier | Less-than-or-equal comparison |
| `FHE.eq(a, b) → ebool` | TesseraVerifier | Equality check |
| `FHE.and(a, b) → ebool` | TesseraVerifier | Combine multiple checks |
| `FHE.or(a, b) → ebool` | TesseraVerifier | Alternative condition |
| `FHE.not(a) → ebool` | TesseraVerifier | Negate condition |
| `FHE.select(cond, a, b)` | External integrators | Conditional execution |
| `FHE.add(a, b)` | TesseraVault | Reputation accumulation |
| `FHE.allowThis(handle)` | All contracts | Retain compute access |
| `FHE.allow(handle, addr)` | All contracts | Grant decrypt access |
| `FHE.allowSender(handle)` | TesseraVault | Grant depositor access |
| `FHE.isInitialized(handle)` | TesseraVault | Validate credential exists |

**Total: 14 distinct FHE operations**

---

## Data Flow — Complete Verification Lifecycle

```
PHASE 1: CREDENTIAL DEPOSIT
──────────────────────────────
User encrypts credential in browser:
  cofhe.encryptInputs([Encryptable.uint64(780n)])  // credit score
    ↓
User calls TesseraVault.depositCredential("credit_score", encValue)
    ↓
Contract: FHE.asEuint64(encValue) → euint64 handle
          FHE.allowThis(handle)         // contract can use for verification
          FHE.allow(handle, msg.sender)  // user can decrypt own credential
    ↓
Credential stored. On-chain: only ciphertext handle visible.


PHASE 2: DOUBLE-BLIND VERIFICATION
──────────────────────────────────────
External lending protocol encrypts threshold in browser:
  cofhe.encryptInputs([Encryptable.uint64(700n)])  // minimum credit score
    ↓
Protocol calls TesseraVerifier.verifyGTE(userAddr, "credit_score", encThreshold)
    ↓
Contract: threshold = FHE.asEuint64(encThreshold)
          credential = vault.getCredential(user, "credit_score")
          result = FHE.gte(credential, threshold)  // 780 ≥ 700? → true
          FHE.allow(result, msg.sender)  // only the protocol can decrypt
    ↓
Result: ebool (encrypted boolean). Neither 780 nor 700 was ever plaintext.


PHASE 3: RESULT CONSUMPTION
──────────────────────────────
Protocol decrypts result:
  cofhe.decryptForView(resultHash, FheTypes.Bool).execute()
    ↓
Result: true (user is eligible)
    ↓
Protocol uses result in lending logic:
  euint64 loanAmount = FHE.select(eligible, requestedAmount, zero);
```

---

## Threat Model

| Threat | Mitigation |
|--------|-----------|
| **Protocol sees user's credential value** | IMPOSSIBLE — protocol receives only ebool, never euint64 |
| **User sees protocol's threshold** | IMPOSSIBLE — threshold is encrypted InEuint64, never in user's ACL |
| **Third party reads verification result** | Only the querying protocol has FHE.allow on the ebool result |
| **Credential forgery** | Credential types require authorized issuers; unauthorized deposits rejected |
| **Replay verification** | Per-request nonce + unique ebool handles prevent reuse |
| **Block explorer exposes credentials** | All storage is ciphertext — explorer shows only handle hashes |
| **Gas side-channel** | FHE.gte() uses constant gas regardless of true/false outcome |
| **Timing attack on boolean** | FHE.select() executes both branches identically |

---

## Why FHE Is Required

| Alternative | Why It Fails for TESSERA |
|-------------|------------------------|
| **Zero-Knowledge Proofs** | User must know the threshold to construct the proof. Protocol's criteria become public. ZK is one-directional privacy — TESSERA needs DOUBLE-BLIND. |
| **Multi-Party Computation** | Both user and protocol must be online simultaneously. Credential verification must be asynchronous — users deposit once, protocols verify any time. |
| **Trusted Execution Environments** | Raw credential values exist in plaintext inside the enclave. Hardware exploits (side-channel, voltage glitching) compromise all credentials. |
| **Commit-Reveal Schemes** | Reveal phase exposes the credential. Privacy is temporary, not permanent. |
| **FHE** | Both values remain encrypted throughout. Comparison produces encrypted boolean. Neither side decrypts. Asynchronous. No hardware trust. Permanent privacy. |

Remove FHE from TESSERA and the double-blind verification engine cannot function. The product's core value proposition is mathematically dependent on homomorphic operations over encrypted operands.

---

## 5-Wave Strategic Roadmap

### Wave 1 — Foundation: Architecture & Documentation (CURRENT)
Complete protocol architecture design. Credential vault specification. Double-blind verification engine design. Interface definitions (ICredentialGate). Access control model. Threat analysis. FHE operations matrix. Five-wave roadmap. Technical whitepaper.

### Wave 2 — Core Protocol: Credential Vault & Verification
Deploy TesseraVault and TesseraVerifier on Arbitrum Sepolia. Implement basic credential types (credit_score, income_level, age, kyc_status). Build frontend dApp for credential deposit and self-decrypt. Create demo integration: a sample lending contract that gates borrowing behind TESSERA verification. End-to-end test suite with CoFHE mock environment.

### Wave 3 — Composite Proofs & Reputation
Multi-credential verification: combine multiple checks with `FHE.and()` / `FHE.or()` (e.g., "credit_score ≥ 700 AND income ≥ 50000 AND kyc_status = verified"). Encrypted reputation accumulation using `FHE.add()` — protocols report positive/negative interactions that accumulate as encrypted reputation score. Reputation portability across protocols. Credential refresh mechanism for time-sensitive attributes.

### Wave 4 — Institutional: KYC-as-a-Service
Institutional credential issuance (banks, identity providers issue encrypted credentials directly). Encrypted compliance verification for regulated entities. Selective disclosure interface for auditors (time-bounded, scoped decrypt grants via `FHE.allow()`). Batch verification for bulk credential checks. Integration with Privara for compliant payment gating.

### Wave 5 — Universal: Cross-Chain Credential Network
Cross-chain credential portability (Ethereum, Arbitrum, Base, Optimism). Credential marketplace where users monetize anonymized verification access. TESSERA SDK for third-party developers. Enterprise REST API for Web2 credential consumers. Decentralized governance via encrypted $TESS voting.

---

## Integration Example — DeFi Lending

A lending protocol wants to offer undercollateralized loans to users with credit scores above their private threshold:

```solidity
contract PrivateLending {
    ICredentialGate tessera;
    
    function requestLoan(uint256 amount) external {
        // Protocol encrypts its own threshold (competitors can't see it)
        InEuint64 memory encMinScore = /* encrypted 700 */;
        
        // Double-blind verification
        ebool eligible = tessera.verifyGTE(msg.sender, "credit_score", encMinScore);
        
        // Conditional loan approval on encrypted boolean
        euint64 encAmount = FHE.asEuint64(amount);
        euint64 zero = FHE.asEuint64(0);
        euint64 approved = FHE.select(eligible, encAmount, zero);
        
        // If eligible: loan approved at requested amount
        // If not eligible: loan amount = 0 (silent rejection)
        // No information leaked about score or threshold
    }
}
```

**Three lines of integration.** Any protocol. Any credential type. Double-blind by default.

---

## Token Economics ($TESS)

| Mechanism | Flow |
|-----------|------|
| **Verification fees** | Protocol pays $TESS per query → User 40%, Treasury 40%, Issuer 20% |
| **Issuer staking** | Credential issuers stake $TESS to authorize — slashed on bad issuance |
| **Governance** | $TESS holders vote on credential types, fee parameters, and issuer approval |
| **Encrypted balances** | All $TESS holdings are FHERC20 encrypted |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Encryption** | Fhenix CoFHE (FHE.sol) |
| **Smart Contracts** | Solidity 0.8.25 |
| **Client SDK** | @cofhe/sdk, @cofhe/react |
| **Frontend** | React 18, TypeScript, Vite |
| **Payment Rails** | Privara SDK / ReineiraOS |
| **Chain** | Arbitrum Sepolia |
| **Token** | FHERC20 ($TESS) |

---

## Vision

TESSERA creates a world where identity verification never requires data exposure. Every credential check — from credit scores to KYC status to governance eligibility — happens on encrypted state where neither side reveals their numbers. The protocol transforms identity from a liability that must be exposed into an asset that proves itself silently.

Your proof exists. Your data doesn't.
