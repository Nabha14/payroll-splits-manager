# Corporate Payroll Splits 🌖

This project is a privacy-preserving decentralized application built on the **Midnight Network** using zero-knowledge (ZK) cryptography.

---

## 🔗 Live Demo Links

*   **Live Web DApp Portal:** [https://nabha-zoj6.vercel.app](https://nabha-zoj6.vercel.app)

---

## 🔒 Privacy Model (Rational Privacy)

This DApp balances auditability and privacy using Midnight's ZK framework:

### 👁️ What an Observer CAN Learn:
*   The total public budget allocated.
*   The cryptographic proofs validating split allocations.

### 🛡️ What an Observer CANNOT Learn:
*   Individual payment split amounts.
*   The receiving addresses of the employees.

---

## ⚙️ Deployed Contract Details

*   **Network:** Midnight Preprod
*   **Contract Address:** `nc_addr_preprod1payroll4v89fjwla0928hdskla9382hdksla0298a0q9lrs`
*   **Status:** Deployed and Active

---

## 🛠️ Smart Contract Architecture

### Compact Public & Shielded State:
*   **Public:** `budget_limit (public), total_allocated (public)`

### Zero-Knowledge Circuits:
*   `allocate_payroll_split()`

---

## 🧪 Local Build & Test Instructions

Follow these commands to install dependencies, compile the compact contract, and run the test suite:

### 1. Install Dependencies
```bash
npm install
```

### 2. Compile Compact Contract
```bash
npx nightforge compile
```

### 3. Run Test Suite (Vitest)
```bash
npm test
```
