# SAP Generative AI Feedback Analyzer

<p align="center">
  <strong>Customer Feedback Intelligence using SAP Generative AI</strong><br>
  Prompt Engineering · LLM Evaluation · Structured JSON · Multi-Issue Analysis
</p>

<p align="center">
  <a href="https://www.credly.com/badges/8a5f8129-4b14-4918-8d71-1a2550539478/public_url">Verify SAP Certification on Credly</a>
  ·
  <a href="01_Certificate/SAP-Generative-AI-Developer-Certificate.pdf">View Certificate PDF</a>
</p>

---

## Project overview

The **SAP Generative AI Feedback Analyzer** is a prompt-engineering project developed in the SAP AI Launchpad Prompt Editor. It explores how a generative AI model can analyze unstructured customer-feedback messages and return structured JSON containing feedback classification, sentiment, order and product references, department recommendations, and resolution guidance.

The prompt template is `feedback-analyzer-CERT1834` and the scenario is `orchestration`. The documented input variable is `user_email_placeholder`, inserted in User messages using the visible placeholder notation `{{?user_email_placeholder}}`.

This repository preserves the assessment brief, certification evidence, project documentation, and selected Prompt Editor screenshots. **It is not an executable application.** It does not contain a deployed service, backend API, database, command-line tool, exported SAP prompt-template package, or automated JSON validator.

## Assessment roadmap and version progression

| Assessment task | Required template versions | Purpose |
|---|---|---|
| 1. Feedback analysis | `1.0.0`, `1.1.0`, `1.2.0` | Create the initial single-issue JSON prompt, add prompt hardening, and save a baseline response. |
| 2. Resolution details | `2.0.0`, `2.1.0` | Add `Actionable_Resolution_Points` and save the checkout-problem response. |
| 3. Model comparison | `2.2.0` | Compare three LLMs on the same delivery example and save the selected output with the label `Optimal Model Output`. |
| 4. Multi-issue extraction | `3.0.0`, `3.1.0` | Extend the prompt to identify distinct issues, issue-level sentiment, resolution actions, and priority; save the complex example response. |

The roadmap is the **required task sequence**. It must not be interpreted as proof that every version was saved successfully. See [Prompt Documentation](PROMPT_DOCUMENTATION.md) for the evidence status of each version.

## Documented workflow

1. Define the System and User message blocks in SAP AI Launchpad Prompt Editor.
2. Define `user_email_placeholder` in Variable Definitions.
3. Select a model available in the `orchestration` scenario.
4. Supply the customer-feedback email through the input variable and run the prompt.
5. Review the returned JSON-shaped text for the fields and constraints required by the active prompt version.
6. For assessment tasks that require it, copy the actual generated response into the Assistant role of the specified later version.
7. Compare the available model outputs for the same delivery example and record the selected output where the task requires it.

The categories, sentiments, extracted references, priorities, department suggestions, and resolution points are **model-generated fields**. The repository does not execute downstream routing, refunds, replacements, customer communication, or account changes.

## Capabilities demonstrated in prompt evidence

- Single-issue feedback classification and concise issue summaries.
- Customer sentiment classification.
- Extraction of order and product references, with `N/A` for missing references where specified.
- Department recommendations.
- `Actionable_Resolution_Points` containing 1–3 concise strings in the extended schema.
- Multi-issue extraction through a top-level `Issues` array.
- Issue-level sentiment and `High`, `Medium`, or `Low` priority labels.
- JSON-only response instructions.

These are prompt-level capabilities demonstrated by requirements and screenshots. They are not separate software services implemented in this repository.

## Technology and model context

| Component | Evidence-supported value |
|---|---|
| AI platform | SAP AI Launchpad / generative AI hub |
| Development interface | Prompt Editor |
| Template | `feedback-analyzer-CERT1834` |
| Scenario | `orchestration` |
| Input variable | `user_email_placeholder` |
| Output representation | JSON-shaped model response text |
| Models shown in comparison evidence | Gemini 2.5 Flash Lite (001); GPT-4.1 nano (2025-04-14); GPT-5-Mini (2025-08-07) |

The screenshots show parameter counts of 3, 5, and 2 respectively. The parameter names and actual values are not visible in the recovered evidence.

## Model comparison summary

The same delivery-confusion example concerns order `#GGX33445` and a Premium Coffee Maker. The screenshots show response text from all three models. The Gemini evidence includes an Assistant-role block with `Actionable_Resolution_Points` and preserves `#` in its `Order_Reference_ID`. A separate Gemini response-panel capture does not show the resolution-points array and omits `#` in that field. The GPT-4.1 nano and GPT-5-Mini response screenshots also show the seven base fields, omit the resolution-points array, and display the order reference without `#` in `Order_Reference_ID`.

An early repository README described Gemini as appearing to be the strongest fit among the shown examples. This is a **qualitative observation**, not a benchmark. The current source evidence does not verify that the selected output was saved in version `2.2.0` with the required `Optimal Model Output` label. See [Model Comparison](MODEL_COMPARISON.md).

## Documentation

| Document | Purpose |
|---|---|
| [Prompt Documentation](PROMPT_DOCUMENTATION.md) | Recovered System/User text, version history, source labels, and unresolved prompt/version evidence. |
| [Output Schema](OUTPUT_SCHEMA.md) | Single-issue, resolution-points, and multi-issue output fields, enums, and constraints. |
| [Project Architecture](PROJECT_ARCHITECTURE.md) | Prompt Editor workflow, model-generated responsibilities, and implementation boundaries. |
| [Model Comparison](MODEL_COMPARISON.md) | Visible model identifiers, response evidence, field-level comparison, and limits. |
| [Sample Test Cases](SAMPLE_TEST_CASES.md) | Nine assessment inputs, exact key examples, and execution-evidence status. |
| [Update Notes](UPDATE_NOTES.md) | Summary of this documentation update pack and source-provenance choices. |
| [GitHub Review and Push Checklist](GITHUB_REVIEW_AND_PUSH_CHECKLIST.md) | Manual review sequence before any repository commit or push. |

## Screenshot evidence

### Existing repository screenshots

| Evidence | File |
|---|---|
| Gemini 2.5 Flash Lite response | [01-Gemini-2.5-Flash-Lite-Response.png](03_Screenshots/01-Gemini-2.5-Flash-Lite-Response.png) |
| GPT-4.1 nano response | [02-GPT-4.1-nano-Response.png](03_Screenshots/02-GPT-4.1-nano-Response.png) |
| GPT-5-Mini response | [03-GPT-5-Mini-Response.png](03_Screenshots/03-GPT-5-Mini-Response.png) |
| Structured schema and issue extraction | [04-Structured-JSON-Schema-and-Issue-Extraction.png](03_Screenshots/04-Structured-JSON-Schema-and-Issue-Extraction.png) |
| Multi-issue extraction prompt | [05-Multi-Issue-Extraction-Prompt.png](03_Screenshots/05-Multi-Issue-Extraction-Prompt.png) |
| Actionable resolution points | [06-Actionable-Resolution-Points-Output.png](03_Screenshots/06-Actionable-Resolution-Points-Output.png) |

### Additional recovered Prompt Editor captures

These files are copied from the user-provided recovery archive and proposed for addition under `03_Screenshots/Recovered/`:

- [1.1.0 hardening capture](03_Screenshots/Recovered/Prompt_Editor_1.1.0_Hardening.png)
- [1.1.0 additional capture](03_Screenshots/Recovered/Prompt_Editor_1.1.0_Additional_Capture.png)
- [1.1.0 response capture](03_Screenshots/Recovered/Prompt_Editor_1.1.0_Output.png)
- [2.0.0 User and Assistant blocks](03_Screenshots/Recovered/Prompt_Editor_2.0.0_User_and_Assistant_Output.png)
- [2.0.0 delivery response panel](03_Screenshots/Recovered/Prompt_Editor_2.0.0_Delivery_Assistant_Output.png)
- [Multi-issue prompt capture](03_Screenshots/Recovered/Prompt_Editor_Multi_Issue_Prompt.png)
- [Multi-issue second capture](03_Screenshots/Recovered/Prompt_Editor_Multi_Issue_Prompt_Second_Capture.png)
- [Gemini delivery comparison capture](03_Screenshots/Recovered/Gemini_Delivery_Comparison.png)

The multi-issue screenshots visibly display an editor header of `2.0.0`. They are not proof of a saved `3.0.0` version. All six existing repository screenshots and the eight recovered Prompt Editor screenshots in this update are sanitized copies: browser URL/workspace details and SAP tenant/environment identifiers have been obscured while preserving the task content and visible prompt-version evidence.

### Supplementary task-guidance references

The following user-provided captures are kept separate from SAP Prompt Editor evidence:

- [Assessment roadmap reference](03_Screenshots/Reference_Guides/Assessment_Roadmap_Reference.webp)
- [Template save procedure reference](03_Screenshots/Reference_Guides/Template_Save_Procedure_Reference.webp)
- [Task 3.1 model-comparison procedure reference](03_Screenshots/Reference_Guides/Task_3.1_Model_Comparison_Procedure_Reference.webp)

They are supplementary workflow references, not standalone proof that an SAP save or assessment submission occurred.

## Repository structure

```text
SAP-Generative-AI-Feedback-Analyzer/
├── 01_Certificate/
│   └── SAP-Generative-AI-Developer-Certificate.pdf
├── 02_Project/
│   └── SAP-Generative-AI-Developer-Assessment-Task-Instructions.pdf
├── 03_Screenshots/
│   ├── 01-Gemini-2.5-Flash-Lite-Response.png
│   ├── 02-GPT-4.1-nano-Response.png
│   ├── 03-GPT-5-Mini-Response.png
│   ├── 04-Structured-JSON-Schema-and-Issue-Extraction.png
│   ├── 05-Multi-Issue-Extraction-Prompt.png
│   ├── 06-Actionable-Resolution-Points-Output.png
│   ├── Recovered/
│   └── Reference_Guides/
├── README.md
├── PROMPT_DOCUMENTATION.md
├── OUTPUT_SCHEMA.md
├── PROJECT_ARCHITECTURE.md
├── MODEL_COMPARISON.md
└── SAMPLE_TEST_CASES.md
```

## Certification

**SAP Certified – SAP Generative AI Developer**

- [Certificate PDF](01_Certificate/SAP-Generative-AI-Developer-Certificate.pdf)
- [Public Credly badge](https://www.credly.com/badges/8a5f8129-4b14-4918-8d71-1a2550539478/public_url)

## Scope and future work

Potential future work, not represented as implemented functionality, includes a complete export of the Prompt Editor template, a machine-readable JSON Schema, automated response validation, a reproducible evaluation set, an application/API integration, deployment configuration, monitoring, and controlled handling of sensitive input data.
