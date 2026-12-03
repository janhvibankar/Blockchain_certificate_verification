# Security Analysis — Blockchain Certificate Verification System

> **Disclaimer:** This document is a technical code-level security review performed during repository auditing. It is **not** a formal third-party professional security audit, and the project is a prototype configured for local Hardhat development rather than production mainnet use.

---

## 1. Smart Contract Security Review (`CertificateVerification.sol`)

### 1.1 Existing Protections
- **Access Control (`onlyOwner`):** `issueCertificate()` and `revokeCertificate()` require `msg.sender == owner`, where `owner` is immutably initialized in `constructor()` to the deployer address.
- **Duplicate Prevention:** `require(!certificates[_certificateId].exists, ...)` prevents overwriting an existing certificate record.
- **No Ether Handling / Reentrancy Surface:** The contract contains no `payable` functions, no `receive()`/`fallback()`, no ETH transfers, and no external contract calls (`call`, `delegatecall`, `staticcall`), eliminating reentrancy and stuck-ETH risks.
- **Integer Overflow Protection:** Compiled with Solidity `0.8.19`, which enforces checked arithmetic by default for `totalCertificatesIssued++` and `totalCertificatesRevoked++`.
- **Immutable Core Metadata:** There is no `updateCertificate()` or `deleteCertificate()` function; issued records can only be flagged `revoked = true`.

### 1.2 Identified Smart Contract Risks & Limitations

| ID | Severity | Finding | Practical Impact | Recommended Mitigation |
|---|---|---|---|---|
| **SC-01** | Medium | **Single Owner / No Ownership Transfer or RBAC** | If the deployer's private key is lost or compromised, no new certificates can be issued/revoked safely, and control cannot be rotated or delegated to multiple departments. | Use OpenZeppelin `Ownable2Step` or `AccessControl` with role separation (`ADMIN_ROLE`, `ISSUER_ROLE`). |
| **SC-02** | Medium | **Plaintext Personal Data (PII) Stored On-Chain** | `studentName` and `studentEmail` are stored in public contract storage and returned by `getCertificate()`. Anyone can also enumerate all IDs via `getAllCertificateIds()`. On a public blockchain, this permanently exposes PII and conflicts with privacy regulations (e.g., GDPR right to erasure). | Store minimal non-PII commitments (hashes/salted hashes or encrypted payloads off-chain/IPFS) on public networks. |
| **SC-03** | Low / Medium | **Unbounded Array in `getAllCertificateIds()`** | `certificateIds` grows without limit. On a real network with tens of thousands of certificates, calling `getAllCertificateIds()` may exceed RPC response limits or gas caps for `eth_call`. | Add paginated getter `getCertificateIds(uint256 offset, uint256 limit)` or index `CertificateIssued` events off-chain. |
| **SC-04** | Low | **Weak Input Validation on Whitespace & Hash Format** | `bytes(param).length > 0` rejects empty `""` strings, but direct contract calls with `"   "` (whitespace) or an arbitrary string instead of a 64-char SHA-256 hex digest will succeed. | Enforce `bytes32` for SHA-256 hashes (also saves gas) and trim/validate inputs if needed. |
| **SC-05** | Informational | **Indexed `string` Event Parameters** | `CertificateIssued` and `CertificateRevoked` mark `string indexed certificateId`. In Solidity, indexed dynamic types emit their `keccak256` hash in event topics rather than the raw string. | Acceptable if consumers know topics are hashed; otherwise include non-indexed `certificateId` or use `bytes32`. |

---

## 2. Frontend & Web3 Integration Security Review

### 2.1 Existing Protections
- **No Private Keys in Frontend Code:** All transactions are signed via MetaMask (`window.ethereum` + `ethers.BrowserProvider`).
- **Client-Side Hashing:** Files are hashed in memory via `crypto.subtle.digest("SHA-256", ...)` without uploading documents to external servers.
- **HTML Escaping (`escapeHtml`):** Certificate fields rendered in the Admin Dashboard table are escaped to prevent stored HTML/XSS injection from unexpected string values.

### 2.2 Identified Frontend / Integration Risks & Fixes Applied
- **Fixed — Inline `onclick` Attribute Quoting (`app.js`):** Previously `loadAdminDashboard()` interpolated `escapeHtml(certData[0])` inside `onclick="revokeFromTable('...')"`, which could break or execute unintended JS if a `certificateId` contained `'` or `\`. Replaced with `addEventListener` on the button element.
- **Fixed — Stale File Verification Display (`app.js` / `index.html`):** Re-verifying a different Certificate ID previously left the earlier file hash comparison box visible. Now reset automatically on every lookup.
- **Fixed — Missing Network Check Before Transactions (`app.js`):** Added `isCorrectNetwork` enforcement before `issueCertificate()` and `revokeCertificate()`.
- **Remaining Frontend Considerations:**
  - **CDN Script Integrity:** `frontend/index.html` loads `ethers@6.7.1` from `cdnjs.cloudflare.com` without a Subresource Integrity (`integrity="..."`) attribute. Adding SRI or vendoring the script locally prevents CDN tampering risk.
  - **Local `JsonRpcProvider` Trust:** Unconnected verifiers fall back to `http://127.0.0.1:8545`. On a production deployment, verifiers must point to a trusted RPC provider and verify the authentic contract address.

---

## 3. Cryptographic & Operational Security Considerations

- **SHA-256 Byte-Sensitivity:** SHA-256 checks exact byte equality, not visual appearance. Re-exporting a PDF or converting PNG to JPG alters bytes and fails hash matching even for legitimate copies.
- **Hardhat Development Keys:** Hardhat Account #0 (`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`) and its private key are publicly known defaults intended strictly for local testing. Never reuse this key on any public network.
- **Git Hygiene Verified:** `.gitignore` ignores `.env`, `node_modules/`, `artifacts/`, `cache/`, `deployments/`, and `frontend/contract-config.js`. Inspection confirmed no `.env` file or real private keys are committed in Git history or tracked files.
