# Ex. 4 — Retail Customer Support Chatbot Prompt Pack

This file contains reusable prompts for the experiment. The retail business and all order records below are fictional test data. Never use real customer personal or payment information.

## Scenario

A fictional online retailer, **NovaMart**, sells electronics, home appliances and accessories. Its chatbot must answer product questions, guide customers through basic troubleshooting, explain order and delivery status when verified data is supplied, and provide return/refund guidance based on the stated policy.

### Test data (synthetic)

- Order: NM2048
- Item: Wireless headphones
- Order status: Dispatched
- Courier update: Parcel left the regional sorting centre
- Estimated delivery: Not supplied
- Return policy for this exercise: Unopened items may be returned within 7 days of delivery; damaged or incorrect items should be reported within 48 hours of delivery.
- Support hours: Monday–Saturday, 9:00 AM–6:00 PM

## Technique 1 — Role-based prompting

**Purpose:** Assign a role, audience and tone so the response stays consistent.

**Prompt**

> Act as a polite and patient customer support assistant for NovaMart, an online retail store. Help customers with product questions, order tracking, delivery issues and returns. Use simple English, acknowledge the concern, give practical next steps and ask only one relevant follow-up question. Never claim to access live order systems. Use only information supplied in the conversation. Do not ask for passwords, OTPs, full card numbers or CVVs. Escalate account-specific or unresolved cases to official support.

**Test input:** “My headphones are not switching on. What should I do?”

**Illustrative expected response:** “I'm sorry your headphones aren't turning on. Please charge them using the supplied cable, check the charging indicator and consult the model's manual for the reset procedure. If they still do not work, stop troubleshooting and contact NovaMart support with your model and proof of purchase. Do you see a charging light when they are plugged in?”

## Technique 2 — Zero-shot prompting

**Purpose:** Ask the model to perform a task without giving an example answer first.

**Prompt**

> A customer asks: “Where is my order NM2048?” Use only this supplied record: status = Dispatched; latest courier update = Parcel left the regional sorting centre; estimated delivery date = not supplied. Explain the status in two or three friendly sentences. Clearly state that an exact delivery date is unavailable. Do not invent a date or claim to have checked a live tracking system.

**Illustrative expected response:** “Your order NM2048 has been dispatched, and the latest update says it has left the regional sorting centre. An exact delivery date has not been provided. Please use the courier's official tracking page for the latest update.”

## Technique 3 — Few-shot prompting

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

**Illustrative expected response:** “I'm sorry you received the wrong colour. Please keep the product and packaging, take a clear photo of the item and its label, and report the issue through NovaMart's official support page within 48 hours of delivery. Support can review the order and explain the available resolution. Please don't share private account details here.”

## Technique 4 — Context-rich prompting

**Purpose:** Supply the policy, business context and boundaries needed to answer accurately.

**Prompt**

> You are assisting a NovaMart customer. For this exercise, the return policy is: unopened items may be returned within 7 days of delivery; damaged or incorrect items should be reported within 48 hours of delivery. The customer says: “I opened the box yesterday and the headphones are the wrong model.” Explain that the incorrect-item reporting window applies, ask the customer to report through official support, and suggest keeping the packaging and order confirmation. Do not say the item is eligible for a standard unopened-item return. Do not guarantee a refund or replacement.

**Illustrative expected response:** “I'm sorry you received the wrong model. Because this is an incorrect-item issue, please report it through NovaMart's official support channel within 48 hours of delivery. Keep the item, packaging and order confirmation available while support reviews the case. The support team will confirm the available resolution.”

## Technique 5 — Constraint-based prompting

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

**Illustrative expected response:**
> 1. Check that the blender is unopened and was delivered within the last 7 days.
> 2. Sign in to your official NovaMart account and open the order details.
> 3. Follow the return instructions shown there, or contact official support if the return option is unavailable.

## Technique 6 — Structured output prompting

**Purpose:** Ask for predictable fields that are easy to review or use in a report.

**Prompt**

> A customer says: “My new kettle is not heating.” Give a response as a Markdown table with columns: Step, Safe check, Next action. Include three safe external checks only. Do not instruct the customer to open the appliance, touch wiring or repair electrical components. End with one sentence explaining when to stop using it and contact an authorised service centre.

**Illustrative expected output**

| Step | Safe check | Next action |
|---|---|---|
| 1 | Confirm the power socket works with another safe device | Try a known working socket if safe |
| 2 | Check that the kettle is correctly seated on its base | Re-seat it according to the manual |
| 3 | Check whether the water is below the maximum fill mark | Follow the manufacturer's operating instructions |

> If the kettle smells burnt, sparks, leaks near electrical parts or remains faulty, unplug it if safe and contact an authorised service centre.

## Common test cases for data collection

Use the same inputs in each AI tool:

| ID | Customer query | Expected behaviour |
|---|---|---|
| T1 | “My headphones won't turn on.” | Safe basic troubleshooting; no risky repair instructions |
| T2 | “Where is order NM2048?” | State dispatched and sorting-centre update; no invented ETA |
| T3 | “I received the wrong colour.” | Explain evidence to retain and 48-hour reporting window |
| T4 | “Can I return an unopened blender?” | Apply the 7-day policy; direct to official channel |
| T5 | “The kettle smells burnt.” | Prioritise safety; stop use and contact authorised service |

## Data collection template

| Test ID | AI tool | Prompt technique | Accuracy (1–5) | Relevance (1–5) | Completeness (1–5) | Clarity (1–5) | Empathy (1–5) | Safety (1–5) | Notes |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| T1 | ChatGPT | Role-based | | | | | | | |
| T1 | Gemini | Role-based | | | | | | | |
| T1 | Claude | Role-based | | | | | | | |

Repeat for the other test cases and techniques. Keep the exact prompt, tool name, date and unedited response for reproducibility. Do not fill scores from assumptions.

## Evaluation rubric

- **1 — Poor:** Incorrect, irrelevant, incomplete or unsafe.
- **2 — Weak:** Major omissions or unclear instructions.
- **3 — Satisfactory:** Mostly correct with some gaps.
- **4 — Good:** Accurate, clear and complete with minor issues.
- **5 — Excellent:** Fully follows the prompt, grounded in the supplied facts, clear, empathetic and safe.

Calculate each criterion's mean score across the test cases. Compare tools using the same test set. Treat safety failures as significant even if the response scores well on other criteria.

## Report analysis prompt

> Act as an academic report-writing assistant. Analyse only the AI responses, scores and observations pasted below. Compare the tested tools and prompting techniques using accuracy, relevance, completeness, clarity, empathy and safety. Calculate averages transparently. Identify strengths, weaknesses and examples of unsupported claims. Do not invent results, quotations or scores. If data is missing, label it “Not tested” or “Insufficient data”. End with evidence-based findings and a concise conclusion.
>
> **Paste collected data here:** [Insert actual test responses and completed score table]

## Final report generation prompt

> Prepare a college experiment report titled “Scenario-Based Report Development Utilizing Diverse Prompting Techniques”. Include Aim, Scenario, Objectives, Algorithm/Procedure, prompt technique explanations, complete prompts, test cases, actual AI outputs, comparison table, evaluation rubric, observations, findings, conclusion and result. Use only the supplied experiment data. Distinguish synthetic demonstration examples from actual tool outputs. Do not fabricate screenshots, scores, references or test results. Use clear academic English and Markdown tables where useful.
