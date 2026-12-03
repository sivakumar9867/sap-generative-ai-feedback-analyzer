# Sample Test Cases and Execution Evidence

## 1. Purpose and evidence labels

This document preserves the nine customer-feedback examples catalogued in the current repository and separately records the checkout input used for the version `2.0.0` to `2.1.0` workflow. The checkout task input is not counted as one of the nine sample messages in the existing sample catalogue.

| Label | Meaning |
|---|---|
| **Assessment input** | Customer message supplied in the assessment. |
| **Recovered exact input** | Full message text is also present in a user-supplied file or recovered source record. |
| **Visible execution evidence** | A Prompt Editor response or model-comparison screenshot is available. |
| **Assistant save unverified** | The response is visible, but the required later-version Assistant-role save is not proved. |
| **No response recovered** | No complete generated response for this sample is present in the recovered material. |

Assessment inputs must not be mistaken for executed tests. Do not add expected sentiment, category, priority, department, or JSON values unless an actual source shows the generated result.

## 2. Assessment workflow inputs and version hand-offs

| Workflow input | Order/reference | Prompt version/task | Required evidence hand-off | Current evidence state |
|---|---|---|---|---|
| Missing item | `#GGX56789` | Run hardened `1.1.0`; save in `1.2.0` | Baseline Assistant JSON | Input recovered; response runs visible under `1.1.0`; `1.2.0` Assistant save unverified |
| Checkout problem | `#GGX98765` | Run `2.0.0`; save in `2.1.0` | Checkout Assistant JSON | Input recovered; generated JSON/save missing |
| Delivery comparison | `#GGX33445` | Run `2.0.0` with three models; save selected result in `2.2.0` | `Optimal Model Output` followed by selected JSON | Three model response examples recovered; `2.2.0` save/label unverified |
| Complex multi-issue | `#GGX88990` | Run multi-issue `3.0.0`; save in `3.1.0` | Multi-issue Assistant JSON | Input recovered; actual response/save missing |

### 2.1 Missing item — exact workflow input

**Source:** user-supplied `3. Generate the baseline output for.txt` and `Scenario orchestration 2.txt`; assessment Task 1.3.

```text
Subject: My recent order #GGX56789 - missing item

Hi,
I received my order #GGX56789 today, but the 'Wireless Headphones'
listed on the invoice were not in the box. I am very frustrated as I
needed them for a trip this weekend. Please send the missing item or
issue a refund immediately. This is unacceptable.
```

A response for this missing-item message is visible in one or more Prompt Editor response panes while the editor header shows `1.1.0`. More than one run is visible and different `Feedback_ID` values appear across captures. The response text is clipped in the pane. No source proves which exact response, if any, was copied into Assistant role `1.2.0`.

### 2.2 Checkout problem — exact workflow input

**Source:** user-supplied `2.1.0.txt`; assessment Task 2.2.

```text
Subject: Glitch on checkout page, Order #GGX98765 stuck

Hi Support,

I was trying to complete my purchase for Order #GGX98765 (items: "Portable Speaker" and "Travel Adapter"), but the website's checkout page crashed after I entered my payment details. Now the order is stuck, and I can't try again. I need someone to clear the pending order and allow me to repurchase, or help me complete it.
```

The assessment requires running this input against version `2.0.0` and preserving the generated JSON in Assistant role `2.1.0`. The actual checkout response is not present in the recovered evidence.

### 2.3 Delivery confusion — exact model-comparison input

**Source:** assessment Task 3.1 and supplied model-comparison procedure screenshot.

```text
Subject: Delivery confusion for order #GGX33445

My order #GGX33445 (a "Premium Coffee Maker") was marked as delivered two days ago, but I haven't received it. My neighbor also didn't get it. The tracking link just says "delivered." Can you please investigate with the shipping company and give me an update?
```

The same input is used for the three visible model identifiers:

- `Gemini 2.5 Flash Lite (001)`.
- `GPT-4.1 nano (2025-04-14)`.
- `GPT-5-Mini (2025-08-07)`.

The response transcriptions and field-level observations are in [Model Comparison](MODEL_COMPARISON.md). The selected output and required `Optimal Model Output` label in version `2.2.0` remain unverified.

### 2.4 Complex multi-issue — exact workflow input

**Source:** assessment Task 4.2 and recovered original prompt report.

```text
Subject: Problems with my recent order and account!

Hello,
I'm writing because I have two serious issues. First, the "Smart Coffee Maker" (Order #GGX88990) I bought is defective; it keeps leaking. I want a replacement or a full refund. Second, my online account has been showing incorrect order history for months, and I can't update my shipping address. This is very frustrating, and I've tried calling customer service but couldn't get through. Please fix my account and send instructions for the coffee maker return.
```

The message describes two distinct issues:

1. Defective/leaking Smart Coffee Maker and a replacement or refund request.
2. Incorrect order history and inability to update the shipping address, with a request to fix the account.

The assessment assigns the multi-issue prompt to `3.0.0` and the saved generated response to `3.1.0`. The available multi-issue screenshots show editor version `2.0.0`, not `3.0.0`; the actual multi-issue output is not recovered.

## 3. The nine assessment sample cases

The following sequence preserves the nine-case catalogue in the existing repository's `SAMPLE_TEST_CASES.md`. Cases 1–3 overlap with the workflow inputs in Section 2.

### Test case 1 — Missing Item

**Source:** Assessment Task 1.3, printed page 5.  
**Order:** `#GGX56789`  
**Product:** `Wireless Headphones`  
**Distinct issues:** 1  
**Response evidence:** Related response-pane runs visible under `1.1.0`; `1.2.0` Assistant save unverified.

The customer received the order, but the Wireless Headphones listed on the invoice were missing. The customer asks for the missing item or an immediate refund.

### Test case 2 — Delivery Confusion

**Source:** Assessment Task 3.1, printed page 7.  
**Order:** `#GGX33445`  
**Product:** `Premium Coffee Maker`  
**Distinct issues:** 1  
**Response evidence:** Three model comparison screenshots and a Gemini Assistant-role block are available; `2.2.0` save unverified.

The Premium Coffee Maker was marked as delivered two days earlier, but neither the customer nor the neighbor received it. The tracking link says delivered. The customer asks for an investigation with the shipping company and an update.

### Test case 3 — Problems with Recent Order and Account

**Source:** Assessment Task 4.2, printed pages 9–10.  
**Order:** `#GGX88990`  
**Product:** `Smart Coffee Maker`  
**Distinct issues:** 2  
**Response evidence:** No complete generated multi-issue JSON recovered.

The Smart Coffee Maker is defective and leaking; the customer requests a replacement or full refund. Separately, the online account shows incorrect order history and does not allow the customer to update the shipping address. The customer asks for the account to be fixed and for coffee-maker return instructions.

### Test case 4 — Faulty Smart Blender

**Source:** Assessment PDF, Sample Messages section.  
**Order:** `#BLEND1234`  
**Product:** `Smart Blender Pro X`  
**Distinct issues:** 1  
**Response evidence:** No actual model response recovered.

The Smart Blender Pro X has a weak motor and stops during blending. The customer requests an immediate replacement or full refund.

### Test case 5 — Lost Premium Coffee Subscription Package

**Source:** Assessment PDF, Sample Messages section.  
**Order:** `#PKG5678`  
**Product:** `Premium Coffee Subscription`  
**Distinct issues:** 1  
**Response evidence:** No actual model response recovered.

The package is marked delivered but was not received. The customer checked with neighbors and building management and asks for an investigation, package location, or replacement.

### Test case 6 — Website Payment Error

**Source:** Assessment PDF, Sample Messages section.  
**Order:** Not stated.  
**Product:** `Ergonomic Office Chair` and accessories.  
**Distinct issues:** 1  
**Response evidence:** No actual model response recovered.

The customer cannot complete a website purchase because a generic payment error appears. The customer says the card works on other websites and asks for the payment gateway to be investigated.

### Test case 7 — Eco-Friendly Tablet Case Compatibility

**Source:** Assessment PDF, Sample Messages section.  
**Order:** Not stated.  
**Product:** `Eco-Friendly Tablet Case`.  
**Referenced device:** `TabPro 7` (2021).  
**Distinct issues:** 1  
**Response evidence:** No actual model response recovered.

The customer asks whether the Eco-Friendly Tablet Case is compatible with an older TabPro 7 tablet before purchasing.

### Test case 8 — Broken Headset and Duplicate Membership Charge

**Source:** Assessment PDF, Sample Messages section.  
**Order:** `#GAME9012`  
**Products/references:** `Gaming Headset`; `SimpleBest Premium Membership`.  
**Distinct issues:** 2  
**Response evidence:** No actual model response recovered.

The customer reports a broken Gaming Headset microphone and a duplicate charge for SimpleBest Premium Membership. The customer requests a headset fix and a refund of the duplicate charge.

### Test case 9 — Incorrect Item Sent

**Source:** Assessment PDF, Sample Messages section.  
**Order:** `#CLOTH3456`  
**Ordered item:** `Blue Summer Dress, size Medium`.  
**Received item:** `Red Winter Jacket, size Large`.  
**Distinct issues:** 1  
**Response evidence:** No actual model response recovered.

The customer received a different item and requests return instructions and either the correct dress or a full refund.

## 4. Summary matrix

| # | Test case | Order reference | Product/reference | Distinct issues | Response evidence |
|---|---|---|---|---:|---|
| 1 | Missing Item | `#GGX56789` | `Wireless Headphones` | 1 | Partial response panels; `1.2.0` save unverified |
| 2 | Delivery Confusion | `#GGX33445` | `Premium Coffee Maker` | 1 | Three model response examples; `2.2.0` save unverified |
| 3 | Problems with Recent Order and Account | `#GGX88990` | `Smart Coffee Maker` | 2 | No complete multi-issue response; `3.1.0` save missing |
| 4 | Faulty Smart Blender | `#BLEND1234` | `Smart Blender Pro X` | 1 | Not recovered |
| 5 | Lost Premium Coffee Subscription Package | `#PKG5678` | `Premium Coffee Subscription` | 1 | Not recovered |
| 6 | Website Payment Error | Not stated | `Ergonomic Office Chair` and accessories | 1 | Not recovered |
| 7 | Eco-Friendly Tablet Case Compatibility | Not stated | `Eco-Friendly Tablet Case`; `TabPro 7` | 1 | Not recovered |
| 8 | Broken Headset and Duplicate Membership Charge | `#GAME9012` | `Gaming Headset`; `SimpleBest Premium Membership` | 2 | Not recovered |
| 9 | Incorrect Item Sent | `#CLOTH3456` | Dress ordered; jacket received | 1 | Not recovered |

## 5. Evidence and uncertainty notes

- The checkout problem `#GGX98765` is a separate workflow-specific input used for the `2.0.0` to `2.1.0` version hand-off. It is not included in the nine-case catalogue above.
- The nine cases are the same nine cases documented in the pre-existing repository sample catalogue.
- The complete wording for all six other sample examples is not reproduced here; their summaries are retained from the current repository documentation. Use the assessment PDF for exact full message bodies.
- No expected sentiments, categories, departments, priorities, or JSON values are invented.
- A visible response panel does not prove the response was saved in the required later version or passed automated validation.
- The multi-issue screenshots show a `2.0.0` header, although the assessment maps multi-issue work to `3.0.0`.
