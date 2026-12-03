# Blockchain Certificate Verification System

A decentralized application (DApp) for issuing, verifying, and revoking academic certificates on a local Ethereum blockchain using Solidity, Hardhat, ethers.js v6, MetaMask, and browser-side SHA-256 hashing.

**Repository:** <https://github.com/janhvibankar/blockchain-certificate-verification>

---

## Problem Statement

Traditional paper certificates and centralized digital certificate portals are vulnerable to forgery, unauthorized modification, single points of failure, and slow manual verification. Employers and third-party institutions often have to contact an issuing registrar directly, which introduces delays and relies entirely on trust in a single institution's mutable database.

## Proposed Solution

This project implements a prototype **Blockchain Certificate Verification System** where an authorized institute administrator records certificate metadata and a **SHA-256 cryptographic file hash** inside an immutable **Solidity smart contract** (`CertificateVerification.sol`) deployed on a local **Hardhat Ethereum network**. Anyone can query the smart contract by Certificate ID to inspect the certificate status (`Valid`, `Revoked`, or `Not Found`) and verify file integrity locally in the browser using the Web Crypto API without uploading documents to a server.

---

## Key Features

### Implemented Features
- **Admin-Only Certificate Issuance**: Only the deploying wallet (`owner`) can issue certificates containing `certificateId`, `studentName`, `studentEmail`, `courseName`, `instituteName`, `issueDate`, and `certificateHash`.
- **Duplicate & Empty Input Protection**: The smart contract rejects duplicate Certificate IDs and empty string fields.
- **Public Certificate Verification**: Anyone can verify a certificate by ID directly against the blockchain (`verifyCertificate()` and `getCertificate()`), including read-only JSON-RPC fallback when MetaMask is not installed or not connected.
- **Client-Side SHA-256 File Integrity Check**: Uses the browser's `crypto.subtle.digest("SHA-256", ...)` to hash PDF, PNG, or JPG files locally and compare against the on-chain `certificateHash` to detect tampering.
- **Permanent Certificate Revocation**: The admin can permanently revoke an existing certificate (`revokeCertificate()`), changing its verification status to revoked.
- **Admin Dashboard**: Displays connected admin wallet, total issued/revoked counts, and a table of all issued certificates with one-click revocation.
- **Automatic Frontend Config Generation**: `scripts/deploy.js` automatically writes the deployed contract address and ABI to `deployments/contract-address.json` and `frontend/contract-config.js`.

### Future Scope (Not Yet Implemented)
- Public testnet/mainnet deployment (e.g., Sepolia or Layer-2 networks)
- Decentralized document storage on IPFS
- Multi-institution / role-based access control (RBAC)
- QR code generation for certificates and mobile scanning
- Batch certificate issuance and ERC-721 / Soulbound token representation

---

## Technology Stack

| Layer | Technology | Version (Actual) | Purpose |
|---|---|---|---|
| Smart Contract | Solidity | `0.8.19` | On-chain certificate storage, access control, and verification |
| Blockchain Framework | Hardhat | `^2.22.0` (`2.29.1` installed) | Compilation, local Ethereum node, deployment, and testing |
| Hardhat Tooling | `@nomicfoundation/hardhat-toolbox` | `^4.0.0` (`4.0.0` installed) | Ethers plugin, Chai matchers, testing utilities |
| Environment Config | `dotenv` | `^16.4.5` (`16.6.1` installed) | Loads `.env` variables in `hardhat.config.js` |
| Frontend UI | HTML5, CSS3, Vanilla JavaScript | ES6+ | Single-page DApp interface (`frontend/index.html`) |
| Web3 Client | `ethers.js` | `6.7.1` (CDN in UI) / `6.17.0` (Hardhat) | Provider, signer, ABI encoding, and contract calls |
| Wallet | MetaMask | Browser Extension | Account management and transaction signing |
| File Hashing | Web Crypto API (`crypto.subtle`) | Browser Native | Local SHA-256 hashing of certificate files |
| Testing | Mocha + Chai (via Hardhat) | `chai@4.5.0` | Smart contract unit testing (31 tests) |

---

## System Architecture

```mermaid
flowchart TD
    User["User (Admin or Verifier in Browser)"] --> UI["Frontend SPA (frontend/index.html + app.js)"]
    UI -->|"SHA-256 File Hashing"| Crypto["Browser Web Crypto API (crypto.subtle)"]
    UI -->|"Write Transactions (Issue / Revoke)"| MM["MetaMask Extension (window.ethereum)"]
    MM -->|"Signed TX via BrowserProvider"| Ethers["ethers.js v6"]
    UI -->|"Read-Only Calls (When Wallet Disconnected)"| RpcFallback["ethers.JsonRpcProvider (127.0.0.1:8545)"]
    Ethers -->|"JSON-RPC"| Node["Hardhat Local Network (Chain ID: 31337)"]
    RpcFallback -->|"JSON-RPC"| Node
    Node --> Contract["CertificateVerification.sol"]
```

For deeper architectural and sequence diagrams, see [docs/TECHNICAL_DOCUMENTATION.md](docs/TECHNICAL_DOCUMENTATION.md).

---

## Project Structure

```text
Blockchain Certificate Verification System/
├── contracts/
│   └── CertificateVerification.sol      # Main Solidity smart contract
├── deployments/                         # Auto-generated deployment metadata (gitignored)
│   └── contract-address.json
├── docs/                                # Project documentation suite
│   ├── PROJECT_OVERVIEW.md              # Non-technical project explanation
│   ├── PROJECT_REPORT.md                # Academic-style project report
│   ├── SECURITY_ANALYSIS.md             # Security review and threat model
│   ├── SETUP_AND_DEPLOYMENT.md          # Detailed setup & troubleshooting guide
│   ├── TECHNICAL_DOCUMENTATION.md       # Complete developer documentation
│   ├── TESTING_REPORT.md                # Automated & manual testing report
│   └── VIVA_AND_INTERVIEW_PREPARATION.md
├── frontend/
│   ├── app.js                           # DApp logic, ethers.js, Web Crypto SHA-256
│   ├── contract-config.js               # Auto-generated ABI & address (gitignored)
│   ├── index.html                       # Single-page UI (Home, Issue, Verify, Admin, About)
│   └── style.css                        # Responsive dark-theme styling
├── scripts/
│   └── deploy.js                        # Deploys contract & writes frontend config
├── test/
│   └── CertificateVerification.js       # 31 Hardhat/Chai smart contract unit tests
├── .env.example                         # Optional environment variable template
├── .gitignore                           # Git ignore rules
├── hardhat.config.js                    # Solidity 0.8.19 & network configuration
├── package.json                         # Project manifest and npm scripts
├── package-lock.json                    # Locked dependency tree
└── README.md
```

---

## Prerequisites

- **Node.js**: v18+ recommended (verified with `v20.20.2`)
- **npm**: v8+ recommended (verified with `10.8.2`)
- **MetaMask**: Browser extension installed in Chrome, Firefox, Edge, or Brave (required for issuing and revoking certificates)
- **Local HTTP Server**: VS Code Live Server, Python (`python -m http.server`), or `npx http-server`

Verify Node.js and npm:
```bash
node --version
npm --version
```

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/janhvibankar/blockchain-certificate-verification.git
   cd blockchain-certificate-verification
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

---

## Environment Configuration

For **local Hardhat development**, no `.env` file is required. Hardhat automatically provides local test accounts and `hardhat.config.js` configures `localhost` (`http://127.0.0.1:8545`, Chain ID `31337`).

If you later extend `hardhat.config.js` for a public testnet, copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
The `.env.example` template contains commented placeholders for `PRIVATE_KEY`, `ALCHEMY_API_KEY`, and `ETHERSCAN_API_KEY`. Never commit `.env` or real private keys to Git.

---

## Compilation, Local Network Setup & Deployment

### 1. Compile Smart Contracts
```bash
npx hardhat compile
```
This compiles `contracts/CertificateVerification.sol` using Solidity `0.8.19` and writes build outputs to `artifacts/` and `cache/`.

### 2. Start the Local Blockchain Node (Terminal 1)
```bash
npx hardhat node
```
Keep this terminal open. It starts a local JSON-RPC node at `http://127.0.0.1:8545` (Chain ID `31337`) with 20 pre-funded test accounts (10,000 ETH each).

### 3. Deploy the Smart Contract (Terminal 2)
```bash
npx hardhat run scripts/deploy.js --network localhost
```
`scripts/deploy.js` deploys `CertificateVerification` from Hardhat Account #0 and automatically writes:
- `deployments/contract-address.json`
- `frontend/contract-config.js` (contract address, owner address, chain ID `31337`, RPC URL, and full ABI)

---

## MetaMask Configuration

1. **Add the Hardhat Local Network** in MetaMask (**Networks → Add a network manually**):
   - **Network Name:** `Hardhat Local`
   - **New RPC URL:** `http://127.0.0.1:8545`
   - **Chain ID:** `31337`
   - **Currency Symbol:** `ETH`
2. **Import the Admin Account**:
   - Copy the **Private Key of Account #0** printed in the `npx hardhat node` terminal (`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`).
   - In MetaMask, choose **Import Account** → paste the private key.
   - **Warning:** Hardhat test keys are publicly known and must **never** be used with real funds or on public networks.

---

## Running the Frontend

Serve `frontend/` over HTTP (do **not** open `index.html` via `file://`, as MetaMask will not inject `window.ethereum` and Web Crypto API requires a secure context such as `http://localhost` or `http://127.0.0.1`):

- **Using Python:**
  ```bash
  cd frontend
  python -m http.server 8080
  ```
  Open <http://localhost:8080> (or <http://127.0.0.1:8080>).

- **Using Node.js:**
  ```bash
  npx http-server frontend -p 8080
  ```

- **Using VS Code Live Server:** Right-click `frontend/index.html` and choose **Open with Live Server**.

---

## Core Workflows

### 1. Certificate Issuance (Admin Only)
1. Connect MetaMask with the contract deployer/owner account on **Hardhat Local (31337)**.
2. Open the **Issue Certificate** tab.
3. Fill in `Certificate ID`, `Issue Date`, `Student Name`, `Student Email`, `Course Name`, and `Institute Name`.
4. Upload a certificate file (`PDF`, `PNG`, or `JPG`) to auto-compute its SHA-256 hash (or enter a hash manually).
5. Click **Issue Certificate on Blockchain** and confirm the transaction in MetaMask.

### 2. Certificate Verification (Public)
1. Open the **Verify Certificate** tab (works even without connecting a wallet, via local JSON-RPC fallback).
2. Enter the Certificate ID (e.g., `CERT-2026-001`) and click **Verify Certificate**.
3. The UI displays `CERTIFICATE VERIFIED`, `CERTIFICATE REVOKED`, or `CERTIFICATE NOT FOUND` along with on-chain details.

### 3. File-Integrity Verification
1. After verifying an active certificate by ID, upload the certificate file in the **Verify Certificate File Integrity** section.
2. The browser computes its SHA-256 hash locally and compares it with `certificateHash` from the smart contract.
3. Any single-byte modification changes the hash and triggers a mismatch warning.

### 4. Certificate Revocation (Admin Only)
1. Connect the admin wallet and open the **Admin Dashboard** tab.
2. Click **Revoke** next to a certificate in the table or enter the Certificate ID in the **Revoke Certificate** card.
3. Confirm the prompt and approve the MetaMask transaction. Revocation is permanent.

---

## Testing

Run the automated smart contract test suite:
```bash
npx hardhat test
```
Verified output: **31 passing** tests in `test/CertificateVerification.js` covering deployment, issuance, retrieval, duplicate ID prevention, authorization (`onlyOwner`), revocation, verification statuses (`0`, `1`, `2`), event emissions, empty-input checks for all 7 fields, and multiple certificates.

See [docs/TESTING_REPORT.md](docs/TESTING_REPORT.md) for the complete test matrix, local RPC verification details, and manual MetaMask testing checklist.

---

## Common Errors & Troubleshooting

| Error / Symptom | Likely Cause | Fix |
|---|---|---|
| `Smart contract not found at the configured address` / `BAD_DATA` | Hardhat node was restarted (resetting chain state) without redeploying | Run `npx hardhat run scripts/deploy.js --network localhost` and refresh the browser |
| `Nonce too high` / `Invalid nonce` in MetaMask | MetaMask cached nonces from a previous Hardhat node session | In MetaMask: **Settings → Advanced → Clear activity tab data** |
| `Wrong network detected` | MetaMask is on Mainnet or another chain instead of `31337` | Switch MetaMask to **Hardhat Local (Chain ID: 31337)** |
| `Access denied: Only the institute admin can perform this action` | Connected MetaMask account is not the deployer (`owner`) | Switch MetaMask to Account #0 (deployer address) |
| `Web Crypto API is unavailable` | Page opened via `file://` or non-localhost HTTP IP | Serve over `http://localhost`, `http://127.0.0.1`, or `https://` |

For additional troubleshooting steps, see [docs/SETUP_AND_DEPLOYMENT.md](docs/SETUP_AND_DEPLOYMENT.md).

---

## Security Considerations & Known Limitations

- **Local Network Ephemerality**: Local Hardhat node state lives in memory and resets whenever `npx hardhat node` stops.
- **Single Admin (`owner`)**: Only the deployer address can issue or revoke certificates, with no ownership transfer or multi-admin RBAC.
- **No Off-Chain File Storage**: Only the SHA-256 hash is stored on-chain; institutions/students retain the actual PDF/image files.
- **Public On-Chain Metadata**: `studentName`, `studentEmail`, and `certificateIds` are readable on-chain by anyone querying the contract; on a public blockchain this would expose PII.
- **No Formal External Audit**: This repository has undergone a code review and unit/RPC verification, not a formal third-party professional security audit. See [docs/SECURITY_ANALYSIS.md](docs/SECURITY_ANALYSIS.md).

---

## Documentation Index

- [docs/PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md) — Non-technical overview for general readers
- [docs/TECHNICAL_DOCUMENTATION.md](docs/TECHNICAL_DOCUMENTATION.md) — Architecture, smart contract internals, cryptography, and frontend integration
- [docs/SETUP_AND_DEPLOYMENT.md](docs/SETUP_AND_DEPLOYMENT.md) — Step-by-step setup, deployment, MetaMask setup, and troubleshooting
- [docs/TESTING_REPORT.md](docs/TESTING_REPORT.md) — Automated tests, RPC verification, and manual browser test checklist
- [docs/SECURITY_ANALYSIS.md](docs/SECURITY_ANALYSIS.md) — Smart contract and DApp security review
- [docs/PROJECT_REPORT.md](docs/PROJECT_REPORT.md) — Academic-style project report
- [docs/VIVA_AND_INTERVIEW_PREPARATION.md](docs/VIVA_AND_INTERVIEW_PREPARATION.md) — Technical Q&A for project evaluations and interviews

---

## Author & License

- **Repository Maintainer**: `janhvibankar` (<https://github.com/janhvibankar/blockchain-certificate-verification>)
- **Contract SPDX License**: MIT (`// SPDX-License-Identifier: MIT` in [contracts/CertificateVerification.sol](contracts/CertificateVerification.sol))
