# Prompt Engineering: Practical Experiments

**Project Type:** Hands-on Prompt Engineering  
**Platform:** Google AI Studio  
**Model:** Google Gemini — [Add exact model name from AI Studio]  
**Date:** December 20, 2026

---

# 1. Introduction

## Objective

The objective of this project is to explore three important prompt engineering techniques and understand how they influence the behaviour, accuracy, and reliability of Large Language Models (LLMs).

The three techniques explored are:

1. Zero-shot vs Few-shot Prompting
2. Chain-of-Thought Prompting
3. Structured Output (JSON)

All experiments were performed using Google AI Studio without writing code.

# 2. Experiment 1: Zero-shot vs Few-shot Prompting

## Objective

To compare how providing examples in a prompt influences the classification of customer feedback.

### Task

Classify customer feedback into one of three sentiment categories:

- Positive
- Negative
- Neutral

### A. Zero-shot Prompting

**Prompt:**

```text
Classify the sentiment of this customer feedback into exactly one category: Positive, Negative, or Neutral.

Return only the category name.

Customer feedback:
"The delivery was late, but the product quality was surprisingly good."
```

**Actual Model Output:**

```text
Neutral
```

### B. Few-shot Prompting

**Prompt:**

```text
Classify customer feedback into exactly one of these categories: Positive, Negative, or Neutral.

Follow these examples:

Input: "The product exceeded my expectations. Excellent quality!"
Output: Positive

Input: "The item arrived broken and customer support was unhelpful."
Output: Negative

Input: "The package arrived yesterday."
Output: Neutral

Input: "I love the design, but the battery life is terrible."
Output: Negative

Input: "Affordable price and excellent customer service."
Output: Positive

Now classify this feedback:

"The delivery was late, but the product quality was surprisingly good."

Return only one category. Do not explain.
```

**Actual Model Output:**

```text
Positive
```

### Comparison

| Evaluation | Zero-shot | Few-shot |
|---|---|---|
| Examples provided | No | 5 |
| Output | Neutral | Positive |
| Output format | Single category | Single category |
| Classification changed | — | Yes |

### Analysis

The zero-shot prompt classified the feedback as Neutral, whereas the few-shot prompt classified it as Positive.

Providing examples influenced how the model interpreted mixed customer feedback. This demonstrates that few-shot prompting can guide model behaviour through examples without requiring model training.

However, a change in output does not automatically mean improved accuracy. A predefined ground-truth label would be required to determine which classification is correct.

# 3. Experiment 2: Chain-of-Thought Prompting

## Objective

To compare direct prompting with step-by-step instructions on a multi-step mathematical reasoning problem.

### Problem Statement

A shop sells notebooks and pens.

A notebook costs ₹40 more than a pen.

Three notebooks and two pens cost ₹200 in total.

What is the price of one notebook and one pen?

### A. Direct Prompting

**Prompt:**

```text
A shop sells notebooks and pens.

A notebook costs ₹40 more than a pen.

Three notebooks and two pens cost ₹200 in total.

What is the price of one notebook and one pen?

Give only the final answer.
```

**Actual Model Output:**

```text
Notebook: ₹56, Pen: ₹16
```

### B. Step-by-step Prompting

**Prompt:**

```text
Solve the following problem carefully.

A shop sells notebooks and pens.

A notebook costs ₹40 more than a pen.

Three notebooks and two pens cost ₹200 in total.

Show a concise step-by-step explanation. Write the equations, solve for both variables, and state the final price of one notebook and one pen separately.
```

**Actual Model Output:**

Step 1: Define the variables

Let n be the price of one notebook (in ₹).

Let p be the price of one pen (in ₹).

Step 2: Write the equations

1. A notebook costs ₹40 more than a pen:

n = p + 40

2. Three notebooks and two pens cost ₹200 in total:

3n + 2p = 200

Step 3: Solve for p

Substitute n = p + 40 into the second equation:

3(p + 40) + 2p = 200

3p + 120 + 2p = 200

5p + 120 = 200

5p = 80

p = 16

Step 4: Solve for n

Substitute p = 16 back into the first equation:

n = 16 + 40

n = 56

Final Answer:

- Price of one notebook: ₹56
- Price of one pen: ₹16

### Comparison

| Evaluation | Direct | Step-by-step |
|---|---|---|
| Correct answer | Yes | Yes |
| Equations displayed | No | Yes |
| Explanation provided | No | Yes |
| Final answer | ₹56, ₹16 | ₹56, ₹16 |

### Analysis

Both prompting approaches produced the correct mathematical answer.

The direct prompt generated only the final result, whereas the step-by-step prompt provided equations, substitutions, and a clear explanation.

In this experiment, step-by-step prompting improved explainability but did not improve final answer accuracy because both approaches were already correct.

# 4. Experiment 3: Structured JSON Output

## Objective

To evaluate whether an LLM can extract information from different invoice descriptions and return structured JSON.

### Defined JSON Schema

The required output contains four fields:

```json
{
  "customer_name": "string",
  "invoice_date": "YYYY-MM-DD",
  "amount": 0.00,
  "currency": "string"
}
```

### Main Prompt

```text
You are an invoice information extraction assistant.

Extract these four fields from the input:

- customer_name
- invoice_date
- amount
- currency

Return ONLY a valid JSON object with exactly these four keys.

Rules:
1. customer_name must be a string or null.
2. invoice_date must follow YYYY-MM-DD format or be null.
3. amount must be a number or null.
4. currency must be a string or null.
5. Never invent missing information.
6. Do not include explanations or Markdown code fences.
7. Ensure valid JSON syntax.
```

The same prompt was used for all five test inputs.

## Test 1 — Complete Invoice Information

**Input:**

```text
Invoice issued to Rahul Sharma on 15 December 2026. Total amount payable is ₹4,500.
```

**Actual Model Output:**

```json
{
  "customer_name": "Rahul Sharma",
  "invoice_date": "2026-12-15",
  "amount": 4500,
  "currency": "INR"
}
```

**Result:** Passed.

All four fields were extracted correctly.

## Test 2 — Different Currency and Date Format

**Input:**

```text
Customer: Priya Kumar. Invoice date: 2026-11-20. Total: $250.75.
```

**Actual Model Output:**

```json
{
  "customer_name": "Priya Kumar",
  "invoice_date": "2026-11-20",
  "amount": 250.75,
  "currency": "USD"
}
```

**Result:** Passed.

The model correctly identified the customer, date, amount, and USD currency.

## Test 3 — Missing Invoice Date

**Input:**

```text
Invoice for Arjun from ABC Stores. Amount due: ₹1,250.
```

**Actual Model Output:**

```json
{
  "customer_name": "Arjun",
  "invoice_date": null,
  "amount": 1250,
  "currency": "INR"
}
```

**Result:** Passed.

The model correctly used null for the missing invoice date instead of inventing a value.

## Test 4 — Unstructured Invoice Description

**Input:**

```text
Hey, this is to confirm that Meena's purchase was billed on 3 October 2026, and the final amount after discount came to Rs. 899.
```

**Actual Model Output:**

```json
{
  "customer_name": "Meena",
  "invoice_date": "2026-10-03",
  "amount": 899,
  "currency": "INR"
}
```

**Result:** Passed.

The model successfully extracted information from an informal paragraph and converted the date into the required ISO format.

## Test 5 — Missing Customer Name

**Input:**

```text
Invoice dated 2026-12-18. Total amount is EUR 120.50. Payment is pending.
```

**Actual Model Output:**

```json
{
  "customer_name": null,
  "invoice_date": "2026-12-18",
  "amount": 120.5,
  "currency": "EUR"
}
```

**Result:** Passed.

The model correctly handled the missing customer name using null.

## Evaluation Results

| Test | JSON structure | Field extraction | Result |
|---|---|---|---|
| 1 | Correct | Correct | Passed |
| 2 | Correct | Correct | Passed |
| 3 | Correct | Correct | Passed |
| 4 | Correct | Correct | Passed |
| 5 | Correct | Correct | Passed |

### Success Rate

Successful extraction tests: 5

Total test inputs: 5

Success rate:

5 / 5 × 100 = 100%

### Analysis

The model successfully extracted all available information across the five test cases.

The explicit field definitions, date formatting requirements, and null-handling instructions helped produce consistent structured outputs.

The tests also demonstrated that the model could handle different currencies, missing information, and unstructured descriptions.

An important observation is that correct JSON structure and correct information extraction are two separate requirements. Both need to be evaluated when designing reliable structured-output prompts.

**Output-format note:** The copied responses were accompanied by an additional `**svg**` marker in the displayed chat. The JSON objects themselves contained the expected fields and values. Strict whole-response JSON-only compliance would require checking whether that marker is part of the model response or a separate interface artifact.

# 5. Overall Findings

| Technique | Main Observation |
|---|---|
| Zero-shot Prompting | Generated a classification without examples. |
| Few-shot Prompting | Examples influenced classification behaviour. |
| Step-by-step Prompting | Produced a more detailed explanation for a reasoning problem. |
| Structured Output | Successfully extracted information into the defined JSON structure across five tests. |

## Key Learnings

1. Prompt structure influences how an LLM interprets and responds to instructions.
2. Few-shot prompting provides examples that guide expected model behaviour.
3. Step-by-step instructions can improve the explainability of multi-step reasoning tasks.
4. Explicit schemas help guide LLMs towards consistent structured outputs.
5. Missing-value instructions help prevent the model from inventing information.
6. Testing multiple inputs is important for evaluating reliability.
7. Correct formatting does not always guarantee correct information.

# 6. Conclusion

Through these practical experiments, I explored three important prompt engineering techniques using Google AI Studio.

The experiments demonstrated how different prompting approaches influence classification, mathematical reasoning explanations, and structured information extraction.

I learned that designing effective prompts involves more than simply asking questions. It requires defining clear instructions, providing useful examples, specifying output formats, and evaluating model responses across different test cases.

This exercise provided practical experience in understanding how prompt engineering can improve the consistency, explainability, and reliability of Large Language Model applications.

---

**Experiments Conducted:** 3  
**Structured Extraction Tests:** 5  
**Structured Extraction Success Rate:** 100%
