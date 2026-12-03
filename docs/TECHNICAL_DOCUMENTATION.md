# Technical Documentation — Blockchain Certificate Verification System

**Repository:** <https://github.com/janhvibankar/blockchain-certificate-verification>  
**Target Contract:** `CertificateVerification` ([contracts/CertificateVerification.sol](../contracts/CertificateVerification.sol))  
**Frontend Entry:** [frontend/index.html](../frontend/index.html)

---

## 1. Introduction

### 1.1 Overview and Purpose
The **Blockchain Certificate Verification System** is a decentralized application (DApp) prototype designed to issue, store, verify, and revoke academic certificate records on an Ethereum-compatible blockchain. Instead of storing certificate records inside a mutable centralized database, an authorized administrator writes certificate metadata and a SHA-256 file fingerprint into a Solidity smart contract.

### 1.2 Problem Definition
Traditional academic verification workflows depend on contacting the issuing institution or trusting centralized web portals. Those workflows suffer from slow turnaround times, administrative overhead, single points of failure, insider tampering risks, and difficulty detecting forged or edited PDF/image certificates.

### 1.3 Objectives and Scope
- **Objectives:**
  - Record immutable certificate metadata and SHA-256 document hashes on-chain.
  - Enforce issuer authorization in smart contract code (`onlyOwner`).
  - Prevent duplicate Certificate IDs from overwriting prior records.
  - Provide public, zero-gas verification of certificate existence, revocation status, and file integrity.
- **Current Scope:** Single-admin issuance/revocation on a local Hardhat Ethereum network (`Chain ID: 31337`) with a vanilla HTML/CSS/JavaScript Single Page Application (SPA).
- **Out of Scope:** Public testnet/mainnet deployment, IPFS file storage, multi-institution RBAC, batch issuance, and automated PDF generation.

### 1.4 Target Users
- **Institute Administrator (`owner`):** Deploys the contract, connects MetaMask, issues certificates, views the Admin Dashboard, and revokes compromised or erroneous certificates.
- **Verifiers (Employers, Universities, Students):** Look up certificates by ID and optionally verify local PDF/PNG/JPG files against the stored SHA-256 hash.

---

## 2. Technology Stack

| Technology | Version Used | Role in This Repository |
|---|---|---|
| **Ethereum / EVM** | EVM target `paris` | Execution environment for immutable contract state and transaction logs |
| **Solidity** | `0.8.19` | Smart contract language (`CertificateVerification.sol`) with optimizer (`runs: 200`) |
| **Hardhat** | `^2.22.0` (`2.29.1` installed) | Compiles contracts, runs local JSON-RPC node, executes deployment and tests |
| **`@nomicfoundation/hardhat-toolbox`** | `^4.0.0` | Bundles Hardhat Ethers (`ethers@6.17.0`), Chai matchers, and Mocha test runner |
| **`dotenv`** | `^16.4.5` (`16.6.1` installed) | Loaded by `hardhat.config.js` to read optional `.env` settings |
| **`ethers.js`** | `6.7.1` (UMD CDN in frontend) | Connects to `window.ethereum` (`BrowserProvider`) or JSON-RPC (`JsonRpcProvider`), encodes/decodes ABI calls |
| **MetaMask** | Browser extension | Holds private keys, exposes `window.ethereum`, prompts user to sign state-changing transactions |
| **HTML5 / CSS3 / JS** | ES6+ | Builds the 5-section SPA without external frontend build tools or frameworks |
| **Web Crypto API** | Browser native | Computes `SHA-256` digests client-side via `crypto.subtle.digest("SHA-256", arrayBuffer)` |
| **Mocha & Chai** | `chai@4.5.0` (via Hardhat) | Executes automated smart contract unit tests in `test/CertificateVerification.js` |

---

## 3. System Architecture

### 3.1 High-Level Component Architecture

```mermaid
flowchart LR
    subgraph Browser["Client Browser (HTTP Origin)"]
        HTML["frontend/index.html & style.css"]
        JS["frontend/app.js"]
        CFG["frontend/contract-config.js (Address + ABI)"]
        WCA["Web Crypto API (SHA-256)"]
        ETH["ethers.js v6.7.1"]
        MM["MetaMask Extension (window.ethereum)"]
    end

    subgraph LocalChain["Local Blockchain Environment"]
        RPC["Hardhat JSON-RPC Node (http://127.0.0.1:8545, Chain ID 31337)"]
        SC["CertificateVerification.sol"]
        STATE["EVM Contract Storage & Event Logs"]
    end

    HTML --> JS
    CFG --> JS
    JS --> WCA
    JS --> ETH
    ETH -->|"Signer (Write TXs)"| MM
    MM -->|"Signed TX"| RPC
    ETH -->|"JsonRpcProvider (Read-Only Fallback)"| RPC
    RPC --> SC
    SC --> STATE
```

### 3.2 End-to-End Execution Flows

#### Certificate Issuance Flow
```mermaid
sequenceDiagram
    actor Admin
    participant UI as "frontend/app.js"
    participant Crypto as "Web Crypto API"
    participant MM as "MetaMask"
    participant SC as "CertificateVerification.sol"

    Admin->>UI: Fill form & upload certificate file
    UI->>Crypto: crypto.subtle.digest("SHA-256", fileBytes)
    Crypto-->>UI: 64-char hex digest
    Admin->>UI: Submit Issue Certificate form
    UI->>UI: Validate non-empty fields & owner/network checks
    UI->>MM: contract.issueCertificate(...) via Signer
    MM-->>Admin: Prompt transaction confirmation
    Admin->>MM: Confirm transaction
    MM->>SC: Broadcast signed TX
    SC->>SC: Verify onlyOwner, non-empty fields, !exists
    SC->>SC: Save Certificate struct, push ID, emit CertificateIssued
    SC-->>UI: Transaction receipt (tx.hash, blockNumber)
    UI-->>Admin: Render issuance receipt box
```

#### Certificate Verification & File Integrity Flow
```mermaid
sequenceDiagram
    actor Verifier
    participant UI as "frontend/app.js"
    participant SC as "CertificateVerification.sol"
    participant Crypto as "Web Crypto API"

    Verifier->>UI: Enter Certificate ID & click Verify
    UI->>SC: verifyCertificate(certId) [view call]
    SC-->>UI: (status: 0|1|2, message)
    UI->>SC: getCertificate(certId) [view call]
    SC-->>UI: Full Certificate 10-tuple
    UI-->>Verifier: Show VERIFIED / REVOKED / NOT FOUND banner & details
    opt Status == 1 (Active) and file uploaded
        Verifier->>UI: Upload local certificate file
        UI->>Crypto: crypto.subtle.digest("SHA-256", fileBytes)
        Crypto-->>UI: Local SHA-256 hex digest
        UI->>UI: Case-insensitive compare with on-chain certificateHash
        UI-->>Verifier: Show Authentic or Tampered/Mismatch result
    end
```

---

## 4. Smart Contract Documentation

Source file: [contracts/CertificateVerification.sol](../contracts/CertificateVerification.sol)  
Contract name: `CertificateVerification`  
Pragma: `pragma solidity ^0.8.19;`

### 4.1 Data Structures

#### `struct Certificate`
| Field | Solidity Type | Description |
|---|---|---|
| `certificateId` | `string` | Unique identifier (e.g., `"CERT-2026-001"`) |
| `studentName` | `string` | Full name of the recipient |
| `studentEmail` | `string` | Recipient email address |
| `courseName` | `string` | Degree or course name |
| `instituteName` | `string` | Issuing institution name |
| `issueDate` | `string` | Date string (e.g., `"04 September 2026"`) |
| `certificateHash` | `string` | SHA-256 hash of the certificate file |
| `issuer` | `address` | Wallet address (`msg.sender`) that issued the record |
| `revoked` | `bool` | `false` when active, `true` after revocation |
| `exists` | `bool` | Sentinel flag distinguishing issued records from default empty structs |

### 4.2 State Variables
- `address public owner`: Stores the deployer address (`msg.sender` inside `constructor()`).
- `uint256 public totalCertificatesIssued`: Incremented by `1` on each successful `issueCertificate()` call.
- `uint256 public totalCertificatesRevoked`: Incremented by `1` on each successful `revokeCertificate()` call.
- `mapping(string => Certificate) private certificates`: Primary O(1) lookup table from `certificateId` to `Certificate`.
- `string[] private certificateIds`: Ordered list of all issued IDs so the Admin Dashboard can enumerate certificates (since Solidity mappings cannot be iterated).

### 4.3 Events
- `event CertificateIssued(string indexed certificateId, string studentName, address indexed issuer);`
- `event CertificateRevoked(string indexed certificateId, address indexed revokedBy);`

*Note:* In the EVM, `indexed` `string` parameters store the `keccak256` hash of the string in the log topic rather than the cleartext string.

### 4.4 Constructor and Modifiers
- `constructor()`: Sets `owner = msg.sender;`.
- `modifier onlyOwner()`: Executes `require(msg.sender == owner, "Access denied: Only the institute admin can perform this action");` before running the modified function.

### 4.5 Functions Reference

| Function | Visibility & Mutability | Access Control | Parameters | Returns | Internal Behavior & Validation |
|---|---|---|---|---|---|
| `issueCertificate` | `public` | `onlyOwner` | `string _certificateId`, `string _studentName`, `string _studentEmail`, `string _courseName`, `string _instituteName`, `string _issueDate`, `string _certificateHash` | None | Requires `bytes(param).length > 0` for all 7 inputs; requires `!certificates[_certificateId].exists`; stores `Certificate` with `issuer: msg.sender`, `revoked: false`, `exists: true`; pushes ID to `certificateIds`; increments `totalCertificatesIssued`; emits `CertificateIssued`. |
| `revokeCertificate` | `public` | `onlyOwner` | `string _certificateId` | None | Requires `certificates[_certificateId].exists` (`"Certificate not found"`) and `!certificates[_certificateId].revoked` (`"Certificate is already revoked"`); sets `revoked = true`; increments `totalCertificatesRevoked`; emits `CertificateRevoked`. |
| `getCertificate` | `public view` | Public | `string _certificateId` | 10-tuple matching `Certificate` fields | Copies `certificates[_certificateId]` to memory and returns all 10 fields. Returns default empty values (`exists == false`) for unknown IDs. |
| `verifyCertificate` | `public view` | Public | `string _certificateId` | `(uint8 status, string message)` | Returns `(0, "Certificate not found on blockchain")` if `!exists`; `(2, "Certificate has been revoked by the institute")` if `revoked`; `(1, "Certificate is valid and verified on blockchain")` otherwise. |
| `certificateExists` | `public view` | Public | `string _certificateId` | `bool` | Returns `certificates[_certificateId].exists`. |
| `getAllCertificateIds` | `public view` | Public | None | `string[] memory` | Returns `certificateIds` array. |
| `getOwner` | `public view` | Public | None | `address` | Returns `owner`. |

---

## 5. Certificate Lifecycle

1. **Creation & Hashing:** An institution creates a certificate document (PDF, PNG, or JPG) off-chain. In the UI, uploading the file triggers `calculateSHA256(file)` to compute a 64-character lowercase hexadecimal SHA-256 fingerprint.
2. **Issuance & On-Chain Storage:** The admin submits the form. `contract.issueCertificate(...)` sends a signed Ethereum transaction. Upon confirmation, the `Certificate` struct and ID are persisted in contract storage.
3. **Retrieval & Status Verification:** A verifier queries `verifyCertificate(id)` and `getCertificate(id)` via a free `view` call.
4. **File-Integrity Verification:** For active (`status == 1`) certificates, the verifier uploads a copy of the document. The browser hashes it locally and compares the resulting hex digest against `certData[6]` (`certificateHash`).
5. **Revocation:** If a certificate was issued in error or invalidated, the admin executes `revokeCertificate(id)`. Existing metadata remains readable on-chain, `revoked` becomes `true`, and `verifyCertificate(id)` returns `status = 2`.

### Distinction Between Status Dimensions
- **Certificate Existence (`exists`):** Whether a record for `certificateId` was ever committed to the smart contract.
- **Revocation Status (`revoked`):** Whether an existing certificate has been invalidated by the `owner`.
- **File Integrity:** Whether the SHA-256 hash of a supplied local file matches the on-chain `certificateHash`. (Note: A certificate can exist and be active on-chain while an uploaded tampered file fails the hash comparison.)

---

## 6. Cryptographic Explanation

### 6.1 SHA-256 and File Hashing
SHA-256 (Secure Hash Algorithm 256-bit) maps arbitrary-length binary data to a fixed 256-bit (32-byte / 64-hex-character) digest. In [frontend/app.js](../frontend/app.js):
1. `await file.arrayBuffer()` reads raw file bytes in memory inside the browser.
2. `await crypto.subtle.digest("SHA-256", arrayBuffer)` computes the digest via the browser's Web Crypto API.
3. Each byte is converted to a 2-character zero-padded hexadecimal string and joined into a 64-character string.

### 6.2 Why Store Hashes Instead of Documents
- **Storage & Gas Cost:** Storing multi-kilobyte or multi-megabyte PDFs in EVM storage is prohibitively expensive; a 64-character hash is compact.
- **Privacy:** The document binary is never transmitted to any backend server or stored on-chain.
- **Tamper Detection:** Because SHA-256 exhibits the avalanche effect and preimage/collision resistance, changing even a single bit in a certificate file yields a completely different digest.

### 6.3 Immutability vs. Limitations of Hashing
- **Blockchain Immutability:** Once a transaction is mined into a block, contract state cannot be arbitrarily edited outside contract rules (`CertificateVerification.sol` has no update/edit function for issued fields, only `revokeCertificate()`).
- **Important Security Limitations:**
  - SHA-256 verifies **byte-for-byte identity**, not semantic equivalence: re-saving or compressing a PDF changes its bytes and therefore its hash even if the visual text looks identical.
  - The smart contract validates only that `_certificateHash` is non-empty (`bytes(_certificateHash).length > 0`), not that it is a 64-character hex string.
  - Because `verifyFileHash()` runs in client-side JavaScript, the authenticity guarantee assumes the verifier is running an untampered frontend against the legitimate contract address.

---

## 7. Frontend Implementation

### 7.1 File Responsibilities
- [frontend/index.html](../frontend/index.html): Defines the 5 SPA sections (`#sectionHome`, `#sectionIssue`, `#sectionVerify`, `#sectionAdmin`, `#sectionAbout`), top navbar, network/global alert banners, and loads `ethers@6.7.1`, `contract-config.js`, and `app.js`.
- [frontend/style.css](../frontend/style.css): Dark-mode glassmorphic styling, CSS variables, responsive grid breakpoints (`768px`, `480px`), alert/badge/table/banner classes.
- [frontend/contract-config.js](../frontend/contract-config.js): Auto-generated by `scripts/deploy.js`; defines global constants `CONTRACT_ADDRESS`, `OWNER_ADDRESS`, `CHAIN_ID`, `NETWORK_NAME`, `RPC_URL`, and `CONTRACT_ABI`.
- [frontend/app.js](../frontend/app.js): Implements SPA routing, MetaMask connection, network validation, contract read/write calls, Web Crypto SHA-256 hashing, error translation (`getFriendlyError`), and DOM updates.

### 7.2 Key Frontend Mechanisms
- **Wallet Connection & Listeners:** `connectWallet()` and `checkExistingConnection()` use `new ethers.BrowserProvider(window.ethereum)`, retrieve `signer = await provider.getSigner()`, check `provider.getNetwork()` against `expectedChainId`, and attach `accountsChanged` and `chainChanged` listeners once via `attachEthereumListeners()`.
- **Read-Only Fallback:** `verifyById()` uses the wallet-backed `contract` when connected on the expected network, and otherwise creates a local `ethers.JsonRpcProvider(expectedRpcUrl)` and read-only `ethers.Contract` instance so public verification works without MetaMask.
- **XSS Mitigation:** Dynamic table rows in `loadAdminDashboard()` escape blockchain strings using `escapeHtml()` and attach row revoke handlers via `addEventListener` rather than inline string-interpolated `onclick` attributes.

---

## 8. Blockchain Implementation & Deployment

- **Configuration ([hardhat.config.js](../hardhat.config.js)):** Configures Solidity `0.8.19` (optimizer enabled, `runs: 200`), `hardhat` in-process test network (`chainId: 31337`), and `localhost` JSON-RPC network (`url: "http://127.0.0.1:8545"`, `chainId: 31337`).
- **Deployment Script ([scripts/deploy.js](../scripts/deploy.js)):** Obtains the first signer (`[deployer]`), deploys `CertificateVerification`, waits via `await contract.waitForDeployment()`, writes `deployments/contract-address.json`, reads the compiled ABI from `artifacts/`, and writes `frontend/contract-config.js`.
- **Persistence Behavior:** `npx hardhat node` stores chain state in memory. Stopping or restarting the node wipes all deployed contracts and issued certificates, requiring `deploy.js` to be run again (and MetaMask's cached account nonce to be cleared if reusing Account #0).

---

## 9. Testing Summary

- **Automated Unit Tests:** `npx hardhat test` executes [test/CertificateVerification.js](../test/CertificateVerification.js) against Hardhat's in-process network. All **31 tests** pass (`0` failures).
- **Local RPC & HTTP Verification:** Verified deployment via `scripts/deploy.js --network localhost`, full issuance/retrieval/verification/revocation/unauthorized-call flows via `ethers.JsonRpcProvider`, SHA-256 hashing via Web Crypto API, and HTTP 200 serving of all frontend assets.
- **Manual Verification Pending:** Interactive browser UI flows with MetaMask extension popups must be performed manually by a user in a browser.

For the full test case table (`Test ID | Test scenario | Expected result | Actual result | Status`), see [docs/TESTING_REPORT.md](TESTING_REPORT.md).

---

## 10. Security and Limitations

1. **Single Owner Key Risk:** Loss or compromise of the deployer private key permanently removes or compromises issuance/revocation authority.
2. **Unbounded Array Return:** `getAllCertificateIds()` returns the entire `certificateIds` array; at large scale, RPC response size or gas limits in `eth_call` could cause failures.
3. **Plaintext PII On-Chain:** `studentName` and `studentEmail` are publicly readable via `getCertificate()` and `getAllCertificateIds()`.
4. **Input Semantics:** Contract checks `bytes(str).length > 0` only; whitespace strings or non-hex hashes are accepted if called directly outside the frontend.

See [docs/SECURITY_ANALYSIS.md](SECURITY_ANALYSIS.md) for full details and mitigations.

---

## 11. Installation and Execution Quick Reference

```bash
git clone https://github.com/janhvibankar/blockchain-certificate-verification.git
cd blockchain-certificate-verification
npm install
npx hardhat compile
npx hardhat test
```
Then run `npx hardhat node` in Terminal 1, `npx hardhat run scripts/deploy.js --network localhost` in Terminal 2, configure MetaMask for `http://127.0.0.1:8545` (`Chain ID: 31337`), and serve `frontend/` over HTTP. See [docs/SETUP_AND_DEPLOYMENT.md](SETUP_AND_DEPLOYMENT.md) for complete instructions.

---

## 12. Conclusion

The project delivers a working, clean prototype of a blockchain-backed academic credential verification system. Its smart contract enforces deterministic issuance, duplicate prevention, ownership authorization, and permanent revocation, while the browser DApp pairs `ethers.js` v6 with client-side Web Crypto SHA-256 verification. Moving toward production requires migrating to a persistent public/L2 network, adding multi-admin RBAC, protecting PII off-chain or via encrypted/hashed identifiers, and paginating certificate queries.
