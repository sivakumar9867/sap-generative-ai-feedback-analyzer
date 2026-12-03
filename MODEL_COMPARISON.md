# Model Comparison

## 1. Purpose and scope

This document records the model-comparison evidence recovered for the SAP Generative AI Feedback Analyzer. The comparison uses the same delivery-confusion example about order `#GGX33445` and a Premium Coffee Maker.

The repository contains visual response evidence for three models. The recovered material is qualitative and does not provide a repeatable benchmark, scored evaluation, statistical analysis, latency, cost, or repeated-run consistency. A screenshot of JSON-shaped text does not prove automated JSON parsing or schema validation.

## 2. Models and visible configuration

| Model | Exact visible identifier | Visible parameter count | Evidence file |
|---|---|---:|---|
| Gemini | `Gemini 2.5 Flash Lite (001)` | 3 | `03_Screenshots/01-Gemini-2.5-Flash-Lite-Response.png`; recovered Prompt Editor captures |
| OpenAI | `GPT-4.1 nano (2025-04-14)` | 5 | `03_Screenshots/02-GPT-4.1-nano-Response.png` |
| OpenAI | `GPT-5-Mini (2025-08-07)` | 2 | `03_Screenshots/03-GPT-5-Mini-Response.png` |

Only the count shown beside Parameters is recoverable. Parameter names and actual values are not visible in the collapsed configuration panels and should not be inferred.

## 3. Comparison setup and task input

| Item | Recovered value |
|---|---|
| Platform | SAP AI Launchpad Prompt Editor |
| Template | `feedback-analyzer-CERT1834` |
| Scenario | `orchestration` |
| Prompt version for comparison runs | `2.0.0` |
| Input variable | `user_email_placeholder` |
| Main test case | Delivery confusion for order `#GGX33445` |
| Product | Premium Coffee Maker |

The delivery message used for comparison is:

```text
Subject: Delivery confusion for order #GGX33445

My order #GGX33445 (a "Premium Coffee Maker") was marked as delivered two days ago, but I haven't received it. My neighbor also didn't get it. The tracking link just says "delivered." Can you please investigate with the shipping company and give me an update?
```

The supplied comparison-procedure reference instructs using the same input for all three available LLMs, then comparing accuracy, completeness, and valid JSON.

## 4. Recovered response evidence

The comparison model screenshots show JSON-shaped text for the same delivery scenario. In addition, a recovered version `2.0.0` screenshot contains a Gemini Assistant-role block with `Actionable_Resolution_Points`. A separate Gemini response-panel capture shows only the seven base fields. These are distinct captured outputs/states and must not be merged into a single response.

### 4.1 Gemini 2.5 Flash Lite (001) — Assistant-role block with resolution points

**Evidence:** `03_Screenshots/Recovered/Prompt_Editor_2.0.0_User_and_Assistant_Output.png`.

The screenshot displays version `2.0.0`, a User message, and an Assistant-role block containing:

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

The adjacent model configuration screenshot identifies `Gemini 2.5 Flash Lite (001)`. The response is visible in an Assistant-role block under editor version `2.0.0`; this is not evidence that it was saved into version `2.2.0`.

### 4.2 Gemini 2.5 Flash Lite (001) — separate response-panel capture

**Evidence:** `03_Screenshots/Recovered/Prompt_Editor_2.0.0_Delivery_Assistant_Output.png` and `Gemini_Delivery_Comparison.png`.

These captures show a Gemini response panel under editor version `2.0.0` with the following visible fields: `Feedback_ID`, `Main_Category`, `Customer_Sentiment`, `Issue_Summary`, `Order_Reference_ID`, `Product_Reference`, and `Suggested_Department`. The visible response panel does not show `Actionable_Resolution_Points`. The response summary is clipped at the right edge in these captures.

This is a distinct capture from the Assistant-role JSON in Section 4.1. Its visible `Order_Reference_ID` is `GGX33445`, without the leading `#`. The evidence set therefore contains both a Gemini Assistant block with resolution points and a separate Gemini response-pane output without the visible resolution-points array and without the leading `#` in that field.

### 4.3 GPT-4.1 nano (2025-04-14)

**Evidence:** `03_Screenshots/02-GPT-4.1-nano-Response.png`.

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

The displayed response contains the seven base fields and does not show `Actionable_Resolution_Points`. The `Order_Reference_ID` value shown is `GGX33445`, without the `#` symbol.

### 4.4 GPT-5-Mini (2025-08-07)

**Evidence:** `03_Screenshots/03-GPT-5-Mini-Response.png`.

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

**Transcription correction:** the screenshot shows `FB-GGX33445-001` (prefix `FB-`), not `EB-GGX33445-001`. The displayed response does not show `Actionable_Resolution_Points`, and its `Order_Reference_ID` omits `#`.

## 5. Field-level comparison

| Observation | Gemini Assistant block | Gemini separate response pane | GPT-4.1 nano | GPT-5-Mini |
|---|---|---|---|---|
| JSON-shaped response visible | Yes | Yes | Yes | Yes |
| Seven base fields shown | Yes | Yes | Yes | Yes |
| `Actionable_Resolution_Points` visible | Yes; three points | Not in visible response | No | No |
| `#` preserved in `Order_Reference_ID` | Yes | No | No | No |
| `Issue_Summary` | Full text recovered in Assistant block | Clipped in response panel | Compact | More descriptive |
| Parameter count visible | 3 for Gemini model | 3 | 5 | 2 |

This table compares the visible captures only. It does not establish which run is newer, whether the prompt state changed between runs, or whether a displayed output was copied into the Assistant role of a later version.

## 6. Assessment criteria and qualitative observation

The supplied task guidance asks for a comparison of:

- Accuracy.
- Completeness.
- Valid JSON.

The captured outputs also allow field-level review of:

- `Main_Category`.
- `Customer_Sentiment`.
- `Suggested_Department`.
- `Actionable_Resolution_Points`.
- Preservation of order-reference symbols.

The initial repository README described Gemini 2.5 Flash Lite as appearing to be the strongest fit among the shown examples because one captured response included the expected structured routing fields. This is a **qualitative preference in an early README**, not a measured benchmark. The current evidence does not include formal scores, repeated runs under controlled conditions, or a verified selection record.

## 7. `2.2.0` selected-output requirement

The assessment roadmap says to save the best model output in version `2.2.0`, placing the literal label `Optimal Model Output` at the top of the Assistant response.

The recovered Gemini Assistant block is displayed under a `2.0.0` editor header. The available sources do not show:

- A `2.2.0` editor header with the selected Assistant content.
- The literal `Optimal Model Output` label above that content.
- A complete screenshot proving the save operation.
- A verified written rationale from the selected version.

Therefore, Gemini's early qualitative preference can be documented, but the `2.2.0` selection/save requirement remains unverified.

## 8. Evidence limitations

The available material does not establish:

- Accuracy percentages or benchmark scores.
- Formal completeness or JSON-conformance scores.
- Latency, throughput, token usage, or cost.
- Repeated-run consistency.
- Full model parameter names and values.
- A machine-readable copy of each response run.
- Automated JSON parsing or validation.
- A completed `2.2.0` Assistant-role save with `Optimal Model Output`.

## 9. Conclusion

Three models are visibly represented in the same delivery-comparison task. The Gemini evidence includes one Assistant-role block with three actionable resolution points and exact order-reference symbol preservation. A separate Gemini response-panel capture does not display the resolution-points array and omits `#` from `Order_Reference_ID`. The two GPT response screenshots show the seven base fields, omit the resolution-points field, and also omit `#` from `Order_Reference_ID`.

These observations support a qualitative comparison, not a formal performance ranking. The early README's Gemini preference should remain labelled qualitative, and the required `2.2.0` Assistant-role save remains open until confirmed in SAP.
