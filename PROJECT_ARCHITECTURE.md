# Project Architecture

## 1. Purpose and implementation boundary

This document describes the architecture supported by the SAP AI Launchpad Prompt Editor evidence and the repository documentation for the SAP Generative AI Feedback Analyzer.

The repository is a **prompt-engineering assessment record**, not a deployed software application. It contains the assessment brief, screenshots, certification evidence, and documentation. It does not contain application source code, a backend service, database, REST API, model-serving endpoint, deployment configuration, or automated downstream workflow.

This distinction is important: sentiment, issue category, order/product extraction, department suggestion, priority, and resolution recommendations are generated as fields in the model response. They are not independent services that this repository executes.

## 2. System context

| Element | Evidence-supported description |
|---|---|
| AI platform | SAP AI Launchpad / generative AI hub |
| Authoring/execution interface | Prompt Editor |
| Prompt template | `feedback-analyzer-CERT1834` |
| Scenario | `orchestration` |
| Input variable | `user_email_placeholder` |
| Placeholder syntax | `{{?user_email_placeholder}}` |
| Prompt roles | System and User; Assistant blocks are used where the assessment asks to preserve generated outputs |
| Model options shown | Gemini 2.5 Flash Lite (001), GPT-4.1 nano (2025-04-14), GPT-5-Mini (2025-08-07) |
| Output | JSON-shaped text in the Prompt Editor response area or Assistant message block |

The repository does not include an exported SAP template or enough tenant-specific configuration to recreate the exact SAP workspace automatically.

## 3. Logical Prompt Editor workflow

```mermaid
flowchart TD
    A[Customer feedback message] --> B[user_email_placeholder]
    B --> C[Prompt Editor: feedback-analyzer-CERT1834]
    C --> D[System instructions]
    C --> E[User instructions]
    D --> F[Selected model in orchestration scenario]
    E --> F
    F --> G[Model-generated JSON-shaped response]
    G --> H[Review fields and output]
    H --> I[Assistant-role save when required by assessment]
```

This is a logical representation of the documented Prompt Editor workflow, not a deployed application architecture. The model-generated JSON may include sentiment, categorization, references, routing recommendations, resolution points, and per-issue priority depending on the prompt version.

## 4. Prompt-template setup and version flow

Before saving the template, the supplied workflow reference identifies three required elements:

1. A System message containing the customer-feedback analysis instructions.
2. A User message containing the input placeholder `{{?user_email_placeholder}}`.
3. A variable definition named `user_email_placeholder` in Variable Definitions.

The supplied save-procedure reference says to use the Save action beside Run (not Create New), then save template `feedback-analyzer-CERT1834`, version `1.0.0`, scenario `orchestration`, and an available permitted access level. This is a user-provided workflow capture; it is not proof the save was completed.

### Assessment version sequence

| Version | Purpose | Expected hand-off |
|---|---|---|
| `1.0.0` | Base single-issue System/User prompt and seven-field JSON structure | Initial prompt version |
| `1.1.0` | Add `IMPORTANT` hardening instructions | Hardened version used for baseline run |
| `1.2.0` | Preserve baseline missing-item response | Assistant role contains actual baseline JSON if saved as required |
| `2.0.0` | Add `Actionable_Resolution_Points` | Extended single-issue prompt |
| `2.1.0` | Preserve checkout-problem response | Assistant role contains actual checkout JSON if saved as required |
| `2.2.0` | Compare models and save selected output | Assistant role begins with `Optimal Model Output` followed by selected JSON if saved as required |
| `3.0.0` | Multi-issue header and `Issues` array with per-issue priority | Multi-issue prompt version |
| `3.1.0` | Preserve complex multi-issue response | Assistant role contains actual generated multi-issue JSON if saved as required |

The table describes the **required assessment workflow**. Current screenshots do not prove each hand-off or save. In particular, the multi-issue screenshot headers show `2.0.0`, not `3.0.0`.

## 5. Input contract

The variable `user_email_placeholder` receives the customer-feedback text. Examples include missing-item, checkout, delivery, and multi-issue customer messages.

The variable's full configuration is not recovered. One 1.1.0 screenshot shows:

- Name: `user_email_placeholder`.
- Current Value: missing-item feedback for order `#GGX56789`.
- Default Value: blank.

The variable type, size limit, validation rules, and required/optional setting are not shown. The placeholder must not be confused with an email address field; it is used to supply customer-message text.

## 6. Model-processing responsibilities

The model is prompted to produce fields appropriate to the active version:

### Single-issue stages

- Extract one main issue from the customer text.
- Classify `Main_Category` and `Customer_Sentiment`.
- Summarize the issue.
- Extract `Order_Reference_ID` and `Product_Reference`, using `N/A` where absent.
- Recommend a `Suggested_Department`.

### Resolution-points stage

Version `2.0.0` adds `Actionable_Resolution_Points`, described as 1–3 distinct, concise strings that identify what the customer requests or what technical detail needs addressing.

### Multi-issue stage

The multi-issue design introduces header-level `Feedback_ID` and `Overall_Customer_Sentiment`, plus an `Issues` array with one object per distinct issue. Each issue object has category, sentiment, summary, references, resolution points, and priority.

These are model-output responsibilities. The repository does not implement a separate classifier or extractor outside the Prompt Editor.

## 7. Model comparison workflow

The same delivery input for order `#GGX33445` and a Premium Coffee Maker is used for the three visible model comparison screenshots. The supplied procedure reference instructs the user to:

1. Open version `2.0.0`.
2. Remove existing Assistant blocks to generate fresh responses.
3. Keep the System and User messages.
4. Enter the same customer message in `user_email_placeholder` for each run.
5. Run three available LLMs.
6. Compare accuracy, completeness, and valid JSON.
7. Save the selected output in version `2.2.0` with `Optimal Model Output` above it.

The saved `2.2.0` Assistant block and exact selected-model settings are not verified in the available material.

## 8. Data handling and prompt guardrails

The recovered 1.1.0 hardening wording includes restrictions against unrelated tasks, unnecessary disclosure of personal customer data beyond the required reference fields, unsupported details, altered schema keys/types/enums, and non-JSON response text. A separate screenshot fragment instructs the model to preserve order references exactly, including `#`.

These are prompt-level instructions. The repository does not demonstrate separate data-loss prevention, redaction middleware, audit logging, or programmatic prompt-injection protection.

## 9. Architecture boundaries — not implemented in this repository

The repository does not provide evidence of:

- A web front end or end-user UI.
- A backend application or REST API.
- SAP SDK/API integration code.
- Database, file storage, or persistent feedback store.
- A queue, scheduler, or event-driven pipeline.
- Automated department notification or routing.
- Automated refunds, replacements, account updates, or customer follow-up.
- A JSON parser or machine-readable schema validator.
- Runtime model selection or automatic model routing.
- A deployed environment, CI/CD pipeline, infrastructure-as-code, or monitoring.
- Secret management or application authentication implementation.

Use terms such as **model recommendation**, **prompt-generated field**, and **Prompt Editor workflow**. Do not describe these fields as executed business actions.

## 10. Reproducibility gaps

To reproduce the SAP work exactly, the following remain necessary:

1. The actual saved prompt content for each assessment version.
2. The complete `1.1.0` System `IMPORTANT` block and full User message.
3. The exact Assistant-role outputs for `1.2.0`, `2.1.0`, `2.2.0`, and `3.1.0`.
4. Confirmation that the multi-issue prompt is saved under `3.0.0`.
5. The full `user_email_placeholder` variable configuration.
6. The names and values of model parameters currently visible only as collapsed counts.
7. A complete exported Prompt Editor configuration, if SAP provides one.

Until these are recovered, the repository is useful as a documentation/evidence record but is not a fully reproducible prompt package.
