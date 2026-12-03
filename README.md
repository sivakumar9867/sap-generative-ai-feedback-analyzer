# SAP Generative AI Feedback Analyzer

**Customer-feedback analysis with SAP AI Launchpad Prompt Editor**

I developed this prompt-engineering project to explore how generative AI can turn unstructured customer feedback into structured information for review. I designed and refined the documented prompt workflow, defined its output requirements, tested documented scenarios with available response evidence, compared model responses, and recorded the evidence and its limitations.

> **Project scope:** This repository is a documentation and evidence package. It is not an executable application or deployed service; it contains no application source code, API, backend, or deployment configuration.

## Project Objective

The objective was to configure a prompt-based customer-feedback analysis workflow using the `feedback-analyzer-CERT1834` template in the `orchestration` scenario of SAP AI Launchpad Prompt Editor. The prompt accepts feedback through `user_email_placeholder` and asks a selected generative AI model to return structured, reviewable information.

## Problem Statement

Customer messages can describe several concerns in free-form language, with important references and requests embedded in the text. This project explores prompt instructions for identifying those details consistently, including when a message contains multiple distinct issues. The assessment materials define the task and sample messages; this repository does not represent a production customer-service system or claim that all assessment samples were executed.

## My Project Work

- I designed and refined the customer-feedback analysis workflow in SAP AI Launchpad Prompt Editor.
- I configured and documented prompt versions against the assessment requirements, while distinguishing visible configuration evidence from versions that are not independently verified.
- I defined structured JSON output requirements for single-issue and multi-issue analysis.
- I tested the documented delivery-confusion scenario and reviewed the available response screenshots.
- I evaluated the visible responses from three generative AI models without assigning an unsupported winner or performance score.
- I documented the prompt progression, assessment inputs, output structure, architecture, model comparison, and evidence gaps.

## Platform and Technology

| Area | Documented technology or configuration |
|---|---|
| Prompt environment | SAP AI Launchpad Prompt Editor |
| Template | `feedback-analyzer-CERT1834` |
| Scenario | `orchestration` |
| Input variable | `user_email_placeholder` |
| AI approach | Prompt engineering with selected generative AI models |
| Displayed response format | JSON-shaped text in the Prompt Editor response panel |

The repository does not include an exported template, machine-readable JSON Schema, independent parser or validator, or executable integration.

## Logical Workflow

This is a logical Prompt Editor workflow—not a deployed application architecture. The analysis capabilities are requested through prompt instructions and represented in model-generated response fields; they are not separate downstream services.

```mermaid
flowchart TD
    A[Customer feedback input] --> B[SAP AI Launchpad Prompt Editor]
    B --> C[System and User message blocks]
    C --> D[Selected generative AI model]
    D --> E[Model-generated structured response: issues, classification, sentiment, references, priority where applicable, department recommendation, resolution points]
    E --> F[JSON-shaped response displayed in the Prompt Editor response panel for review]
    G[Model-generated capabilities, not independent software services]
    style G stroke-dasharray: 5 5
    E -. Logical note .-> G
```

No automatic department routing, recommendation execution, or customer follow-up is demonstrated.

## Prompt Development

The assessment describes the following version progression. This records the documented requirements and evolution; it does not assert that every version's saved configuration or Assistant-role output is present in the repository.

| Version | Documented focus |
|---|---|
| `1.0.0` | Base prompt and single-issue output |
| `1.1.0` | Prompt-hardening instructions |
| `1.2.0` | Save the baseline response in the Assistant role |
| `2.0.0` | Add actionable resolution points |
| `2.1.0` | Save the extended response in the Assistant role |
| `2.2.0` | Save the selected model response as `Optimal Model Output` |
| `3.0.0` | Add multi-issue extraction and issue priority |
| `3.1.0` | Capture a complex multi-issue response |

See [Prompt Documentation](PROMPT_DOCUMENTATION.md) for the evidence and limitations for each version.

## Structured Output Capabilities

The prompt requirements describe model-generated capabilities represented in the displayed response:

- Sentiment analysis and issue categorization.
- Order and product reference extraction.
- Extraction of multiple distinct issues from one message.
- Issue prioritization where applicable.
- A suggested department for handling an issue.
- One to three actionable resolution points.
- Structured JSON-shaped output for review.

The initial single-issue structure has seven fields. The later multi-issue structure uses header fields and an `Issues` array with issue-level fields. Field definitions, evidence, and constraints are documented in [Output Schema](OUTPUT_SCHEMA.md). The screenshots show response text; they do not prove automated JSON parsing or validation.

## Model Comparison

The available model-response screenshots show the same delivery-feedback comparison scenario for prompt version `2.0.0`.

| Exact model identifier | Number of visible parameter entries | Screenshot observation |
|---|---:|---|
| `Gemini 2.5 Flash Lite (001)` | 3 | Structured response shown; part of the issue summary is clipped |
| `GPT-4.1 nano (2025-04-14)` | 5 | Compact structured response view |
| `GPT-5-Mini (2025-08-07)` | 2 | Structured response with a more descriptive visible issue summary |

Only the parameter counts are visible; parameter names and values are not. These are visual observations, not accuracy, latency, cost, or benchmark results. Screenshots 01–03 do not visibly confirm `Actionable_Resolution_Points`; a separate Assistant-role block under version `2.0.0` does show the field. That capture does not identify the selected model. The repository does not verify the selected model or saved `Optimal Model Output`. See [Model Comparison](MODEL_COMPARISON.md).

## Assessment Test-Case Coverage

The repository documents all nine assessment sample inputs. The delivery-confusion scenario has a three-model comparison, while the missing-item sample has partial response evidence. The remaining assessment inputs must not be interpreted as executed tests.

| # | Assessment scenario | Distinct issues | Response evidence in this repository |
|---:|---|---:|---|
| 1 | Missing item | 1 | Partial response evidence at version `1.1.0`; saved version `1.2.0` configuration is not verified |
| 2 | Delivery confusion | 1 | Three model responses and a separate Assistant-role block are shown under version `2.0.0`; saved version `2.2.0` configuration is not verified |
| 3 | Recent order and account problems | 2 | Complete multi-issue output is not included; saved version `3.1.0` output is not verified |
| 4 | Faulty Smart Blender | 1 | Test input documented; response evidence not included |
| 5 | Lost coffee subscription package | 1 | Test input documented; response evidence not included |
| 6 | Website payment error | 1 | Test input documented; response evidence not included |
| 7 | Tablet case compatibility | 1 | Test input documented; response evidence not included |
| 8 | Broken headset and duplicate membership charge | 2 | Test input documented; response evidence not included |
| 9 | Incorrect item sent | 1 | Test input documented; response evidence not included |

See [Sample Test Cases](SAMPLE_TEST_CASES.md) for the preserved assessment inputs, references, and evidence notes. Test inputs are not presented as expected outputs or as completed executions.

## Screenshots and Evidence

The six canonical screenshots and eight additional Prompt Editor captures are in `03_Screenshots/`. The additional captures are separate evidence states; they do not establish that the assessment-required later prompt versions were saved.

| Evidence | File |
|---|---|
| Gemini response | [01-Gemini-2.5-Flash-Lite-Response.png](03_Screenshots/01-Gemini-2.5-Flash-Lite-Response.png) |
| GPT-4.1 nano response | [02-GPT-4.1-nano-Response.png](03_Screenshots/02-GPT-4.1-nano-Response.png) |
| GPT-5-Mini response | [03-GPT-5-Mini-Response.png](03_Screenshots/03-GPT-5-Mini-Response.png) |
| Structured schema and issue extraction | [04-Structured-JSON-Schema-and-Issue-Extraction.png](03_Screenshots/04-Structured-JSON-Schema-and-Issue-Extraction.png) |
| Multi-issue extraction prompt | [05-Multi-Issue-Extraction-Prompt.png](03_Screenshots/05-Multi-Issue-Extraction-Prompt.png) |
| Actionable resolution points | [06-Actionable-Resolution-Points-Output.png](03_Screenshots/06-Actionable-Resolution-Points-Output.png) |

| Additional Prompt Editor evidence | File |
|---|---|
| 1.1.0 hardening capture | [09-Prompt-Editor-1.1.0-Hardening.png](03_Screenshots/09-Prompt-Editor-1.1.0-Hardening.png) |
| 1.1.0 additional capture | [08-Prompt-Editor-1.1.0-Additional-Capture.png](03_Screenshots/08-Prompt-Editor-1.1.0-Additional-Capture.png) |
| 1.1.0 response capture | [10-Prompt-Editor-1.1.0-Output.png](03_Screenshots/10-Prompt-Editor-1.1.0-Output.png) |
| 2.0.0 User and Assistant blocks | [12-Prompt-Editor-2.0.0-User-and-Assistant-Output.png](03_Screenshots/12-Prompt-Editor-2.0.0-User-and-Assistant-Output.png) |
| 2.0.0 Gemini response panel | [11-Prompt-Editor-2.0.0-Delivery-Assistant-Output.png](03_Screenshots/11-Prompt-Editor-2.0.0-Delivery-Assistant-Output.png) |
| Gemini delivery comparison capture | [07-Gemini-Delivery-Comparison.png](03_Screenshots/07-Gemini-Delivery-Comparison.png) |
| Multi-issue prompt captures | [13-Prompt-Editor-Multi-Issue-Prompt.png](03_Screenshots/13-Prompt-Editor-Multi-Issue-Prompt.png), [second capture](03_Screenshots/14-Prompt-Editor-Multi-Issue-Prompt-Second-Capture.png) |

The multi-issue captures visibly show an editor header of `2.0.0`; the assessment roadmap assigns the multi-issue redesign to `3.0.0`. The screenshots do not verify a saved `3.0.0` configuration.

## Documentation

| Document | Purpose |
|---|---|
| [Prompt Documentation](PROMPT_DOCUMENTATION.md) | Prompt identity, version history, visible prompt fragments, and evidence gaps |
| [Output Schema](OUTPUT_SCHEMA.md) | Single-issue and multi-issue fields, documented values, and schema limitations |
| [Project Architecture](PROJECT_ARCHITECTURE.md) | Logical Prompt Editor workflow and implementation boundaries |
| [Model Comparison](MODEL_COMPARISON.md) | Screenshot-based comparison and evaluation limitations |
| [Sample Test Cases](SAMPLE_TEST_CASES.md) | Nine assessment inputs and their response-evidence status |

## Certification

**SAP Certified – SAP Generative AI Developer**

- [View certificate (PDF)](01_Certificate/SAP-Generative-AI-Developer-Certificate.pdf)
- [Verify certification on Credly](https://www.credly.com/badges/8a5f8129-4b14-4918-8d71-1a2550539478/public_url)

The assessment instructions are preserved at [02_Project/SAP-Generative-AI-Developer-Assessment-Task-Instructions.pdf](02_Project/SAP-Generative-AI-Developer-Assessment-Task-Instructions.pdf).

## Repository Structure

```text
.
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
│   ├── 07-Gemini-Delivery-Comparison.png
│   ├── 08-Prompt-Editor-1.1.0-Additional-Capture.png
│   ├── 09-Prompt-Editor-1.1.0-Hardening.png
│   ├── 10-Prompt-Editor-1.1.0-Output.png
│   ├── 11-Prompt-Editor-2.0.0-Delivery-Assistant-Output.png
│   ├── 12-Prompt-Editor-2.0.0-User-and-Assistant-Output.png
│   ├── 13-Prompt-Editor-Multi-Issue-Prompt.png
│   └── 14-Prompt-Editor-Multi-Issue-Prompt-Second-Capture.png
├── MODEL_COMPARISON.md
├── OUTPUT_SCHEMA.md
├── PROJECT_ARCHITECTURE.md
├── PROMPT_DOCUMENTATION.md
├── README.md
├── SAMPLE_TEST_CASES.md
├── DELTA_MANIFEST.md
└── GITHUB_REVIEW_AND_PUSH_CHECKLIST.md
```

- `01_Certificate/` — SAP Generative AI Developer certificate.
- `02_Project/` — assessment task instructions.
- `03_Screenshots/` — six canonical screenshots and eight additional Prompt Editor captures.
- The six project Markdown files at the repository root document the project, workflow, evidence, and assessment. `DELTA_MANIFEST.md` and `GITHUB_REVIEW_AND_PUSH_CHECKLIST.md` are supplemental coordination files.

## Potential Future Improvements

These are proposals, not implemented capabilities:

- Export the prompt and schema in machine-readable form.
- Build a separate reproducible application or API integration.
- Add automated output validation and tests.
- Define a repeatable evaluation dataset and comparison criteria.
- Document safeguards for malformed output, prompt injection, and sensitive customer data.
- Add deployment, monitoring, and secret-management design if the project is later productized.
