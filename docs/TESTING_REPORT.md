# Testing Report — Blockchain Certificate Verification System

**Date of Verification:** December 3, 2026  
**Environment:** Windows, Node.js `v20.20.2`, npm `10.8.2`, Hardhat `2.29.1`, Solidity `0.8.19`

---

## 1. Testing Methodology

Verification was performed across three tiers, with strict separation between automated execution and manual browser interaction:

1. **Solidity Compilation & Automated Unit Tests:** Executed via `npx hardhat compile` and `npx hardhat test` using Mocha + Chai (`@nomicfoundation/hardhat-toolbox@4.0.0`) against Hardhat's in-process EVM (`chainId: 31337`).
2. **Local Node Deployment, JSON-RPC, Web Crypto SHA-256 & HTTP Serving Check:** Executed against a live local `hardhat node` (`http://127.0.0.1:8545`), deploying with `scripts/deploy.js --network localhost`, testing contract calls via `ethers@6.17.0` `JsonRpcProvider`, hashing sample buffers via `crypto.webcrypto.subtle.digest("SHA-256", ...)`, and serving `frontend/` assets over local HTTP.
3. **Interactive Browser + MetaMask UI Flows:** Not automated (no live MetaMask extension in automated environment). Exact manual verification steps are provided in Section 5.

---

## 2. Automated Smart Contract Test Suite (`npx hardhat test`)

**Command Run:** `npx hardhat test`  
**Result:** **31 passing (2s)**, **0 failing** (expanded from the original 27 tests by adding 4 missing empty-field validation tests so all 7 required inputs of `issueCertificate()` are covered).

| Group | Test Cases | Outcome |
|---|---|---|
| 1. Deployment | 4 tests (`Should deploy successfully`, `Should set the deployer as the owner`, `Should initialize counters to zero`, `Should return correct owner via getOwner()`) | Passed (4/4) |
| 2. Certificate Issuance | 4 tests (`Should allow owner to issue a certificate`, `Should store certificate data correctly`, `Should increment totalCertificatesIssued counter`, `Should add certificate ID to the list`) | Passed (4/4) |
| 3. Duplicate Certificate ID Prevention | 1 test (`Should reject a duplicate Certificate ID`) | Passed (1/1) |
| 4. Authorization - Issuance | 1 test (`Should reject certificate issuance from non-owner`) | Passed (1/1) |
| 5. Certificate Revocation | 5 tests (revoke, counter increment, non-owner rejection, double-revoke rejection, non-existent rejection) | Passed (5/5) |
| 6. Certificate Verification | 2 tests (active status `1`, revoked status `2`) | Passed (2/2) |
| 7. Non-existing Certificate | 3 tests (`verifyCertificate` status `0`, `certificateExists` false/true) | Passed (3/3) |
| 8. Events - CertificateIssued | 1 test (`CertificateIssued` args verified) | Passed (1/1) |
| 9. Events - CertificateRevoked | 1 test (`CertificateRevoked` args verified) | Passed (1/1) |
| 10. Input Validation | 7 tests (empty `certificateId`, `studentName`, `studentEmail`, `courseName`, `instituteName`, `issueDate`, `certificateHash`) | Passed (7/7) |
| 11. Multiple Certificates | 2 tests (3 certs count/list, independent storage) | Passed (2/2) |

---

## 3. Functional Scenario Matrix

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| **TC-01** | Successful contract deployment (`scripts/deploy.js --network localhost`) | Contract deploys, `owner` = deployer, `deployments/contract-address.json` and `frontend/contract-config.js` generated | Deployed at `0x5FbDB2315678afecb367f032d93F642f64180aa3`, both config files written, exit code `0` | **Verified working** |
| **TC-02** | Successful certificate issuance | Owner issues `CERT-2026-E2E` / `CERT-2026-001`; TX mined and `CertificateIssued` emitted | Mined in block `2`, TX `0x9966...f176`, unit tests and RPC test passed | **Verified working** |
| **TC-03** | Certificate retrieval (`getCertificate`) | Returns all 10 fields matching issued values | Exact 10-tuple returned and verified in Mocha and RPC script | **Verified working** |
| **TC-04** | Verification of a valid certificate | `verifyCertificate` returns `(1, "Certificate is valid and verified on blockchain")` | Returned `1` and exact message | **Verified working** |
| **TC-05** | Verification of a nonexistent certificate | `verifyCertificate` returns `(0, "Certificate not found on blockchain")` | Returned `0` and exact message | **Verified working** |
| **TC-06** | Duplicate certificate ID rejection | Second `issueCertificate` with existing ID reverts | Reverted with `"Certificate ID already exists. Please use a unique Certificate ID."` | **Verified working** |
| **TC-07** | Empty input rejection | Empty strings for any of the 7 parameters revert | All 7 empty-field cases reverted with field-specific errors (`31/31` unit tests pass) | **Verified working** *(whitespace-only strings like `"   "` still accepted on-chain)* |
| **TC-08** | Successful certificate revocation | Owner revokes issued cert; `revoked == true`, counter increments, event emitted | Revoked cleanly via unit tests and live RPC TX | **Verified working** |
| **TC-09** | Verification of a revoked certificate | `verifyCertificate` returns `(2, "Certificate has been revoked by the institute")` | Returned `2` and exact message | **Verified working** |
| **TC-10** | Unauthorized certificate issuance attempt | Non-owner signer is rejected | Reverted with `"Access denied: Only the institute admin can perform this action"` (unit test + RPC signer #1) | **Verified working** |
| **TC-11** | Unauthorized revocation attempt | Non-owner signer is rejected | Reverted with `"Access denied: Only the institute admin can perform this action"` | **Verified working** |
| **TC-12** | SHA-256 file hashing (`crypto.subtle.digest`) | Produces deterministic 64-char hex SHA-256 digest | Original buffer hashed to `683610...f3c6` via Web Crypto API | **Verified working** *(Node `webcrypto`; browser DOM upload requires manual check)* |
| **TC-13** | Successful file-integrity verification | Hash of unmodified bytes matches on-chain `certificateHash` | `details[6] === originalHash` evaluated `true` | **Verified working** *(logic & Web Crypto verified; browser UI requires manual check)* |
| **TC-14** | Modified file detection | Single-byte change produces different SHA-256 hash | Modified buffer hashed to `78d88d...46b1` (`!== originalHash`) | **Verified working** |
| **TC-15** | Wallet connection failure / rejection | UI displays clear message when MetaMask is missing or user rejects `eth_requestAccounts` | Fixed `showGlobalError()` and `verifyById()` fallback in `frontend/app.js` (`node --check` passed); MetaMask popup behavior not executed | **Requires manual browser / MetaMask verification** |
| **TC-16** | Incorrect blockchain network | Top banner `#networkAlert` appears and issue/revoke actions are blocked with friendly error | Network check logic updated in `frontend/app.js`; live MetaMask network switching not executed | **Requires manual browser / MetaMask verification** |
| **TC-17** | Contract address or ABI mismatch / undeployed node | Clear error message when `contract-config.js` is missing or node restarted without deploy | Added `BAD_DATA` / `"could not decode result data"` handling in `getFriendlyError()` | **Partially verified** *(code inspection + `node --check`; live browser trigger requires manual check)* |

---

## 4. Bugs Discovered and Fixed During Testing/Audit

1. **Read-Only Verification Blocked Without MetaMask (`frontend/app.js`):** `verifyById()` previously checked `if (!provider || ...)` before creating `ethers.JsonRpcProvider`, breaking public verification when MetaMask was absent. Fixed to use `JsonRpcProvider` directly without requiring `window.ethereum`.
2. **Stale File Verification UI (`frontend/app.js` & `frontend/index.html`):** Looking up a second Certificate ID kept the previous file hash result visible, and the `"Uploaded File Hash:"` label was placed outside `#verifyHashDisplay`. Both fixed.
3. **Silent Wallet Errors & Stale Admin UI (`frontend/app.js`):** `showGlobalError()` only logged to console, duplicate MetaMask event listeners were attached on reconnect, and disconnecting MetaMask did not hide the Admin Dashboard. All fixed.
4. **Unsafe Inline `onclick` in Admin Table (`frontend/app.js`):** Replaced inline `onclick="revokeFromTable('...')"` with safe DOM `addEventListener`.
5. **Missing Input Validation Tests (`test/CertificateVerification.js`):** Added 4 unit tests for empty `studentEmail`, `courseName`, `instituteName`, and `issueDate`.

---

## 5. Manual Browser & MetaMask Verification Checklist

Because automated tests cannot interact with the MetaMask browser extension UI, perform these steps manually after starting `npx hardhat node`, running `npx hardhat run scripts/deploy.js --network localhost`, and serving `frontend/` over HTTP:

1. **Public Verification Without MetaMask:** Open `http://localhost:8080` in an incognito window without MetaMask (or without connecting wallet), go to **Verify Certificate**, and verify a valid/unknown ID. Confirm no console errors occur.
2. **Wallet Connection & Rejection:** Click **Connect Wallet** → click **Reject** in MetaMask → verify the red `#globalErrorAlert` banner appears at the top. Click **Connect Wallet** → **Approve** with Account #0 → verify navbar shows shortened address and green dot.
3. **Wrong Network Warning:** Switch MetaMask to Ethereum Mainnet → verify `#networkAlert` appears and attempting to issue a certificate displays the wrong-network alert. Switch back to **Hardhat Local (31337)**.
4. **Non-Admin Rejection UI:** Switch MetaMask to Hardhat Account #1 → open **Issue Certificate** and **Admin Dashboard** → verify authorization warnings appear and admin table stays hidden.
5. **Issue, Verify File, and Revoke Flow:** Switch back to Account #0, issue `CERT-2026-001` with an uploaded PDF/image, verify it by ID, upload the original file (expect green match) and a modified copy (expect red mismatch), then revoke it in **Admin Dashboard** and re-verify (expect yellow `CERTIFICATE REVOKED` banner).
