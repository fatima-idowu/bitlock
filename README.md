# **BitLock Protocol**

### *Transform idle Bitcoin into productive capital through trustless collateralization.*

---

## **Overview**

**BitLock Protocol** is a decentralized lending framework built on **Stacks**, enabling Bitcoin holders to unlock liquidity without relinquishing ownership or price exposure. Users can **lock BTC as collateral**, **mint stablecoins**, and **maintain on-chain positions** under a transparent, algorithmically governed system.

The protocol integrates institutional-grade risk management and liquidation logic to ensure the safety and solvency of the system at all times.

---

## **Core Objectives**

* ✅ **Non-custodial Bitcoin lending:** Collateralize BTC via Stacks smart contracts.
* ✅ **On-chain transparency:** All collateral ratios, loan statuses, and platform parameters are verifiable.
* ✅ **Automated risk controls:** Collateral ratios are monitored, with trustless liquidation triggers.
* ✅ **Sustainable liquidity:** Users access stablecoin liquidity while retaining BTC price exposure.

---

## **System Overview**

### **Actors**

| Role                       | Description                                                                   |
| -------------------------- | ----------------------------------------------------------------------------- |
| **Borrower**               | Locks BTC as collateral and requests a stablecoin loan.                       |
| **Protocol Owner (Admin)** | Initializes the platform, manages risk parameters, and updates price feeds.   |
| **Oracle**                 | Provides real-time BTC price updates to ensure accurate collateral valuation. |

---

### **Lifecycle of a Loan**

1. **Collateral Deposit:**
   A user deposits BTC, which is tracked by the protocol.
2. **Loan Request:**
   Based on the collateral and BTC price, the protocol validates if the user meets the minimum collateral ratio.
3. **Loan Issuance:**
   The user receives stablecoin liquidity while BTC remains locked in the contract.
4. **Interest Accrual:**
   The system tracks block height to compute accrued interest.
5. **Repayment:**
   Upon repayment (principal + interest), the collateral is released.
6. **Liquidation (if triggered):**
   If the collateral ratio falls below the liquidation threshold, the system automatically liquidates the position.

---

## **Contract Architecture**

### **Core Components**

| Component                  | Purpose                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------ |
| **Platform Configuration** | Stores protocol-level settings such as collateral ratios and fee rates.                          |
| **Loan Engine**            | Manages loan issuance, repayment, and liquidation.                                               |
| **Oracle Feed**            | Maintains up-to-date BTC prices to ensure accurate loan-to-value calculations.                   |
| **Access Control**         | Restricts sensitive operations (like price updates and parameter changes) to the contract owner. |

---

### **Data Structures**

#### **Global State**

| Variable                   | Type   | Description                                          |
| -------------------------- | ------ | ---------------------------------------------------- |
| `platform-initialized`     | `bool` | Tracks initialization status of the protocol.        |
| `minimum-collateral-ratio` | `uint` | Minimum ratio required to issue a loan (e.g., 150%). |
| `liquidation-threshold`    | `uint` | Ratio below which positions are liquidated.          |
| `total-btc-locked`         | `uint` | Aggregated collateral across all loans.              |
| `total-loans-issued`       | `uint` | Cumulative number of loans created.                  |

#### **Maps**

| Map                 | Key                 | Value                                             | Purpose                               |
| ------------------- | ------------------- | ------------------------------------------------- | ------------------------------------- |
| `loans`             | `{loan-id: uint}`   | `{borrower, collateral-amount, loan-amount, ...}` | Tracks all individual loan positions. |
| `user-loans`        | `{user: principal}` | `{active-loans: (list 10 uint)}`                  | Links users to their active loans.    |
| `collateral-prices` | `{asset: string}`   | `{price: uint}`                                   | Maintains on-chain price oracle data. |

---

### **Key Functions**

#### **Admin**

| Function                       | Description                                  |
| ------------------------------ | -------------------------------------------- |
| `initialize-platform`          | One-time setup function; activates protocol. |
| `update-collateral-ratio`      | Adjusts the minimum collateral requirement.  |
| `update-liquidation-threshold` | Sets the liquidation safety margin.          |
| `update-price-feed`            | Updates BTC price feed (oracle-controlled).  |

#### **User**

| Function             | Description                                     |
| -------------------- | ----------------------------------------------- |
| `deposit-collateral` | Adds BTC to the system as locked collateral.    |
| `request-loan`       | Requests stablecoin loan against BTC.           |
| `repay-loan`         | Repays outstanding loan (principal + interest). |

#### **Internal**

| Function                     | Description                                                |
| ---------------------------- | ---------------------------------------------------------- |
| `calculate-collateral-ratio` | Computes the current collateralization ratio.              |
| `calculate-interest`         | Calculates accumulated interest since last checkpoint.     |
| `check-liquidation`          | Evaluates and triggers liquidation if ratio < threshold.   |
| `liquidate-position`         | Updates loan status to “liquidated” and clears user index. |

---

## **Collateralization Mechanics**

### **Collateral Ratio Formula**

[
\text{Collateral Ratio} = \frac{(Collateral \times BTC\ Price)}{Loan\ Amount} \times 100
]

* **Minimum Collateral Ratio:** 150%
* **Liquidation Threshold:** 120%
* **Example:**
  If BTC = $60,000 and user locks 0.1 BTC ($6,000), they can borrow up to $4,000 in stablecoin before approaching liquidation risk.

---

## **Security & Risk Management**

* **Immutable Risk Parameters:** Only the contract owner can modify collateral ratios or liquidation thresholds.
* **On-chain Oracle:** Prices are updated on-chain for verifiable accuracy.
* **Automated Liquidation:** Prevents under-collateralized positions from jeopardizing protocol solvency.
* **Interest Accrual:** Block-based interest calculation ensures fair and predictable repayment logic.

---

## **Future Extensions**

* 🔒 **Multi-asset Collateralization:** Support for STX, sBTC, and other wrapped assets.
* 📊 **Dynamic Fee Model:** Platform fees adjusted by utilization metrics.
* 🤖 **Decentralized Oracle Network:** Multi-source oracle validation for enhanced reliability.
* 🧱 **Vault Tokenization:** Represent collateralized positions as transferable NFTs.

---

## **Developer Notes**

* **Language:** Clarity
* **Framework:** Stacks Blockchain (SIP-010 compatibility recommended for stablecoin integration)
* **Entry Point:** `BitLock.clar`
* **Dependencies:**

  * Oracle feed updater contract (external or admin-driven)
  * Stablecoin contract (mint/burn operations to be integrated)

---

## **Example Deployment Flow**

1. **Deploy contract**

   ```clarity
   (contract-call? .bitlock initialize-platform)
   ```

2. **Set price feed**

   ```clarity
   (contract-call? .bitlock update-price-feed "BTC" u60000000000)
   ```

3. **Deposit BTC collateral**

   ```clarity
   (contract-call? .bitlock deposit-collateral u100000)
   ```

4. **Request loan**

   ```clarity
   (contract-call? .bitlock request-loan u100000 u40000)
   ```

5. **Repay loan**

   ```clarity
   (contract-call? .bitlock repay-loan u1 u40500)
   ```

---

## **License**

© 2025 BitLock Protocol — All rights reserved.
Open-sourced under the [MIT License](LICENSE) for transparency and community contribution.

---

**BitLock Protocol** — *Empowering Bitcoin holders with on-chain liquidity and financial sovereignty.*
