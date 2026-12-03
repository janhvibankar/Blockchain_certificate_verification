# Viva & Interview Preparation Guide

> Technical Q&A tailored specifically to the **Blockchain Certificate Verification System** codebase — spanning beginner fundamentals, intermediate implementation details, and challenging architectural/security questions.

---

## Part 1: Beginner Concepts (Blockchain, Ethereum & Tools)

### Q1. What problem does this project solve?
**Answer:** Traditional paper and PDF certificates are easy to forge or edit, and verifying them with an institution takes days of manual emails or relies on a centralized database that can be hacked or go offline. This project stores immutable certificate records and SHA-256 file fingerprints in a Solidity smart contract so anyone can verify authenticity in seconds.

### Q2. What is a smart contract, and how is it used here?
**Answer:** A smart contract is self-executing code deployed to an Ethereum blockchain whose rules are enforced automatically by the network. In this project, [contracts/CertificateVerification.sol](../contracts/CertificateVerification.sol) enforces that only the contract `owner` can issue or revoke certificates, rejects duplicate Certificate IDs, and lets anyone query certificate records.

### Q3. Why did you use Hardhat?
**Answer:** Hardhat (`hardhat@2.29.1`) provides a complete local Ethereum development environment: Solidity `0.8.19` compilation, a local JSON-RPC node (`npx hardhat node` on `http://127.0.0.1:8545`, Chain ID `31337`) with 20 pre-funded test accounts, deployment scripting (`scripts/deploy.js`), and an automated Mocha/Chai test runner (`npx hardhat test`).

### Q4. What is MetaMask's role? Does a verifier need MetaMask?
**Answer:** MetaMask manages private keys and signs state-changing transactions (`issueCertificate` and `revokeCertificate`) via `window.ethereum` without exposing private keys to JavaScript. **Verifiers do not need MetaMask**: `verifyById()` in [frontend/app.js](../frontend/app.js) falls back to a read-only `ethers.JsonRpcProvider` (`http://127.0.0.1:8545`) when no wallet is connected.

### Q5. What is `ethers.js` and which version does this project use?
**Answer:** `ethers.js` is the JavaScript library connecting the frontend to Ethereum. The frontend loads **ethers.js v6 (`6.7.1`)** via CDN in `frontend/index.html` and uses `ethers.BrowserProvider` (for MetaMask), `ethers.JsonRpcProvider` (for read-only fallback), `provider.getSigner()`, and `new ethers.Contract(address, abi, signerOrProvider)`.

### Q6. What is the difference between a transaction and a `view` call?
**Answer:**
- **Transactions** (`issueCertificate`, `revokeCertificate`) modify blockchain state, require a MetaMask signature, consume gas, and are mined into a block (returning `tx.hash` and `receipt.blockNumber`).
- **`view` calls** (`verifyCertificate`, `getCertificate`, `certificateExists`, `getAllCertificateIds`, `getOwner`) only read state, require no signature, and cost zero gas when called externally.

### Q7. What is Chain ID `31337`?
**Answer:** Chain ID identifies a specific Ethereum network to prevent transaction replay across networks (Mainnet is `1`, Sepolia is `11155111`). Hardhat's local network uses Chain ID `31337`, configured in `hardhat.config.js` and checked in `app.js` via `checkNetwork()`.

---

## Part 2: Intermediate Implementation Questions

### Q8. What exact fields are stored in the `Certificate` struct?
**Answer:** Ten fields in `CertificateVerification.sol`:
`certificateId`, `studentName`, `studentEmail`, `courseName`, `instituteName`, `issueDate`, `certificateHash` (all `string`), `issuer` (`address`), `revoked` (`bool`), and `exists` (`bool`).

### Q9. Why does the `Certificate` struct need an `exists` boolean?
**Answer:** In Solidity, every key in `mapping(string => Certificate)` defaults to an all-zero struct (`""`, `address(0)`, `false`) even if it was never written. The `exists` flag (`true` upon issuance, `false` by default) unambiguously distinguishes an issued certificate from a nonexistent ID.

### Q10. Why do you maintain both `mapping(string => Certificate) private certificates` and `string[] private certificateIds`?
**Answer:** Solidity mappings allow O(1) lookup by `certificateId`, but mappings cannot be iterated or queried for their keys. Maintaining `certificateIds` lets `getAllCertificateIds()` return every issued ID so the Admin Dashboard can list all certificates.

### Q11. How does SHA-256 file-integrity verification work in the frontend?
**Answer:** In `calculateSHA256(file)` inside `frontend/app.js`, the browser reads the selected `File` into an `ArrayBuffer` (`await file.arrayBuffer()`) and passes it to the native Web Crypto API (`await crypto.subtle.digest("SHA-256", arrayBuffer)`). The 32-byte digest is formatted as a 64-character hex string and compared case-insensitively with `certData[6]` (`certificateHash`) retrieved from `getCertificate()`. The file never leaves the user's browser.

### Q12. Why store the SHA-256 hash on-chain instead of the PDF file itself?
**Answer:** Storing multi-megabyte PDFs on Ethereum would cost massive amounts of gas and bloat chain state, and could leak document contents publicly. A 64-character SHA-256 digest is tiny, deterministic, and detects even a 1-byte modification.

### Q13. How does the frontend know the deployed contract address and ABI?
**Answer:** `scripts/deploy.js` automatically reads the compiled ABI from `artifacts/contracts/CertificateVerification.sol/CertificateVerification.json` and writes `CONTRACT_ADDRESS`, `OWNER_ADDRESS`, `CHAIN_ID`, `NETWORK_NAME`, `RPC_URL`, and `CONTRACT_ABI` into `frontend/contract-config.js`, which `frontend/index.html` loads right before `app.js`.

### Q14. What do the `verifyCertificate()` status codes mean?
**Answer:** `verifyCertificate(string _certificateId)` returns `(uint8 status, string memory message)`:
- `0`: `"Certificate not found on blockchain"`
- `1`: `"Certificate is valid and verified on blockchain"`
- `2`: `"Certificate has been revoked by the institute"`

### Q15. How are smart contract events used?
**Answer:** `CertificateVerification.sol` emits `CertificateIssued(string indexed certificateId, string studentName, address indexed issuer)` and `CertificateRevoked(string indexed certificateId, address indexed revokedBy)`. These create permanent, searchable transaction logs on-chain for auditability.

---

## Part 3: Advanced & Challenging Audit Questions

### Q16. What happens if someone restarts `npx hardhat node`? Why do MetaMask errors happen afterward?
**Answer:** Hardhat's local node stores state in memory, so restarting it wipes all deployed contracts and issued certificates back to block `0`.
Two things break if you don't reset:
1. `frontend/contract-config.js` points to an address with no bytecode, causing `BAD_DATA` / `"could not decode result data"` errors until you re-run `npx hardhat run scripts/deploy.js --network localhost`.
2. MetaMask caches the previous transaction nonce for Account #0, causing `"Nonce too high"` errors until you clear MetaMask's activity tab data.

### Q17. Your contract marks `string indexed certificateId` in events. What actually gets stored in the event topic?
**Answer:** In Solidity/EVM, indexing a reference type (`string` or `bytes`) does **not** store the cleartext string in the log topic — it stores `keccak256(bytes(certificateId))`. That allows filtering for a known ID's hash, but you cannot recover the original ID string solely from the indexed topic without emitting a non-indexed copy.

### Q18. What happens if a `certificateHash` is entered manually as `"hello"` or `"   "`? Does the smart contract stop it?
**Answer:** No. `CertificateVerification.sol` only checks `require(bytes(_certificateHash).length > 0, ...)` — it does not enforce 64-hex-character SHA-256 formatting or reject whitespace-only strings (`"   "`). In the UI, `.trim()` rejects whitespace-only inputs, and uploading a file computes a valid 64-char SHA-256 digest, but direct contract calls bypass UI validation. Using `bytes32` in a v2 contract would enforce fixed 256-bit hashes and reduce gas costs.

### Q19. Isn't storing `studentEmail` and `studentName` on a public blockchain a privacy issue?
**Answer:** Yes — on a public network like Ethereum Mainnet or Sepolia, `getCertificate()` and `getAllCertificateIds()` are `public view`, meaning anyone can enumerate every student's name and email. For production, PII should remain off-chain (or be stored as salted commitments / encrypted payloads) while keeping only verification proofs/hashes on-chain.

### Q20. What scalability bottleneck exists in `getAllCertificateIds()`?
**Answer:** `getAllCertificateIds()` returns the entire `certificateIds` array in a single `view` call. With thousands or tens of thousands of certificates, returning and decoding the full array — followed by the frontend's `for (const id of certIds)` loop calling `getCertificate(id)` sequentially — will become slow or exceed RPC call gas/size limits. Pagination (`offset`, `limit`) and off-chain event indexing solve this in production.

### Q21. Why can't a revoked certificate be un-revoked?
**Answer:** `revokeCertificate()` sets `certificates[_certificateId].revoked = true` and enforces `require(!certificates[_certificateId].revoked, "Certificate is already revoked")`. There is intentionally no `unrevokeCertificate()` function so revocation acts as an irreversible invalidation record; if a mistake happened, a new certificate with a new unique ID must be issued.

### Q22. How does your frontend prevent XSS when displaying blockchain strings in the Admin Dashboard table?
**Answer:** In `loadAdminDashboard()`, all blockchain strings (`certificateId`, `studentName`, `courseName`, `issueDate`) are passed through `escapeHtml()` before insertion into `row.innerHTML`, and the row's **Revoke** button attaches its click handler via `addEventListener("click", () => revokeFromTable(certData[0]))` rather than interpolating strings into an inline `onclick="..."` HTML attribute.

### Q23. What if someone modifies just 1 pixel of a certificate PNG or re-saves a PDF without changing visible text?
**Answer:** Because SHA-256 operates on raw file bytes, changing even 1 pixel or re-saving a PDF with updated metadata/compression produces a completely different SHA-256 hash and fails file-integrity verification. Verifiers must check the **exact original file** issued by the institution.

### Q24. Could a non-owner call `issueCertificate()` by calling the contract directly (bypassing the UI)?
**Answer:** No. Even though the frontend hides the admin panel for non-owners (`isContractOwner`), real enforcement lives on-chain in `modifier onlyOwner()`, which checks `require(msg.sender == owner, ...)` inside the EVM and reverts any unauthorized transaction.

### Q25. What tests verify your smart contract, and what cannot be verified by Hardhat tests alone?
**Answer:** [test/CertificateVerification.js](../test/CertificateVerification.js) contains **31 automated Mocha/Chai unit tests** verifying deployment, issuance, retrieval, duplicate rejection, `onlyOwner` access control, revocation, verification statuses (`0`/`1`/`2`), events, empty-input validation for all 7 fields, and multi-certificate isolation. Hardhat tests do **not** test browser DOM interactions, Web Crypto API in a live browser, or MetaMask extension popups — those require manual browser testing or end-to-end browser automation.
