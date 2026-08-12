# ⚠️ Trade Fail Management

## 📌 Overview

A trade fail occurs when a transaction does not settle successfully on the expected settlement date.

Trade fails can create financial, operational and counterparty risks. Investment Banking Operations teams therefore investigate the reason for the failure, coordinate with relevant stakeholders and ensure timely resolution.

---

## 🧩 Practical Case Study

### Scenario

A securities trade was successfully executed and matched between two counterparties.

However, the transaction failed to settle on the scheduled settlement date.

### Trade Details

| Field               | Details               |
| ------------------- | --------------------- |
| Trade Type          | Equity                |
| Transaction         | Buy                   |
| Quantity            | 10,000 shares         |
| Trade Price         | ₹500                  |
| Trade Date          | T                     |
| Expected Settlement | T+1                   |
| Status              | **Settlement Failed** |

> **Note:** This is a simulated scenario created for educational purposes. No real client or transaction information is used.

---

## 🔎 Step 1 — Identify the Break

The Operations team receives a settlement exception indicating that the securities were not delivered as expected.

### Initial checks

* Trade status
* Settlement status
* Security quantity
* Settlement date
* Counterparty details
* Settlement instructions
* Available securities
* Custodian information

---

## 🔍 Step 2 — Investigate the Root Cause

After reviewing the transaction details, the Operations Analyst identifies that the **settlement instruction contains an incorrect account reference**.

### Root Cause

**Incorrect Settlement Instruction → Securities cannot be delivered to the intended account → Settlement failure**

---

## 🛠️ Step 3 — Corrective Action

The Operations team:

1. Validates the correct settlement instruction.
2. Coordinates with the relevant internal/custodian team.
3. Updates or corrects the settlement instruction through the appropriate process.
4. Reprocesses the failed settlement.
5. Monitors the transaction until settlement confirmation.

---

## 🔄 Step 4 — Reprocessing

After the settlement instruction is corrected, the transaction is submitted for settlement again.

### Process

**Failed Trade**

↓

**Root Cause Identified**

↓

**Settlement Instruction Corrected**

↓

**Trade Reprocessed**

↓

**Settlement Confirmed**

---

## ✅ Step 5 — Resolution

The transaction successfully settles after the corrective action.

The Operations Analyst then:

* Confirms successful settlement.
* Updates the relevant records.
* Closes the exception.
* Documents the root cause.
* Records the resolution.
* Identifies whether preventive action is required.

---

## 📊 Root Cause Analysis

| Area               | Finding                                            |
| ------------------ | -------------------------------------------------- |
| Trade Status       | Matched                                            |
| Settlement Status  | Failed                                             |
| Primary Cause      | Incorrect settlement instruction                   |
| Operational Impact | Settlement delay                                   |
| Corrective Action  | Settlement instruction corrected                   |
| Final Status       | Successfully settled                               |
| Preventive Control | Validate settlement instructions before settlement |

---

## 🛡️ Preventive Controls

Trade failures can be reduced through effective operational controls such as:

* Accurate settlement instructions
* Pre-settlement validation
* Automated matching
* Exception monitoring
* Data quality checks
* Timely escalation
* Reconciliation
* Counterparty communication

---

## 🎯 Key Learning

This case demonstrates the importance of **root-cause analysis and exception management** within Investment Banking Operations.

A strong Operations Analyst should not simply identify that a trade has failed. The analyst should understand:

**What failed? → Why did it fail? → Who needs to act? → What needs to be corrected? → Has the trade settled successfully? → How can the issue be prevented?**

---

## 👤 Portfolio

**Shashwat Srivastava**

Finance | Investment Banking Operations | AML/KYC | Financial Markets

*This is a simulated educational case study created for professional learning purposes.*
