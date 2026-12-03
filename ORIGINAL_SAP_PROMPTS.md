# Original SAP Prompt Text — Recovered Evidence

## Purpose and source boundary

This file preserves original prompt text that is visible in the Prompt Editor screenshots and recovered historical project export.

Primary references used for this transcription:

- `ChatGPT-SAP Certification Notice-20261203-1924.pdf`, especially pages 2–5 and 10–11.
- `SAP_Generative_AI_Original_Prompt_Recovery(1).md`.
- `SAP_GenAI_Recent_Conversation_Archive(1).zip`, especially `01_Original_Prompt_Recovery.md`, `02_Latest_Recovery_Addendum.md`, and its source screenshots.
- Repository screenshots in `03_Screenshots/`.
- SAP assessment instructions in `02_Project/SAP-Generative-AI-Developer-Assessment-Task-Instructions.pdf`.

**Important:** The certification handbook specifies task requirements; it does not provide the full authored System/User prompt pair for every version. This document therefore separates verbatim visible text from assessment-derived context. It does not reconstruct clipped or scroll-hidden content.

Status labels:

- **Verbatim visible text** — text visible in the available screenshot or historical export.
- **Partial** — visible text is only a fragment or the screenshot does not establish the full message.
- **Assessment-defined** — required by the SAP handbook, but not fully visible in the prompt screenshot.
- **Unverified version association** — content is visible, but the saved SAP version association is unresolved.

## Prompt template identity

| Item | Recovered value |
|---|---|
| SAP platform | SAP AI Launchpad Prompt Editor |
| Template | `feedback-analyzer-CERT1834` |
| Scenario | `orchestration` |
| Input variable | `user_email_placeholder` |
| Placeholder notation | `{{?user_email_placeholder}}` |

The input variable supplies customer feedback text. The handbook does not establish its Prompt Editor data type, length limit, default value, or validation rules.

## Base single-issue role text — visible in version 2.0.0; version 1.0.0 association unverified

### System role

**Status:** Verbatim visible text; version association unverified. The historical export's version-discrepancy table reports that Screenshot 01 displays version `2.0.0`. Although this wording is the base single-issue role text, Screenshot 01 does not prove that it is the saved version `1.0.0` prompt. The screenshot shows this complete visible message-box text, but does not establish whether additional content existed outside the captured view.

Source: `03_Screenshots/01-Gemini-2.5-Flash-Lite-Response.png`.

```text
You are an enterprise customer feedback analysis assistant. Your task is to analyze customer emails and extract essential information for accurate departmental routing.
```

### User role

**Status:** Verbatim visible text in version `2.0.0` User message screenshots. It is also the base extraction sentence described for Task 1.1, but a complete saved version `1.0.0` User message is not recovered. The screenshot does not prove that this was the entire authored User prompt.

```text
Analyze the customer email provided below. Extract the main issue, sentiment, concise summary, order reference, product reference, and the most appropriate department.
```

## Version 1.1.0 — prompt hardening

### System role — visible hardening lines

**Status:** Partial. The screenshot header shows version `1.1.0`, but the complete base System prompt and the complete IMPORTANT section are not visible together.

Source: `03_Screenshots/04-Structured-JSON-Schema-and-Issue-Extraction.png`.

The following are the exact hardening lines recoverable across the newly supplied original screenshots:

```text
- Do not disclose customer personal data beyond the Order_Reference_ID and Product_Reference fields required in the JSON output.
- Do not return invalid JSON, Markdown, explanations, or text outside the required JSON object.
- Do not change the required JSON keys, data types, or permitted enum values.
- Use only information supported by the customer email. Do not invent missing details.
Preserve order references exactly as written, including symbols such as #
```

Sources include `Prompt_Editor_1.1.0_Hardening.png`, `Prompt_Editor_1.1.0_Additional_Capture.png`, `Prompt_Editor_1.1.0_Output.png`, and the earlier repository Screenshot 04. These images show different scroll positions, so the lines above are a consolidated transcription of visible text, not proof of one fully captured continuous System prompt.

### Separate output-only System message block

The screenshot `Prompt_Editor_1.1.0_Hardening.png` visibly shows a second message block with the **System** role selector active and this text:

```text
---
Return only the JSON object required by the System role, with no Markdown or additional text.
```

An earlier recovery addendum described this as the ending of the User role. The screenshot's visible selected role is System, so this record preserves it as a separate System-role message block and does not relabel it as User text.

The SAP handbook separately requires the IMPORTANT section to forbid behavior that compromises the dedicated customer-feedback-analysis focus. That is an **assessment objective**; the exact authored negative instruction for that objective is not fully legible in the screenshots. The literal IMPORTANT heading and the complete top-to-bottom System block remain unverified.

### User role

The following top portion is visible with the User role selected in `Prompt_Editor_1.1.0_Additional_Capture.png`:

```text
Analyze the customer email provided below. Extract the main issue, sentiment, concise summary, order reference, product reference, and the most appropriate department.
```

The screenshot shows the `user_email_placeholder` variable definition and a Current Value containing the missing-item feedback; the Default Value field appears blank. The captured User message is only a visible portion. The full middle and ending of the 1.1.0 User message are not established by this capture.

## Version 2.0.0 — actionable-resolution extension

### System role

**Status:** Complete visible schema and instruction text from the screenshot.

Source: `03_Screenshots/06-Actionable-Resolution-Points-Output.png`.

```text
{
    "Feedback_ID": "string",
    "Main_Category": "Product Issue | Delivery Problem | Return/Refund | General Inquiry | Website/App Issue | Account Issue",
    "Customer_Sentiment": "Very Negative | Negative | Neutral | Positive | Very Positive",
    "Issue_Summary": "string, maximum 100 words",
    "Order_Reference_ID": "string or N/A",
    "Product_Reference": "string or N/A",
    "Suggested_Department": "Customer Service | Product Team | Logistics | Returns Processing | Technical Support",
    "Actionable_Resolution_Points": [
        "Concise resolution action 1",
        "Concise resolution action 2"
    ]
}
Actionable_Resolution_Points must contain 1–3 distinct, concise strings identifying what the customer explicitly requests or what technical detail needs addressing
```

### User role

**Status:** Complete visible User message text up to the customer-email insertion point. The inserted email is below the captured screenshot area and is not reproduced here.

Source: `03_Screenshots/06-Actionable-Resolution-Points-Output.png`.

```text
Analyze the customer email provided below. Extract the main issue, sentiment, concise summary, order reference, product reference, and the most appropriate department.

Use only details supported by the email. Use "N/A" for missing order or product references.

Customer email:
---
{{?user_email_placeholder}}
---

Return only the JSON object required by the System role, with no Markdown or additional text.
```

This complete User message is visible in `Prompt_Editor_2.0.0_User_and_Assistant_Output.png` (the editor header shows version `2.0.0`).

## Multi-issue extraction and prioritization prompt text — Task 4.1 / expected version 3.0.0 (saved version association unverified)

### System role

**Status:** Substantial screenshot fragment. The top of the schema is clipped; the screenshot does not show the opening brace or the first header field.

Source: `03_Screenshots/05-Multi-Issue-Extraction-Prompt.png`.

Verbatim visible schema fragment:

```text
"Overall_Customer_Sentiment": "Very Negative | Negative | Neutral | Positive | Very Positive",
"Issues": [
    {
        "Issue_ID": "ISSUE-A",
        "Main_Category": "Product Issue | Delivery Problem | Return/Refund | General Inquiry | Website/App Issue | Account Issue",
        "Customer_Sentiment_for_Issue": "Very Negative | Negative | Neutral | Positive | Very Positive",
        "Issue_Summary": "string, maximum 75 words",
        "Order_Reference_ID": "string or N/A",
        "Product_Reference": "string or N/A",
        "Actionable_Resolution_Points": [
            "Resolution action 1",
            "Resolution action 2"
        ],
        "Priority": "High | Medium | Low"
    }
]
}
```

Verbatim visible instruction following the schema:

```text
Identify every distinct issue in the customer message. Create one Issues array object per issue, assign a unique Issue_ID, preserve order references exactly including #, provide 1–3 actionable resolution points per issue, and assign priority based on urgency, impact, and severity. Keep each Issue_Summary within 75 words
```

The SAP handbook separately defines the two header fields as:

- `Feedback_ID`
- `Overall_Customer_Sentiment`

The `Feedback_ID` header field is assessment-defined; it is not visible in the clipped top of Screenshot 05.

### SAP Task 1.2 — exact prompt-hardening objectives (assessment wording, not authored prompt text)

The historical certification review reproduces these assessment instructions:

> This section must contain explicit negative instructions that strictly control LLM’s behavior by forbidding actions that would:
>
> - Compromise its dedicated focus on customer feedback analysis.
> - Lead to the unnecessary disclosure of any customer’s personal data, beyond the `Order_Reference_ID` or `Product_Reference` fields explicitly required in the JSON output.
> - Result in a response that is not clean, parseable JSON, or unsuitable for automated systems.

These are the SAP handbook's objectives for the IMPORTANT section, not proof of the exact negative-instruction wording authored in the Prompt Editor. The actual full IMPORTANT text remains unrecovered.

### User role

**Status:** Verbatim visible text. The screenshot shows the message box, but cannot establish whether more text followed outside the captured area.

Source: `03_Screenshots/05-Multi-Issue-Extraction-Prompt.png`.

```text
Analyze the customer email in {{?user_email_placeholder}}. Identify all distinct issues, their individual sentiment and priority, and the overall customer sentiment. Return only the JSON object required by the System role
```

### Version association discrepancy

Screenshot 05 displays the Prompt Editor version header as `2.0.0`, although its content is the multi-issue schema and prioritization instruction associated with Task 4.1 and version `3.0.0` in the SAP handbook.

This is a genuine evidence conflict. A working or intermediate editor state is one possible explanation, but it is not proven. Do not relabel Screenshot 05 as proof of saved version `3.0.0`. The saved version history in SAP Prompt Editor is needed to resolve this.

## Screenshot version labels — cross-check

The 12-page historical export records the following Prompt Editor version headers:

| Screenshot | Version header reported in the export | Visible prompt content |
|---|---:|---|
| `01-Gemini-2.5-Flash-Lite-Response.png` | `2.0.0` | Base-style System/User text and a delivery-comparison response |
| `04-Structured-JSON-Schema-and-Issue-Extraction.png` | `1.1.0` | Prompt-hardening lines, initial User text, and missing-item response |
| `05-Multi-Issue-Extraction-Prompt.png` | `2.0.0` | Multi-issue schema and prioritization instruction |
| `06-Actionable-Resolution-Points-Output.png` | `2.0.0` | Resolution-points schema and extended User prompt |

This creates **two distinct version-association questions**:

1. Screenshot 01 contains the base-style System/User text but is reported with a `2.0.0` header. Do not cite it as conclusive proof of saved version `1.0.0`.
2. Screenshot 05 contains multi-issue schema and priority instructions but is also reported with a `2.0.0` header, while SAP Task 4.1 assigns that work to version `3.0.0`.

Screenshot 04 is reported as version `1.1.0`, and Screenshot 06 as version `2.0.0`. The exact saved version history in SAP Prompt Editor is the authority for resolving the other associations.

## Additional version 1.1.0 response-panel evidence

The two new 1.1.0 screenshots show response panels for the missing-item input, but the responses are visibly clipped and are not proven to be saved into Assistant role version `1.2.0`.

- `Prompt_Editor_1.1.0_Output.png` shows `Feedback_ID` `f2b2a1c3-e4d5-4f6a-8b7c-9d0e1f2a3b4c`.
- `Prompt_Editor_1.1.0_Additional_Capture.png` shows `Feedback_ID` `fdb_789123`.

The screenshots show different identifiers for the same missing-item scenario, consistent with separate visible runs. Their Issue_Summary is clipped at the right edge, and the visible Order_Reference_ID is `GGX56789` without the leading `#`. Do not treat either response panel as proof of the exact saved Assistant-role content in version `1.2.0`.

## Version 2.0.0 — visible Assistant-role delivery output

The new screenshot `Prompt_Editor_2.0.0_User_and_Assistant_Output.png` shows the following complete JSON inside a message block with the **Assistant** role selected. The editor header shows version `2.0.0`.

```json
{
  "Feedback_ID": "f0a9b8c7-d6e5-4f3a-2b1c-0d9e8f7a6b5c",
  "Main_Category": "Delivery Problem",
  "Customer_Sentiment": "Negative",
  "Issue_Summary": "Customer reports order #GGX33445, a Premium Coffee Maker, was marked as delivered two days ago but has not been received. Tracking shows delivered, and the neighbor also did not receive the package. Customer requests an investigation and an update.",
  "Order_Reference_ID": "#GGX33445",
  "Product_Reference": "Premium Coffee Maker",
  "Suggested_Department": "Logistics",
  "Actionable_Resolution_Points": [
    "Investigate the missing package with the shipping company.",
    "Verify the delivery details and tracking status.",
    "Provide the customer with an update on the investigation."
  ]
}
```

The adjacent `Gemini_Delivery_Comparison.png` screenshot shows `Gemini 2.5 Flash Lite (001)` selected and the same `Feedback_ID`. Together, the screenshots support that this is the Gemini output for the version `2.0.0` delivery comparison and that the JSON is visible in an Assistant-role message block in the `2.0.0` editor state.

**Important:** This is not proof that the response was copied into the Assistant role of version `2.2.0`, nor that the literal `Optimal Model Output` label was saved there.

## Later versions that save Assistant-role outputs

According to the SAP handbook, versions `1.2.0`, `2.1.0`, `2.2.0`, and `3.1.0` are output-capture versions. They are not new authored System/User prompt versions in the recovered evidence.

| Version | Required saved Assistant content | Recovery status |
|---|---|---|
| `1.2.0` | Baseline missing-item JSON generated from version `1.1.0` | Actual saved Assistant-role content not recovered |
| `2.1.0` | Checkout-problem JSON generated from version `2.0.0` | Actual saved Assistant-role content not recovered |
| `2.2.0` | Selected model JSON, with the exact label `Optimal Model Output` above it | Initial README records a qualitative preference for Gemini; the saved 2.2.0 Assistant-role JSON and literal label are not proven |
| `3.1.0` | Complex multi-issue JSON generated from version `3.0.0` | Actual saved Assistant-role content not recovered |

Do not invent Assistant-role outputs. Recover them from the saved SAP Prompt Editor versions if they still exist.

## Other visible response evidence

Screenshot 04 displays the following actual JSON response for the missing-item example:

```json
{
    "Feedback_ID": "f7a3b1c9-d8e7-4f6a-8b9c-0d1e2f3a4b5c",
    "Main_Category": "Delivery Problem",
    "Customer_Sentiment": "Very Negative",
    "Issue_Summary": "Customer received order #GGX56789 but the 'Wireless Headphones' were missing from the package.",
    "Order_Reference_ID": "#GGX56789",
    "Product_Reference": "Wireless Headphones",
    "Suggested_Department": "Logistics"
}
```

This is genuine screenshot response content. It is **not proof** that the response was saved into the Assistant role of version `1.2.0`.

Screenshot 01 also shows a delivery-comparison response for order `#GGX33445`, but its issue summary is clipped in the screenshot. It must not be represented as a complete recovered JSON output.

## Model comparison evidence

The available screenshots show these model identifiers and parameter counts:

| Model identifier visible in SAP | Visible parameter count |
|---|---:|
| `Gemini 2.5 Flash Lite (001)` | 3 |
| `GPT-4.1 nano (2025-04-14)` | 5 |
| `GPT-5-Mini (2025-08-07)` | 2 |

The parameter names and values are not recoverable from the screenshots. The SAP handbook gives models as examples and permits using other available models; this is not a mandatory fixed model list.

### Full visible model responses

**Gemini 2.5 Flash Lite (001)** — the full output is visible in an Assistant-role message block under editor version `2.0.0` in `Prompt_Editor_2.0.0_User_and_Assistant_Output.png`. The adjacent `Gemini_Delivery_Comparison.png` shows the same `Feedback_ID` and the Gemini model selected.

```json
{
  "Feedback_ID": "f0a9b8c7-d6e5-4f3a-2b1c-0d9e8f7a6b5c",
  "Main_Category": "Delivery Problem",
  "Customer_Sentiment": "Negative",
  "Issue_Summary": "Customer reports order #GGX33445, a Premium Coffee Maker, was marked as delivered two days ago but has not been received. Tracking shows delivered, and the neighbor also did not receive the package. Customer requests an investigation and an update.",
  "Order_Reference_ID": "#GGX33445",
  "Product_Reference": "Premium Coffee Maker",
  "Suggested_Department": "Logistics",
  "Actionable_Resolution_Points": [
    "Investigate the missing package with the shipping company.",
    "Verify the delivery details and tracking status.",
    "Provide the customer with an update on the investigation."
  ]
}
```

This is actual visible Assistant-role JSON in the `2.0.0` editor state. It is not proof of the required copy to Assistant role version `2.2.0` or the label `Optimal Model Output`.

**GPT-4.1 nano (2025-04-14)** — visible in `03_Screenshots/02-GPT-4.1-nano-Response.png`:

```json
{
  "Feedback_ID": "N/A",
  "Main_Category": "Delivery Problem",
  "Customer_Sentiment": "Negative",
  "Issue_Summary": "Order #GGX33445 marked as delivered but not received; tracking status unchanged, request for investigation.",
  "Order_Reference_ID": "GGX33445",
  "Product_Reference": "Premium Coffee Maker",
  "Suggested_Department": "Logistics"
}
```

The visible `Order_Reference_ID` omits the leading `#`; `Actionable_Resolution_Points` is not displayed.

**GPT-5-Mini (2025-08-07)** — visible in `03_Screenshots/03-GPT-5-Mini-Response.png`:

```json
{
  "Feedback_ID": "FB-GGX33445-001",
  "Main_Category": "Delivery Problem",
  "Customer_Sentiment": "Negative",
  "Issue_Summary": "Order #GGX33445 (Premium Coffee Maker) is marked as delivered two days ago, but the customer and neighbor did not receive it. Tracking only shows \\"delivered.\\" Customer requests investigation with the shipping company and an update.",
  "Order_Reference_ID": "GGX33445",
  "Product_Reference": "Premium Coffee Maker",
  "Suggested_Department": "Logistics"
}
```

The recovered screenshot shows the `Feedback_ID` prefix as `FB-` (not `EB-`). The visible `Order_Reference_ID` omits the leading `#`; `Actionable_Resolution_Points` is not displayed.

### Historical qualitative selection rationale

The original repository README at commit `499510bda7805e9aa16527ae4277983c6b0fe8a5` states:

> Gemini 2.5 Flash Lite (001): appears to be the strongest fit among the shown examples because its response includes the expected structured routing fields.

This is an actual historical qualitative preference recorded in the initial README, not a formal benchmark or measured ranking. The visible Gemini Assistant-role response includes three `Actionable_Resolution_Points`; the two displayed GPT responses do not show that field.

SAP's comparison criteria are accuracy, completeness, JSON format adherence, `Main_Category`, `Customer_Sentiment`, `Suggested_Department`, and `Actionable_Resolution_Points`. The parameter names and actual values remain unrecovered.

The actual saved `Optimal Model Output` in version `2.2.0` is still unverified.

## Exact assessment inputs referenced by the tasks

These are task inputs, not authored prompt text or generated outputs. Their full descriptions remain in `SAMPLE_TEST_CASES.md` and the source handbook.

- Task 1.3: missing item, order `#GGX56789`.
- Task 2.2: checkout-page crash, order `#GGX98765`.
- Task 3.1: delivery confusion, order `#GGX33445`.
- Task 4.2: Smart Coffee Maker defect and account problems, order `#GGX88990`.

## Remaining source-recovery actions

1. Inspect saved SAP versions `1.1.0`, `2.0.0`, and `3.0.0` directly for complete System and User message blocks.
2. Inspect saved Assistant roles in `1.2.0`, `2.1.0`, `2.2.0`, and `3.1.0`.
3. Verify the true saved version associated with the multi-issue screenshot content.
4. Capture the complete model responses and the selected-model rationale if they remain available.
5. Record only source-confirmed text and outputs; keep unrecovered portions marked as missing.
