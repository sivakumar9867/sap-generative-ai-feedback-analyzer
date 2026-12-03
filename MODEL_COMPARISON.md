# Model Comparison

## 1. Purpose and Scope

This document records the model-comparison evidence available in this repository for the SAP Generative AI customer-feedback analysis project.

The comparison is limited to the visible Prompt Editor configuration and response screenshots. It documents observable response presentation and field visibility only. It does not provide benchmark scores, accuracy measurements, latency, cost, token usage, repeated-run consistency, or a definitive model ranking.

The assessment instructions require a model comparison and selection. The original README in the initial repository commit contains a qualitative preference for Gemini 2.5 Flash Lite among the shown examples because its response includes the expected structured routing fields. This is a historical qualitative rationale, not a formal benchmark or independently verified performance ranking. The required saved `Optimal Model Output` in version `2.2.0` is still not verified.

Evidence sources include:

- `README.md`
- `PROMPT_DOCUMENTATION.md`
- `OUTPUT_SCHEMA.md`
- `SAMPLE_TEST_CASES.md`
- `02_Project/SAP-Generative-AI-Developer-Assessment-Task-Instructions.pdf`
- `03_Screenshots/01-Gemini-2.5-Flash-Lite-Response.png`
- `03_Screenshots/02-GPT-4.1-nano-Response.png`
- `03_Screenshots/03-GPT-5-Mini-Response.png`
- Additional screenshots in `SAP_GenAI_Recent_Conversation_Archive(1).zip`, `source/`

## 2. Models Evaluated

The three model identifiers visible in the comparison screenshots are:

| Model | Exact visible identifier | Screenshot |
|---|---|---|
| Gemini | `Gemini 2.5 Flash Lite (001)` | `03_Screenshots/01-Gemini-2.5-Flash-Lite-Response.png` |
| GPT-4.1 | `GPT-4.1 nano (2025-04-14)` | `03_Screenshots/02-GPT-4.1-nano-Response.png` |
| GPT-5 | `GPT-5-Mini (2025-08-07)` | `03_Screenshots/03-GPT-5-Mini-Response.png` |

The screenshots show the following visible parameter counts:

| Model | Visible parameter count |
|---|---:|
| `Gemini 2.5 Flash Lite (001)` | `Parameters (3)` |
| `GPT-4.1 nano (2025-04-14)` | `Parameters (5)` |
| `GPT-5-Mini (2025-08-07)` | `Parameters (2)` |

Only the counts are visible. Parameter names and values are not available in the repository evidence.

## 3. SAP AI Launchpad Prompt Editor Setup

The documented comparison uses:

| Configuration item | Evidence-supported value |
|---|---|
| Platform | SAP AI Launchpad Prompt Editor |
| Template | `feedback-analyzer-CERT1834` |
| Scenario | `orchestration` |
| Prompt version | `2.0.0` |
| Comparison input | Delivery feedback concerning order `#GGX33445` and `Premium Coffee Maker` |

The three comparison screenshots visibly show the same template context, scenario, prompt version, and general delivery-feedback scenario.

The original model-comparison response screenshots show the seven base response fields:

- `Feedback_ID`
- `Main_Category`
- `Customer_Sentiment`
- `Issue_Summary`
- `Order_Reference_ID`
- `Product_Reference`
- `Suggested_Department`

The additional screenshot `Prompt_Editor_2.0.0_User_and_Assistant_Output.png` shows a Gemini Assistant-role JSON block that also contains `Actionable_Resolution_Points`. Thus the field is evidenced in a visible Gemini output in a version `2.0.0` editor state, although the original three model-response screenshots do not show it for GPT-4.1 nano or GPT-5-Mini.

The repository does not contain a complete exported Prompt Editor configuration, complete parameter settings, or a machine-readable response schema.

## 4. Comparison Methodology

### Assessment-defined methodology

The assessment requires the evaluator to:

1. Use prompt version `2.0.0`.
2. Process the delivery feedback concerning order `#GGX33445`.
3. Run the same task with different available LLMs.
4. Review the generated JSON for accuracy, completeness, and format adherence.
5. Compare the outputs.
6. Select the best-performing model for the current setup.
7. Save the selected output as `Optimal Model Output` in version `2.2.0`.

Source: `02_Project/SAP-Generative-AI-Developer-Assessment-Task-Instructions.pdf`, Task 3.1, printed p. 7.

### Repository-confirmed execution evidence

Screenshots 01–03 show one visible response panel for each of the three models. They provide qualitative evidence that structured JSON-shaped responses were displayed for the delivery-comparison scenario.

The repository does not provide:

- A complete record of repeated executions.
- Formal evaluation scores.
- A documented accuracy or completeness review.
- The final model-selection rationale.
- The saved `Optimal Model Output`.

## 5. Available Response Evidence

The recovery archive contains a complete Gemini Assistant-role response and full JSON-shaped response transcriptions for all three model runs.

### Gemini 2.5 Flash Lite (001)

Sources:
- `Prompt_Editor_2.0.0_User_and_Assistant_Output.png` — complete JSON in an Assistant-role message block; editor header version `2.0.0`.
- `Gemini_Delivery_Comparison.png` — model selector visibly shows `Gemini 2.5 Flash Lite (001)` and response with the same `Feedback_ID`.

The complete Assistant-role JSON visible in the first screenshot is:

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

This proves the JSON was visible in an Assistant-role message block in a `2.0.0` editor state. It does **not** prove that it was copied into version `2.2.0` or labelled `Optimal Model Output` there.

### GPT-4.1 nano (2025-04-14)

Source: `03_Screenshots/02-GPT-4.1-nano-Response.png`.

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

The screenshot displays `Order_Reference_ID` as `GGX33445` without the leading `#`. It does not display `Actionable_Resolution_Points`.

### GPT-5-Mini (2025-08-07)

Source: `03_Screenshots/03-GPT-5-Mini-Response.png`.

```json
{
  "Feedback_ID": "FB-GGX33445-001",
  "Main_Category": "Delivery Problem",
  "Customer_Sentiment": "Negative",
  "Issue_Summary": "Order #GGX33445 (Premium Coffee Maker) is marked as delivered two days ago, but the customer and neighbor did not receive it. Tracking only shows \"delivered.\" Customer requests investigation with the shipping company and an update.",
  "Order_Reference_ID": "GGX33445",
  "Product_Reference": "Premium Coffee Maker",
  "Suggested_Department": "Logistics"
}
```

The recovered screenshot shows the `Feedback_ID` prefix as `FB-` (not `EB-`). The displayed `Order_Reference_ID` does not include the leading `#`, and the response does not display `Actionable_Resolution_Points`.

### Historical qualitative model-selection note

The initial repository README at commit `499510bda7805e9aa16527ae4277983c6b0fe8a5` (27 October 2026) states:

> Gemini 2.5 Flash Lite (001): appears to be the strongest fit among the shown examples because its response includes the expected structured routing fields.

The same README describes GPT-4.1 nano as compact and GPT-5-Mini as more descriptive. This is the original qualitative note, not a formal benchmark. The recovered Gemini Assistant-role response contains three actionable-resolution points; the two displayed GPT responses do not show that field.

## 6. Observable Differences

The following differences are limited to what can be seen in the comparison screenshots and the additional Gemini Assistant-role capture:

| Observation | `Gemini 2.5 Flash Lite (001)` | `GPT-4.1 nano (2025-04-14)` | `GPT-5-Mini (2025-08-07)` |
|---|---|---|---|
| Structured JSON-shaped response displayed | Yes | Yes | Yes |
| Seven base fields visibly present | Yes | Yes | Yes |
| `Actionable_Resolution_Points` visible in captured output | Yes, in the additional Assistant-role capture | No | No |
| Response presentation | Structured response view; issue summary partly clipped | Compact structured response view | Structured response view with a more descriptive visible issue summary |
| Visible parameter count | `Parameters (3)` | `Parameters (5)` | `Parameters (2)` |
| Parameter names and values visible | No | No | No |

The table records visual observations only. It does not establish accuracy, completeness, consistency, latency, cost, or ranking.

The original response screenshots 01–03 do not visibly show `Actionable_Resolution_Points` for GPT-4.1 nano or GPT-5-Mini. The additional Gemini Assistant-role capture does show the array with three distinct strings.

## 7. Evidence Limitations

The available evidence does not establish:

- Benchmark scores or accuracy percentages.
- Formal completeness or format-adherence scores.
- Latency or throughput.
- Token usage or cost.
- Repeated-run consistency.
- Parameter names or parameter values.
- A complete exported prompt configuration.
- A complete copy of each generated response.
- Automated JSON parsing or validation.
- The full input text as displayed during every model run.
- A formal measured ranking or benchmark-based selection rationale. (A qualitative Gemini preference is preserved in the initial README.)
- Proof that the Gemini output was copied to the Assistant role of prompt version `2.2.0`.
- The literal `Optimal Model Output` label and selected JSON inside version `2.2.0`.

Some screenshot content is clipped or constrained by the visible Prompt Editor area. Incomplete screenshot text is not reproduced as a complete response fixture.

The assessment requires selecting the best-performing model and saving its output as `Optimal Model Output` in version `2.2.0`. The repository does not contain sufficient evidence to identify which model was selected or to verify that the required saved output exists.

## 8. Conclusion

The repository provides visual evidence that `Gemini 2.5 Flash Lite (001)`, `GPT-4.1 nano (2025-04-14)`, and `GPT-5-Mini (2025-08-07)` were evaluated in the SAP AI Launchpad Prompt Editor using the `feedback-analyzer-CERT1834` template, the `orchestration` scenario, and prompt version `2.0.0`.

All three comparison screenshots show JSON-shaped responses for the documented delivery scenario and visibly include the same seven base fields. The screenshots show differences in response presentation, including a partially clipped Gemini summary, a compact GPT-4.1 nano response view, and a more descriptive visible GPT-5-Mini issue summary.

The original README records a qualitative preference for Gemini among the shown examples, supported by the presence of three actionable-resolution points in the recovered Gemini Assistant-role response. This is not a formal performance ranking. The repository still does not prove the required copy of the selected JSON and `Optimal Model Output` label into version `2.2.0`.
