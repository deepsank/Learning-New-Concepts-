# BillDesk ↔ Bank Corporate Banking Integration
### REST API Callback Flow with Maker-Checker Approval

---

## Overview

This document describes the end-to-end payment flow between **BillDesk** (payment gateway) and the **Bank** (corporate bank) using a REST API callback model, including Maker-Checker approval, Auto-Approval by Maker, and all browser redirection scenarios.

---

## System Architecture

```
Customer Browser  →  Merchant Site  →  BillDesk  →  Bank API
                                                         ↓
                                                  Maker Reviews
                                                         ↓
                                          ┌──────────────┴──────────────┐
                                          ↓                             ↓
                                   Auto-Approval               Submit to Checker
                                   (Maker decides)              Approves / Rejects
                                          ↓                             ↓
                                   Bank → BillDesk Callback  (async, no browser wait)
                                          ↓
                                 Customer sees Result on Merchant Site
```

---

## Step-by-Step Flow

---

### Step 1 — Customer Initiates Payment on Merchant Site

- Customer shops on a merchant website and proceeds to checkout.
- Selects **"Net Banking / Corporate Banking → Bank"** as the payment method.
- Clicks **Pay**.
- Merchant sends the order details to BillDesk.

---

### Step 2 — BillDesk Calls Bank REST API (Server-to-Server)

BillDesk makes a **POST** to Bank's registered payment initiation endpoint:

```
POST https://api.bank.in/payments/billdesk/initiate
```

```json
{
  "merchantId": "MERC001",
  "orderId": "ORD-9921",
  "amount": "5000.00",
  "currency": "INR",
  "customerId": "CUST-442",
  "callbackUrl": "https://billdesk.com/response",
  "hash": "A3F9...computed HMAC-SHA256"
}
```

**Simultaneously**, BillDesk sends an **HTTP 302 redirect** to the customer's browser:

```
302 Location: https://corporate.bank.in/login?txnId=TXN1234&orderId=ORD-9921&hash=...
```

> Customer's browser lands on the **Bank login page** in the same tab.

---

### Step 3 — Bank Validates Incoming Hash

Bank backend receives BillDesk's REST call and **immediately verifies the HMAC-SHA256 hash**.

| Result | Action |
|--------|--------|
| ✅ Hash Valid | Create transaction as `PENDING_MAKER`, return ACK to BillDesk |
| ❌ Hash Invalid | Return error to BillDesk, customer redirected to merchant failure page immediately |

**ACK Response to BillDesk:**
```json
{
  "status": "RECEIVED",
  "txnId": "TXN1234567890",
  "message": "Request received, pending internal approval"
}
```

---

### Step 4 — Customer Logs In & Confirms on Bank Portal

- Customer lands on Bank Corporate Banking login page.
- Enters credentials and authenticates.
- Sees a **Payment Confirmation screen** showing merchant name, amount, and order ID.
- Clicks **Confirm** → this submission triggers the **Maker role**.

---

### Step 5 — Maker Decides: Auto-Approve or Submit to Checker

This is the **key decision point**. After the Maker reviews the transaction, they have two paths:

---

#### Path A — Maker Enables Auto-Approval ✅

- Maker marks the transaction for **auto-approval** (no checker required).
- Transaction moves directly to `SENT_TO_GATEWAY`.
- Bank backend immediately calls BillDesk's callback URL (server-to-server).
- **Browser is redirected from the Maker screen** based on the gateway response.

**Redirections from Maker screen (Auto-Approval path):**

| Gateway Response | Browser Redirect | Message Shown |
|-----------------|-----------------|---------------|
| Success | Merchant success page | ✅ Payment confirmed + Auth code |
| Failure | Merchant failure page | Failure reason, can retry |
| Hash mismatch on response | `/payment/result?status=HASH_FAILURE` | ⚠️ Do NOT retry, contact support |
| Network/system error | `/payment/result?status=ERROR` | System error, contact support |

```javascript
// After Maker submits with auto-approval, poll for immediate gateway result
setInterval(async () => {
  const res  = await fetch(`/payment/status/${txnId}`);
  const data = await res.json();

  if (data.status === 'GATEWAY_SUCCESS') {
    window.location.href = data.merchantSuccessUrl;
  } else if (data.status === 'GATEWAY_FAILURE') {
    window.location.href = data.merchantFailureUrl;
  } else if (data.status === 'HASH_MISMATCH_RESPONSE') {
    window.location.href = `/payment/result?status=HASH_FAILURE&txnId=${txnId}`;
  } else if (data.status === 'SYSTEM_ERROR') {
    window.location.href = `/payment/result?status=ERROR&txnId=${txnId}`;
  }
  // else keep polling...
}, 3000);
```

---

#### Path B — Maker Submits to Checker 🕐

- Maker clicks **Submit for Checker Approval**.
- Transaction moves to `PENDING_CHECKER`.
- Checker is notified via email/internal notification.
- **Browser is redirected immediately from the Maker screen** with a pending message.

> ⚠️ The browser does **not** wait for the Checker. Checker approval is fully async and can take minutes, hours, or longer.

**Maker screen redirects immediately to:**

```
/payment/result?status=PENDING&txnId=TXN1234567890
```

With message:
```
Your payment request has been submitted for checker approval.
You will be notified once it is reviewed. Reference: TXN1234567890
```

The customer/maker can close the browser. There is **no polling** for checker outcome.

---

### Step 6 — Checker Approves or Rejects (Async, No Browser)

A second authorized Bank user (the **Checker**) logs into the portal independently and reviews pending transactions.

> ⚠️ The Maker **cannot** approve their own transaction (4-eyes principle).
> ⚠️ There is **no customer browser session** at this point — this is fully backend/async.

#### If Checker Approves:
- Transaction moves to `CHECKER_APPROVED` → `SENT_TO_GATEWAY`.
- Bank backend calls BillDesk's callback URL (server-to-server) with success.
- BillDesk notifies merchant asynchronously.
- Customer may receive a **notification (email/SMS)** with the result.

#### If Checker Rejects:
- Transaction moves to `CHECKER_REJECTED`.
- Bank calls BillDesk callback with rejection.
- BillDesk notifies merchant asynchronously.
- Maker is notified via email/internal alert with checker's remarks.

> Neither of these outcomes triggers a browser redirect — the customer's browser session is long gone.

---

### Step 7 — Bank Calls BillDesk Callback (Server-to-Server)

This happens in **both** Auto-Approval and Checker-Approval paths, but timing differs:

- **Auto-Approval** → happens immediately while Maker is still on screen.
- **Checker path** → happens asynchronously after checker acts (no live browser).

```
POST https://billdesk.com/response
```

**On Success:**
```json
{
  "txnId": "TXN1234567890",
  "orderId": "ORD-9921",
  "status": "SUCCESS",
  "authCode": "AUTH-7821",
  "amount": "5000.00",
  "hash": "B7C2...computed HMAC"
}
```

**On Rejection / Failure:**
```json
{
  "txnId": "TXN1234567890",
  "orderId": "ORD-9921",
  "status": "REJECTED",
  "reason": "Payment rejected by authorizer",
  "hash": "D4E1...computed HMAC"
}
```

---

### Step 8 — Customer Sees Final Result

- **Auto-Approval path** → Customer is redirected to merchant success/failure page **from the Maker screen** in real time.
- **Checker path** → Customer receives result via **email/SMS notification**. No browser redirect.

---

## Transaction Status Lifecycle

```
PENDING_MAKER
  └── PENDING_MAKER (Maker reviews)
        │
        ├── [Auto-Approval enabled by Maker]
        │     └── SENT_TO_GATEWAY
        │           ├── GATEWAY_SUCCESS          ← BillDesk confirmed (terminal)
        │           ├── GATEWAY_FAILURE          ← BillDesk declined (terminal)
        │           ├── HASH_MISMATCH_RESPONSE   ← Response tampered (terminal)
        │           └── CALLBACK_FAILED          ← Network error on callback
        │
        └── [Maker submits to Checker]
              └── PENDING_CHECKER
                    ├── CHECKER_REJECTED          ← Checker rejected (terminal, async)
                    └── CHECKER_APPROVED
                          └── SENT_TO_GATEWAY
                                ├── GATEWAY_SUCCESS        ← (terminal, async)
                                ├── GATEWAY_FAILURE        ← (terminal, async)
                                ├── HASH_MISMATCH_RESPONSE ← (terminal, async)
                                └── CALLBACK_FAILED        ← (terminal, async)
```

---

## All Redirect Scenarios

### From Maker Screen (Browser is Live)

| Scenario | Internal Status | Browser Redirect | Message Shown |
|----------|----------------|-----------------|---------------|
| Incoming hash from BillDesk is invalid | `HASH_MISMATCH_REQUEST` | Merchant failure page | Security validation failed, no debit |
| Maker submits to checker | `PENDING_CHECKER` | `/payment/result?status=PENDING` | Submitted for checker approval, you will be notified |
| Auto-approval: gateway success | `GATEWAY_SUCCESS` | Merchant success page | ✅ Payment confirmed + Auth code |
| Auto-approval: gateway failure | `GATEWAY_FAILURE` | Merchant failure page | Failure reason shown, can retry |
| Auto-approval: response hash invalid | `HASH_MISMATCH_RESPONSE` | `/payment/result?status=HASH_FAILURE` | ⚠️ Do NOT retry, contact support |
| Auto-approval: system/network error | `SYSTEM_ERROR` | `/payment/result?status=ERROR` | Unexpected error, contact support |
| Session expired before Maker acts | `SESSION_EXPIRED` | `/payment/result?status=SESSION_EXPIRED` | Session expired, login to check status |

### Checker Path (Async — No Browser Redirect, Notify via Email/SMS)

| Scenario | Internal Status | Notification Sent |
|----------|----------------|-------------------|
| Checker approved, gateway success | `GATEWAY_SUCCESS` | Customer + Maker notified of success |
| Checker approved, gateway failure | `GATEWAY_FAILURE` | Customer + Maker notified of failure |
| Checker rejected | `CHECKER_REJECTED` | Maker notified with checker remarks |
| BillDesk timeout before checker acts | `EXPIRED` | Maker notified, request timed out |
| Network failure on Bank→BillDesk callback | `CALLBACK_FAILED` | Support team alerted, retry 3x |

---

## Browser Redirection — How It Works

| What | Mechanism |
|------|-----------|
| BillDesk → Bank login page | HTTP 302 redirect from BillDesk to Bank login URL |
| Auto-approval: waiting for gateway | Browser polls `/payment/status/{txnId}` every 3 seconds via AJAX |
| Auto-approval result arrives | Poll response contains `redirectUrl`, JS does `window.location.href` |
| Maker submits to checker | Immediate redirect to pending page — browser session ends here |
| Checker acts (async) | No browser redirect — email/SMS notification sent instead |

---

## Full Flow Diagram

```
Customer Browser         BillDesk            Bank Backend           Bank Portal (Maker/Checker)
      │                     │                     │                            │
      │── Click Pay ────────>│                     │                            │
      │                     │── POST /initiate ──>│                            │
      │                     │<── ACK (txnId) ─────│                            │
      │<── 302 → Bank ───────│                     │                            │
      │                     │                     │                            │
      │── Login & Confirm ──────────────────────────────────────────────────────│
      │                     │                     │                            │
      │                     │              ┌──────┴──────┐                     │
      │                     │         Auto-Approve   Submit to Checker         │
      │                     │              │              │                    │
      │                     │              │         PENDING_CHECKER           │
      │<── Redirect: PENDING ────────────────────────────│                    │
      │    (browser session ends)           │              │                   │
      │                     │              │         [Checker acts async]──────│
      │                     │<── callback ─│              │                    │
      │<── Redirect: result ─────────────────             │                    │
      │    (SUCCESS/FAILURE)│              │         Bank→BillDesk callback    │
      │                     │<─────────────────────────────────────────────────│
      │                     │                     │                            │
      │  [Email/SMS for checker path result]       │                            │
```

---

## Security Highlights

- **Hash verified twice** — on incoming BillDesk request AND on outgoing response.
- **4-eyes enforced** — Maker and Checker must be different users at the service layer, not just the UI.
- **DB is ground truth** — result pages always read from DB status, never trust URL parameters alone.
- **Immutable audit log** — every state transition is recorded with user, timestamp, and remarks.
- **CSRF exemption only for callback** — `/billdesk/response` is exempt; all other endpoints remain protected.
- **Retry with backoff** — Bank→BillDesk callback retries 3 times with exponential backoff before marking `CALLBACK_FAILED`.
- **Timeout handling** — if BillDesk times out before checker acts, Bank marks transaction `EXPIRED` and rejects any late approvals.
- **No browser dependency for checker path** — checker approval is fully async; outcome delivered via notification, not browser redirect.

---

*Document covers: BillDesk REST API integration · Bank Corporate Banking · Maker-Checker approval · Auto-Approval by Maker · Browser redirect flow · Java Spring Boot implementation*
