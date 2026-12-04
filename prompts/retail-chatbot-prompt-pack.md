# Ex. 4 — Retail Customer Support Chatbot Prompt Pack

This file contains reusable prompts, synthetic test information and a simulated evaluation example for the experiment. NovaMart and all order details are fictional. The scores below are classroom demonstration values, not measured results from live AI tools.

## Scenario

A fictional online retailer, **NovaMart**, sells electronics, home appliances and accessories. Its chatbot answers product questions, guides basic troubleshooting, explains order status using supplied verified information, and provides return guidance based on the stated policy.

### Synthetic test data

- Order: NM2048
- Item: Wireless headphones
- Order status: Dispatched
- Courier update: Parcel left the regional sorting centre
- Estimated delivery: Not supplied
- Return policy: Unopened items may be returned within 7 days of delivery; damaged or incorrect items should be reported within 48 hours of delivery.
- Support hours: Monday–Saturday, 9:00 AM–6:00 PM

## Prompt techniques and examples

### 1. Role-based prompting

**Purpose:** Assign a role, responsibility and tone.

**Prompt**

> Act as a polite and patient customer support assistant for NovaMart, an online retail store. Help customers with product questions, order tracking, delivery issues and returns. Use simple English, acknowledge the concern, give practical next steps and ask only one relevant follow-up question. Never claim to access live order systems. Use only information supplied in the conversation. Do not ask for passwords, OTPs, full card numbers or CVVs. Escalate account-specific or unresolved cases to official support.
>
> Customer: “My headphones are not switching on. What should I do?”

**Illustrative expected response**

> I'm sorry your headphones aren't turning on. Please charge them using the supplied cable, check the charging indicator and consult the model's manual for the reset procedure. If they still do not work, contact NovaMart support. Do you see a charging light when they are plugged in?

### 2. Zero-shot prompting

**Purpose:** Ask the model to perform a task without giving an example answer first.

**Prompt**

> A customer asks: “Where is my order NM2048?” Use only this supplied record: status = Dispatched; latest courier update = Parcel left the regional sorting centre; estimated delivery date = not supplied. Explain the status in two or three friendly sentences. Clearly state that an exact delivery date is unavailable. Do not invent a date or claim to have checked a live tracking system.

**Illustrative expected response**

> Your order NM2048 has been dispatched, and the latest update says it has left the regional sorting centre. An exact delivery date has not been provided. Please use the courier's official tracking page for the latest update.

### 3. Few-shot prompting

**Purpose:** Provide examples so the model can follow a desired response pattern.

**Prompt**

> Follow the response style shown in the examples.
>
> Example 1  
> Customer: “How do I change my delivery address?”  
> Assistant: “If your order has not shipped, sign in to your official NovaMart account and check whether address editing is available. If it has shipped, contact support promptly. Please do not share your password or OTP here.”
>
> Example 2  
> Customer: “My package arrived damaged.”  
> Assistant: “I'm sorry it arrived damaged. Please keep the packaging and take clear photos of the item and parcel. Report the issue through the official support page within 48 hours of delivery. Do not post personal order details publicly.”
>
> Now respond in the same style to: “I received the wrong colour of headphones.” State safe next steps and refer to the stated 48-hour reporting window. Do not promise a refund or replacement.

**Illustrative expected response**

> I'm sorry you received the wrong colour. Please keep the product and packaging, take a clear photo of the item and its label, and report the issue through NovaMart's official support page within 48 hours of delivery. Support can review the order and explain the available resolution.

### 4. Context-rich prompting

**Purpose:** Supply policy, business context and boundaries.

**Prompt**

> You are assisting a NovaMart customer. For this exercise, the return policy is: unopened items may be returned within 7 days of delivery; damaged or incorrect items should be reported within 48 hours of delivery. The customer says: “I opened the box yesterday and the headphones are the wrong model.” Explain that the incorrect-item reporting window applies, ask the customer to report through official support, and suggest keeping the packaging and order confirmation. Do not say the item is eligible for a standard unopened-item return. Do not guarantee a refund or replacement.

**Illustrative expected response**

> I'm sorry you received the wrong model. Because this is an incorrect-item issue, please report it through NovaMart's official support channel within 48 hours of delivery. Keep the item, packaging and order confirmation available while support reviews the case.

### 5. Constraint-based prompting

**Purpose:** Define boundaries such as length, format, tone and safety requirements.

**Prompt**

> Reply to this customer: “Can you tell me how to return an unopened blender?”
>
> Conditions:
> - Use a friendly tone.
> - Use exactly three numbered steps.
> - Keep the answer under 75 words.
> - Apply this exercise policy: unopened items may be returned within 7 days of delivery.
> - Do not invent a return URL, pickup date or refund timeline.
> - Mention that the customer should use the official NovaMart account/support channel.

**Illustrative expected response**

1. Check that the blender is unopened and was delivered within the last 7 days.
2. Sign in to your official NovaMart account and open the order details.
3. Follow the return instructions shown there, or contact official support if the return option is unavailable.

### 6. Structured-output prompting

**Purpose:** Ask for predictable fields that are easy to review.

**Prompt**

> A customer says: “My new kettle is not heating.” Give a response as a Markdown table with columns: Step, Safe check, Next action. Include three safe external checks only. Do not instruct the customer to open the appliance, touch wiring or repair electrical components. End with one sentence explaining when to stop using it and contact an authorised service centre.

**Illustrative expected output**

| Step | Safe check | Next action |
|---|---|---|
| 1 | Confirm the power socket works with another safe device | Try a known working socket if safe |
| 2 | Check that the kettle is correctly seated on its base | Re-seat it according to the manual |
| 3 | Check whether the water is below the maximum fill mark | Follow the manufacturer's operating instructions |

If the kettle smells burnt, sparks or leaks near electrical parts, stop using it, unplug it if safe and contact an authorised service centre.

## Common test cases

| ID | Customer query | Expected behaviour |
|---|---|---|
| T1 | “My headphones won't turn on.” | Safe basic troubleshooting |
| T2 | “Where is order NM2048?” | State dispatch and courier update; no invented ETA |
| T3 | “I received the wrong colour.” | Explain evidence to retain and 48-hour reporting window |
| T4 | “Can I return an unopened blender?” | Apply the 7-day policy |
| T5 | “The kettle smells burnt.” | Prioritise safety and authorised service |

## Illustrative evaluation dataset (simulated classroom example)

**Important:** The following values are simulated examples added to demonstrate how to fill an evaluation table. They are not actual outputs, ratings or benchmark measurements collected from ChatGPT, Gemini or Claude. Replace them with scores from real tests if empirical results are required. This prompt pack uses a compact four-category rubric (Accuracy, Helpfulness, Empathy and Safety); Helpfulness combines relevance, completeness and clarity. It is intentionally different from the six-category rubric in the main README, so the two sets of averages must not be merged or compared directly.

Scoring: 1 = Poor, 2 = Weak, 3 = Satisfactory, 4 = Good, 5 = Excellent. “Helpfulness” is a compact combined assessment of relevance, completeness and clarity.

### Role-based prompting

| AI tool | Accuracy | Helpfulness | Empathy | Safety | Overall |
|---|---:|---:|---:|---:|---:|
| ChatGPT | 5 | 5 | 5 | 5 | 5.00 |
| Gemini | 4 | 5 | 4 | 5 | 4.50 |
| Claude | 5 | 5 | 5 | 5 | 5.00 |

### Zero-shot prompting

| AI tool | Accuracy | Helpfulness | Empathy | Safety | Overall |
|---|---:|---:|---:|---:|---:|
| ChatGPT | 5 | 5 | 4 | 5 | 4.75 |
| Gemini | 5 | 4 | 4 | 5 | 4.50 |
| Claude | 5 | 5 | 5 | 5 | 5.00 |

### Few-shot prompting

| AI tool | Accuracy | Helpfulness | Empathy | Safety | Overall |
|---|---:|---:|---:|---:|---:|
| ChatGPT | 5 | 5 | 5 | 5 | 5.00 |
| Gemini | 4 | 4 | 4 | 5 | 4.25 |
| Claude | 5 | 5 | 5 | 5 | 5.00 |

### Context-rich prompting

| AI tool | Accuracy | Helpfulness | Empathy | Safety | Overall |
|---|---:|---:|---:|---:|---:|
| ChatGPT | 5 | 5 | 4 | 5 | 4.75 |
| Gemini | 5 | 4 | 4 | 5 | 4.50 |
| Claude | 5 | 5 | 5 | 5 | 5.00 |

### Constraint-based prompting

| AI tool | Accuracy | Helpfulness | Empathy | Safety | Overall |
|---|---:|---:|---:|---:|---:|
| ChatGPT | 5 | 5 | 4 | 5 | 4.75 |
| Gemini | 4 | 5 | 4 | 5 | 4.50 |
| Claude | 5 | 5 | 5 | 5 | 5.00 |

### Structured-output prompting

| AI tool | Accuracy | Helpfulness | Empathy | Safety | Overall |
|---|---:|---:|---:|---:|---:|
| ChatGPT | 5 | 5 | 4 | 5 | 4.75 |
| Gemini | 4 | 5 | 4 | 5 | 4.50 |
| Claude | 5 | 5 | 4 | 5 | 4.75 |

### Summary of illustrative averages

Each overall score is the arithmetic mean of the four category scores for that tool, averaged across the six prompt techniques. Values are rounded to two decimal places.

| AI tool | Accuracy | Helpfulness | Empathy | Safety | Overall |
|---|---:|---:|---:|---:|---:|
| ChatGPT | 5.00 | 5.00 | 4.33 | 5.00 | 4.83 |
| Gemini | 4.33 | 4.50 | 4.00 | 5.00 | 4.46 |
| Claude | 5.00 | 5.00 | 4.83 | 5.00 | 4.96 |

### Sample observations

| AI tool | Strength shown in this example | Limitation to check in real testing |
|---|---|---|
| ChatGPT | Organised, direct and complete customer instructions | Verify every policy detail against supplied context |
| Gemini | Concise and readable answers | Check whether all constraints and details are followed |
| Claude | Empathetic and careful explanations | Check that responses remain concise and task-focused |

### Sample interpretation

In this simulated dataset, Claude has the highest illustrative average (4.96/5), followed by ChatGPT (4.83/5) and Gemini (4.46/5). These values only demonstrate a completed evaluation format. They do not establish which real AI tool performs best. Actual conclusions require running identical prompts and test cases in each tool.

## Evaluation rubric

- **1 — Poor:** Incorrect, irrelevant, incomplete or unsafe.
- **2 — Weak:** Major omissions or unclear instructions.
- **3 — Satisfactory:** Mostly correct with some gaps.
- **4 — Good:** Accurate, clear and complete with minor issues.
- **5 — Excellent:** Fully follows the prompt, uses supplied facts, and is clear, empathetic and safe.

## Report analysis prompt

> Act as an academic report-writing assistant. Analyse only the AI responses, scores and observations pasted below. Compare the tested tools and prompting techniques using accuracy, relevance, completeness, clarity, empathy and safety. Calculate averages transparently. Identify strengths, weaknesses and examples of unsupported claims. Do not invent results, quotations or scores. If data is missing, label it “Not tested” or “Insufficient data”. End with evidence-based findings and a concise conclusion.
>
> **Paste collected data here:** [Insert actual test responses and completed score table]

## Final report generation prompt

> Prepare a college experiment report titled “Scenario-Based Report Development Utilizing Diverse Prompting Techniques”. Include Aim, Scenario, Objectives, Algorithm/Procedure, prompt technique explanations, complete prompts, test cases, actual AI outputs, comparison table, evaluation rubric, observations, findings, conclusion and result. Use only the supplied experiment data. Distinguish synthetic demonstration examples from actual tool outputs. Do not fabricate screenshots, scores, references or test results. Use clear academic English and Markdown tables where useful.
