# Setup and Deployment Guide

This guide covers everything needed to install, compile, test, deploy, and run the **Blockchain Certificate Verification System** locally.

---

## 1. Prerequisites

| Requirement | Minimum / Tested Version | Notes |
|---|---|---|
| **Node.js** | v18+ (verified on `v20.20.2`) | JavaScript runtime for Hardhat |
| **npm** | v8+ (verified on `10.8.2`) | Installed with Node.js |
| **MetaMask** | Latest browser extension | Needed for signing admin transactions (Issue / Revoke) |
| **HTTP Server** | Python 3, `npx http-server`, or VS Code Live Server | Required to serve `frontend/` over `http://` |
| **Git** | Any recent version | To clone the repository |

Verify your environment:
```bash
node --version
npm --version
```

---

## 2. Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/janhvibankar/blockchain-certificate-verification.git
   cd blockchain-certificate-verification
   ```

2. **Install Node.js dependencies:**
   ```bash
   npm install
   ```
   This installs `hardhat` (`^2.22.0`), `@nomicfoundation/hardhat-toolbox` (`^4.0.0`), and `dotenv` (`^16.4.5`) using `package-lock.json`.

3. **Environment variables (optional for local use):**
   Local Hardhat development requires **no `.env` file**. Hardhat automatically uses its built-in local accounts on `http://127.0.0.1:8545`.
   If you want to inspect the template for future testnet work, see [`.env.example`](../.env.example). Never commit a `.env` file containing real private keys.

---

## 3. Compile and Run Automated Tests

1. **Compile the smart contract:**
   ```bash
   npx hardhat compile
   ```
   Expected output: `Compiled 1 Solidity file successfully (evm target: paris).`

2. **Run the unit test suite:**
   ```bash
   npx hardhat test
   ```
   Expected output: `31 passing` tests from [test/CertificateVerification.js](../test/CertificateVerification.js).

---

## 4. Start the Local Blockchain Node

Open **Terminal 1** in the project root and run:
```bash
npx hardhat node
```
- Starts a local JSON-RPC Ethereum node at `http://127.0.0.1:8545` with Chain ID `31337`.
- Prints 20 pre-funded test accounts (10,000 ETH each) and their development private keys.
- **Keep Terminal 1 running** for as long as you use the DApp.
- Note: Stopping `npx hardhat node` erases all in-memory blockchain state (deployed contracts and issued certificates).

---

## 5. Deploy the Smart Contract

Open **Terminal 2** in the project root and run:
```bash
npx hardhat run scripts/deploy.js --network localhost
```
What [scripts/deploy.js](../scripts/deploy.js) does automatically:
1. Connects to `http://127.0.0.1:8545` using Hardhat Account #0 (`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266` on a fresh node).
2. Deploys `CertificateVerification`.
3. Writes deployment metadata to `deployments/contract-address.json`.
4. Extracts the ABI from `artifacts/contracts/CertificateVerification.sol/CertificateVerification.json` and writes `frontend/contract-config.js`.

You do **not** need to manually copy-paste the contract address or ABI into `frontend/app.js`.

---

## 6. Configure MetaMask

### Step A: Add the Hardhat Local Network
1. Open MetaMask → click the network selector → **Add a network** → **Add a network manually**.
2. Enter:
   - **Network Name:** `Hardhat Local`
   - **New RPC URL:** `http://127.0.0.1:8545`
   - **Chain ID:** `31337`
   - **Currency Symbol:** `ETH`
3. Click **Save** and switch to **Hardhat Local**.

### Step B: Import the Admin Account (Account #0)
1. In **Terminal 1** (where `npx hardhat node` is running), copy the private key displayed under **Account #0** (`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`).
2. In MetaMask, click the account icon → **Import Account** → paste the private key → click **Import**.
3. **Important:** Hardhat's deterministic test accounts are publicly known across all Hardhat installations. Never send real funds to these addresses or use them on Ethereum Mainnet or public testnets.

---

## 7. Start the Frontend

Serve `frontend/` over HTTP (`localhost` or `127.0.0.1`). Do **not** double-click `frontend/index.html` (`file://`), because MetaMask does not inject `window.ethereum` on `file://` URLs and the browser's `crypto.subtle` API requires a secure context.

Choose one of the following:

- **Option 1 — Python HTTP server:**
  ```bash
  cd frontend
  python -m http.server 8080
  ```
  Open <http://localhost:8080>.

- **Option 2 — Node.js `http-server`:**
  ```bash
  npx http-server frontend -p 8080
  ```
  Open <http://localhost:8080>.

- **Option 3 — VS Code Live Server:**
  Right-click `frontend/index.html` → **Open with Live Server**.

---

## 8. Troubleshooting

### 1. `Smart contract not found at the configured address on this network` / `BAD_DATA`
- **Cause:** `npx hardhat node` was restarted (wiping its state), or `scripts/deploy.js` has not been run yet.
- **Fix:** Ensure `npx hardhat node` is running, run `npx hardhat run scripts/deploy.js --network localhost`, and refresh the browser (`Ctrl+F5` / `Cmd+Shift+R`).

### 2. `Nonce too high` or `Invalid nonce` in MetaMask
- **Cause:** Hardhat node restarted at block `0`, while MetaMask still caches a higher transaction nonce from the previous session.
- **Fix:** In MetaMask, go to **Settings → Advanced → Clear activity tab data** (or reset account activity).

### 3. `Wrong network detected` banner
- **Cause:** MetaMask is connected to another network (e.g., Mainnet `1` or Sepolia `11155111`) instead of `31337`.
- **Fix:** Switch MetaMask to **Hardhat Local (Chain ID: 31337)**.

### 4. `Access denied: Only the institute admin can perform this action`
- **Cause:** The currently selected MetaMask account is not the deployer (`owner`) address shown in the **About** tab.
- **Fix:** Switch MetaMask to the imported deployer account (Hardhat Account #0).

### 5. `Web Crypto API is unavailable`
- **Cause:** Accessing the frontend via a non-localhost LAN IP over plain `http://` or via `file://`.
- **Fix:** Access via `http://localhost:<port>` or `http://127.0.0.1:<port>`.

### 6. `ethers` fails to load in the browser
- **Cause:** [frontend/index.html](../frontend/index.html) loads `ethers@6.7.1` from `cdnjs.cloudflare.com`. If you are completely offline without cached CDN assets, `ethers` will be undefined.
- **Fix:** Ensure internet connectivity when loading the page (local blockchain calls still stay on `127.0.0.1:8545`).
