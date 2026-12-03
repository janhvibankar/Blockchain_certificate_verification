# Project Report: Blockchain Certificate Verification System

**Project Title:** Blockchain Certificate Verification System  
**Repository:** <https://github.com/janhvibankar/blockchain-certificate-verification>  
**Domain:** Decentralized Applications (DApps) & Academic Credential Verification

---

## Abstract

Academic certificates are essential credentials used by employers and educational institutions to evaluate candidates. Conventional paper certificates and centralized verification databases are susceptible to document forgery, insider tampering, data loss, and slow manual verification. This project implements a decentralized **Blockchain Certificate Verification System** built with **Solidity (`0.8.19`)**, **Hardhat (`^2.22.0`)**, **ethers.js (`6.7.1`)**, **MetaMask**, and the browser **Web Crypto API (`SHA-256`)**. Certificate metadata and cryptographic SHA-256 fingerprints of certificate files are recorded on a local Ethereum blockchain via the `CertificateVerification` smart contract. Only the deploying administrator address can issue or permanently revoke certificates, whereas any verifier can query certificate authenticity and validate document integrity locally in the browser without relying on a centralized backend server. Automated verification confirmed clean Solidity compilation, `31` passing Mocha/Chai smart contract unit tests, local JSON-RPC deployment, and end-to-end RPC/SHA-256 checks.

---

## 1. Introduction

Verification of academic degrees and course certificates remains an operational bottleneck worldwide. Employers often wait days or weeks for registrar confirmations, and institutions face rising risks of edited PDFs or fabricated credentials. Distributed ledger technology addresses these weaknesses by providing an append-only, transparent, and cryptographically verifiable record store governed by deterministic smart contract rules rather than mutable database tables.

---

## 2. Existing System vs. Proposed System

### 2.1 Existing System
Traditional credential verification relies on physical signatures/stamps, email or phone inquiries to university registrars, or institution-owned centralized web portals.

**Drawbacks of the Existing System:**
- **Forgery & Editing:** Digital PDFs and scanned certificates can be altered with off-the-shelf editing software.
- **Single Point of Failure:** Centralized institution servers can experience downtime, breaches, or permanent data loss.
- **Slow Manual Turnaround:** Cross-border or multi-institution checks require manual staff intervention.
- **Insider Risk:** Database administrators can modify records without a public cryptographic audit trail.

### 2.2 Proposed System
The proposed system replaces centralized verification storage with a Solidity smart contract (`CertificateVerification.sol`) deployed on an Ethereum-compatible network (Hardhat local node).

| Dimension | Existing Centralized System | Proposed Blockchain DApp |
|---|---|---|
| **Data Store** | Institution-controlled SQL/NoSQL database | Ethereum smart contract storage (`CertificateVerification`) |
| **Alteration Protection** | Database permissions (mutable by admins) | Smart contract rules (no edit/delete functions; only revocation) |
| **Document Integrity** | Visual inspection or proprietary QR | Client-side SHA-256 hash comparison via Web Crypto API |
| **Verification Access** | Registrar contact or private API | Public read-only `view` calls (`verifyCertificate`, `getCertificate`) |
| **Authorization** | Session/password login | Cryptographic wallet signatures via MetaMask (`onlyOwner`) |

---

## 3. Problem Statement

Design and implement a decentralized application that enables an educational institution to issue tamper-evident certificate records and file hashes onto an Ethereum smart contract, revoke invalid certificates when required, and allow any third party to verify both on-chain record validity and local document integrity instantly without a centralized backend.

---

## 4. Objectives

1. Implement an access-controlled Solidity smart contract (`CertificateVerification.sol`) supporting issuance, retrieval, status verification, and permanent revocation.
2. Prevent duplicate Certificate IDs and empty input fields at the smart contract layer.
3. Compute SHA-256 cryptographic hashes of certificate files (`PDF`, `PNG`, `JPG`) locally in the browser without uploading files to any server.
4. Build a responsive Single Page Application (`frontend/index.html`) integrated with MetaMask and `ethers.js` v6, including a read-only JSON-RPC fallback for unconnected verifiers.
5. Validate contract behavior through automated Hardhat/Chai unit tests and local node deployment tests.

---

## 5. Scope

- **In Scope:** Local Hardhat Ethereum network (`Chain ID: 31337`), single-owner admin issuance and revocation, public verification by Certificate ID, client-side SHA-256 file integrity checks, Admin Dashboard listing, and automated unit tests (`31` tests).
- **Out of Scope:** Public Ethereum mainnet/testnet deployment, IPFS file hosting, multi-institution Role-Based Access Control (RBAC), batch issuance, and mobile applications.

---

## 6. Requirements

### 6.1 Functional Requirements
- **FR-01:** Connect MetaMask wallet and detect account/network changes.
- **FR-02:** Restrict certificate issuance (`issueCertificate`) and revocation (`revokeCertificate`) to the contract `owner`.
- **FR-03:** Compute SHA-256 hashes of uploaded certificate files in the browser.
- **FR-04:** Reject duplicate Certificate IDs and empty input parameters.
- **FR-05:** Provide public certificate lookup (`verifyCertificate` and `getCertificate`) returning `Active`, `Revoked`, or `Not Found`.
- **FR-06:** Compare an uploaded file's SHA-256 hash against the on-chain `certificateHash`.
- **FR-07:** Display an Admin Dashboard listing all issued certificates and aggregate counts.

### 6.2 Non-Functional Requirements
- **Security:** No private keys stored in frontend source; `onlyOwner` enforced on-chain; XSS-safe DOM rendering.
- **Usability:** Clear feedback for loading states, MetaMask rejections, wrong networks, and transaction hashes.
- **Portability:** Runs on Windows, macOS, and Linux with Node.js v18+ and a modern browser.

### 6.3 Software & Hardware Requirements
- **Software:** Node.js `v18+` (tested `v20.20.2`), npm `10.8.2`, Hardhat `^2.22.0`, Solidity `0.8.19`, `@nomicfoundation/hardhat-toolbox@^4.0.0`, `dotenv@^16.4.5`, `ethers.js@6.7.1`, MetaMask, local HTTP server.
- **Hardware:** Standard development workstation (4 GB+ RAM, dual-core CPU, ~500 MB free disk space for `node_modules` and build artifacts).

---

## 7. Feasibility Analysis

- **Technical Feasibility:** Verified using mature open-source tools (Solidity `0.8.19`, Hardhat, `ethers.js` v6, native Web Crypto API) requiring zero external backend servers or databases.
- **Economic Feasibility:** Local Hardhat development incurs zero real ETH gas cost. Production deployment on Layer-2 networks (e.g., Arbitrum, Optimism, Polygon) would keep per-certificate transaction fees low compared to Ethereum L1.
- **Operational Feasibility:** Administrators use standard MetaMask workflows, while employers/verifiers can verify certificates in seconds without installing a wallet.

---

## 8. System Architecture

```mermaid
flowchart TD
    Admin["Institute Admin (MetaMask Wallet)"] -->|"Connect & Sign TX"| UI["Frontend SPA (frontend/index.html + app.js)"]
    Verifier["Verifier / Employer"] -->|"Lookup ID & Upload File"| UI
    UI -->|"Local SHA-256 Digest"| WCA["Web Crypto API"]
    UI -->|"Signed Write Calls"| Ethers["ethers.js v6.7.1 (BrowserProvider)"]
    UI -->|"Read-Only Fallback"| RPC["ethers.JsonRpcProvider (127.0.0.1:8545)"]
    Ethers --> Node["Hardhat Local Node (Chain ID: 31337)"]
    RPC --> Node
    Node --> SC["CertificateVerification.sol"]
```

---

## 9. Implementation Summary

- **Smart Contract ([contracts/CertificateVerification.sol](../contracts/CertificateVerification.sol)):** Defines `struct Certificate` (10 fields: `certificateId`, `studentName`, `studentEmail`, `courseName`, `instituteName`, `issueDate`, `certificateHash`, `issuer`, `revoked`, `exists`), `mapping(string => Certificate) private certificates`, `string[] private certificateIds`, events `CertificateIssued` and `CertificateRevoked`, `onlyOwner` modifier, and 7 functions.
- **Deployment ([scripts/deploy.js](../scripts/deploy.js)):** Deploys `CertificateVerification` and automatically writes `deployments/contract-address.json` and `frontend/contract-config.js` containing the address, owner, chain ID, RPC URL, and ABI.
- **Frontend ([frontend/index.html](../frontend/index.html), [frontend/style.css](../frontend/style.css), [frontend/app.js](../frontend/app.js)):** Five-tab SPA (**Home**, **Issue Certificate**, **Verify Certificate**, **Admin Dashboard**, **About**) handling wallet state, form validation, SHA-256 file hashing, transaction confirmations, and human-readable error mapping.

---

## 10. Testing & Results

- **Compilation:** `npx hardhat compile` compiled `CertificateVerification.sol` cleanly with Solidity `0.8.19` (`evm target: paris`).
- **Unit Tests:** `npx hardhat test` executed **31/31 passing** tests in `test/CertificateVerification.js` (covering deployment, issuance, retrieval, duplicate prevention, owner-only restrictions, revocation, status codes `0/1/2`, events, empty-input checks across all 7 fields, and multiple certificates).
- **Local RPC & HTTP Verification:** Verified `scripts/deploy.js --network localhost`, JSON-RPC issuance/verification/revocation/unauthorized rejection, Web Crypto SHA-256 tamper detection, and HTTP 200 asset serving.
- **Manual Browser Scope:** Interactive MetaMask popup signing and browser UI verification remain manual steps (detailed in [docs/TESTING_REPORT.md](TESTING_REPORT.md)).

---

## 11. Limitations & Future Scope

### Limitations
- Ephemeral local Hardhat state (lost on node restart).
- Single `owner` address with no ownership transfer or multi-admin RBAC.
- Actual certificate files are not stored on-chain or on IPFS; only SHA-256 hashes are stored.
- Public on-chain readability of `studentName` and `studentEmail`.

### Future Scope
- Deployment to public Ethereum testnets (e.g., Sepolia) or Layer-2 rollups.
- IPFS storage integration for decentralized document availability.
- OpenZeppelin `AccessControl` for multi-institution/departmental issuers.
- QR code embedding and batch issuance to optimize gas usage.

---

## 12. Conclusion

The Blockchain Certificate Verification System demonstrates a complete, verifiable prototype for tamper-resistant academic credential management. By combining Solidity smart contract enforcement with client-side SHA-256 hashing and `ethers.js` v6 integration, it eliminates centralized verification bottlenecks while keeping the codebase clean, modular, and easy to extend.

---

## References

1. Ethereum Whitepaper & Yellow Paper — <https://ethereum.org/en/whitepaper/>
2. Solidity v0.8.19 Documentation — <https://docs.soliditylang.org/en/v0.8.19/>
3. Hardhat Documentation — <https://hardhat.org/docs>
4. ethers.js v6 Documentation — <https://docs.ethers.org/v6/>
5. MDN Web Docs: `SubtleCrypto.digest()` — <https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/digest>
6. MetaMask Developer Documentation — <https://docs.metamask.io/>
