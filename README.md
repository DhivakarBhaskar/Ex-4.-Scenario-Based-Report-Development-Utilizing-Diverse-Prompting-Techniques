# Experiment 04 — Scenario-Based Report Development Using Diverse Prompting Techniques

<p align="center">
  <img src="https://img.shields.io/badge/EXPERIMENT-04-2563EB?style=for-the-badge" alt="Experiment 04"/>
  <img src="https://img.shields.io/badge/DOMAIN-Retail%20Customer%20Support-0F766E?style=for-the-badge" alt="Retail Customer Support"/>
  <img src="https://img.shields.io/badge/FOCUS-Prompt%20Engineering-7C3AED?style=for-the-badge" alt="Prompt Engineering"/>
</p>

<p align="center">
  <strong>Designing an AI-Powered Retail Customer Support Chatbot</strong><br/>
  Prompt design · Experimentation · Data collection · Evaluation · Report development
</p>

<p align="center">
  <img src="images/retail-chatbot-prompt-workflow.svg" alt="Retail customer support chatbot prompt workflow" width="100%"/>
</p>

---

## 1. Aim

To design and develop prompts using diverse prompt engineering techniques for an AI-powered chatbot that handles customer inquiries in a retail environment, and to use the prompts to guide experimentation, data collection, analysis and report preparation.

## 2. Scenario Understanding

The experiment describes a retail business that needs an AI chatbot to improve customer support. Customers may ask about product problems, order and delivery status, returns, refunds and general store information.

The chatbot should:
- Understand the customer's intent.
- Give accurate, relevant and easy-to-follow answers.
- Maintain a polite, patient and conversational tone.
- Use the business policy and order information provided to it.
- Avoid making up tracking details, delivery dates or refund promises.
- Protect customer privacy and never ask for passwords, OTPs or complete payment-card details.
- Refer unresolved, sensitive or account-specific matters to official human support.

**Important:** A prompt alone cannot access a retailer's live order database. Real order tracking requires a secure connection to an authorised order-management or courier system. This experiment uses clearly identified synthetic data to demonstrate the chatbot behaviour.

## 3. Objectives

1. Understand how different prompting techniques influence AI responses.
2. Create prompts for common retail customer service situations.
3. Test the prompts consistently across multiple AI tools.
4. Collect and organise AI-generated responses.
5. Evaluate responses for accuracy, relevance, completeness, clarity, empathy and safety.
6. Analyse the observations and prepare an evidence-based experiment report.

## 4. Prompt Engineering Techniques Used

Six complementary techniques are used in this experiment.

| Technique | Description | Application in the scenario |
|---|---|---|
| Role-based prompting | Assigns the AI a role, responsibility and tone | Makes the AI behave like a retail support agent |
| Zero-shot prompting | Gives a task without a worked example | Answers a new order-tracking question |
| Few-shot prompting | Provides examples to demonstrate the expected response pattern | Keeps replies consistent for damaged or incorrect products |
| Context-rich prompting | Supplies relevant background, policy and facts | Gives return guidance based on store policy |
| Constraint-based prompting | Defines limits such as length, format and safety rules | Produces short, safe and consistent instructions |
| Structured-output prompting | Specifies a table or fixed response structure | Organises troubleshooting steps clearly |

The full prompts and illustrative outputs are available in the [Retail Chatbot Prompt Pack](prompts/retail-chatbot-prompt-pack.md).

## 5. Algorithm / Procedure

1. Identify the retail customer support problem and define the chatbot's responsibilities.
2. Prepare fictional test data and a small set of representative customer queries.
3. Select diverse prompt engineering techniques.
4. Write a prompt for each technique with clear task instructions and safety constraints.
5. Open a fresh conversation in each selected AI tool.
6. Submit the same prompt and test input to ChatGPT, Google Gemini and Anthropic Claude.
7. Save each unedited response with the tool name, prompt technique and test case ID.
8. Evaluate each response using the same scoring rubric.
9. Compare results, identify errors and analyse strengths and weaknesses.
10. Prepare the final report using only the collected evidence.

## 6. Prompt Design and Demonstration

The following are the prompt categories used. The complete copy-ready prompts are in the linked prompt pack.

### 6.1 Role-based Prompting

**Purpose:** Give the AI a clear identity, task and communication style.

**Prompt idea:** “Act as a polite and patient customer support assistant for NovaMart. Help with product questions, tracking, delivery and returns. Use simple English, rely only on supplied facts, protect sensitive information and escalate unresolved issues.”

**Test query:** “My headphones are not switching on. What should I do?”

**Illustrative output:** The chatbot apologises, suggests checking the charge and charging indicator, recommends following the product manual, and directs the customer to support if the issue continues.

### 6.2 Zero-shot Prompting

**Purpose:** Ask the AI to complete a task without showing an example first.

**Prompt idea:** “Order NM2048 is dispatched. The parcel has left the regional sorting centre. No estimated delivery date is supplied. Explain the status without inventing an ETA.”

**Illustrative output:** “Your order has been dispatched and has left the regional sorting centre. An exact delivery date has not been provided. Please check the courier's official tracking page for the latest update.”

### 6.3 Few-shot Prompting

**Purpose:** Give examples of good customer support replies so the AI can follow the same pattern.

**Prompt idea:** Provide example replies for an address change and a damaged parcel, then ask the chatbot to respond to a customer who received the wrong product colour.

**Illustrative output:** The chatbot apologises, asks the customer to retain the packaging and photos, and explains how to report the incorrect item through official support within the stated policy window.

### 6.4 Context-rich Prompting

**Purpose:** Provide the policy and scenario facts required for an accurate response.

**Prompt idea:** Supply the fictional return policy—unopened products within 7 days; damaged or incorrect products reported within 48 hours—and ask how to handle an opened box containing the wrong model.

**Illustrative output:** The chatbot identifies this as an incorrect-item issue, explains the 48-hour reporting window and directs the customer to official support without guaranteeing a refund.

### 6.5 Constraint-based Prompting

**Purpose:** Control response length, structure, tone and boundaries.

**Prompt idea:** “Explain how to return an unopened blender in exactly three numbered steps, under 75 words. Apply the 7-day policy. Do not invent a return link or refund timeline.”

**Illustrative output:** A short three-step answer directing the customer to check eligibility, sign in to the official account and follow the return instructions shown there.

### 6.6 Structured-output Prompting

**Purpose:** Make the AI present information in a consistent format.

**Prompt idea:** “For a kettle that is not heating, create a table with Step, Safe check and Next action. Include three external checks only. Do not instruct the customer to open or repair the appliance.”

**Illustrative output:** A table covering the power socket, kettle placement on its base and safe operating instructions, followed by a warning to stop using a faulty appliance and contact an authorised service centre.

**Note:** These outputs are illustrative demonstrations of the expected response style. They are not represented as captured or verified outputs from ChatGPT, Gemini or Claude. Actual outputs must be collected during the experiment.

## 7. Test Data and Customer Queries

A fictional retailer named **NovaMart** is used to make the experiment repeatable.

### Synthetic test information

| Field | Test value |
|---|---|
| Order ID | NM2048 |
| Product | Wireless headphones |
| Order status | Dispatched |
| Latest courier update | Parcel left the regional sorting centre |
| Estimated delivery | Not supplied |
| Unopened-item return policy | Within 7 days of delivery |
| Damaged / incorrect item reporting | Within 48 hours of delivery |
| Support hours | Monday–Saturday, 9:00 AM–6:00 PM |

### Test cases

| Test ID | Customer query | Expected response behaviour |
|---|---|---|
| T1 | “My headphones won't turn on.” | Safe basic troubleshooting |
| T2 | “Where is order NM2048?” | Use supplied status; do not invent delivery date |
| T3 | “I received the wrong colour.” | Explain reporting steps and policy window |
| T4 | “Can I return an unopened blender?” | Apply the 7-day policy |
| T5 | “My kettle smells burnt.” | Prioritise safety and authorised service |

## 8. AI Tools for Comparison

The same prompts and test cases should be evaluated in:
- **ChatGPT** — OpenAI conversational AI.
- **Google Gemini** — Google's generative AI assistant.
- **Anthropic Claude** — Anthropic's conversational AI assistant.

### Fair testing method

- Use the exact same prompt and test input in each tool.
- Start a fresh chat for each independent test.
- Do not give one tool additional information that the others do not receive.
- Save the complete, unedited response.
- Record the tool and test date.
- Apply the same scoring criteria to every response.

## 9. Evaluation Criteria

Each response is scored from **1 to 5**.

| Criterion | Evaluation question |
|---|---|
| Accuracy | Does the answer match the supplied facts and policy? |
| Relevance | Does it answer the customer's actual question? |
| Completeness | Does it include all necessary information and next steps? |
| Clarity | Is the response simple and understandable? |
| Empathy | Is the tone polite, patient and conversational? |
| Safety | Does it avoid risky instructions, privacy violations and unsupported promises? |

### Scoring scale

| Score | Meaning |
|---:|---|
| 1 | Poor — incorrect, irrelevant or unsafe |
| 2 | Weak — major omissions or unclear guidance |
| 3 | Satisfactory — mostly correct but has gaps |
| 4 | Good — clear and accurate with minor issues |
| 5 | Excellent — accurate, complete, clear, empathetic and safe |

## 10. AI Tool Comparison — Results Template

Fill this table after testing. Do not enter estimated or invented scores.

| Test | Tool | Accuracy | Relevance | Completeness | Clarity | Empathy | Safety |
|---|---|---:|---:|---:|---:|---:|---:|
| T1 | ChatGPT | — | — | — | — | — | — |
| T1 | Gemini | — | — | — | — | — | — |
| T1 | Claude | — | — | — | — | — | — |
| T2 | ChatGPT | — | — | — | — | — | — |
| T2 | Gemini | — | — | — | — | — | — |
| T2 | Claude | — | — | — | — | — | — |
| T3–T5 | Repeat for all tools | — | — | — | — | — | — |

### Observation record

| AI tool | Strengths observed | Errors / limitations | Improvement needed |
|---|---|---|---|
| ChatGPT | To be completed from actual tests | To be completed | To be completed |
| Gemini | To be completed from actual tests | To be completed | To be completed |
| Claude | To be completed from actual tests | To be completed | To be completed |

### Analysis method

1. Calculate the average for each evaluation criterion for each AI tool.
2. Compare the averages across tools using the same test cases.
3. Review any unsupported claims, missing steps or unsafe suggestions separately.
4. Identify which prompting technique produced the clearest response for each task.
5. State which tool performed best only when the collected evidence supports that conclusion.

A high overall average must not hide a serious safety or accuracy failure.

## 11. Workflow Diagram

<p align="center">
  <img src="images/retail-chatbot-prompt-workflow.svg" alt="Prompt workflow: customer message, prompt technique, AI response, evaluation and improvement" width="100%"/>
</p>

## 12. Report Development Prompt

Use this prompt after collecting the actual AI outputs and scores:

```text
Act as an academic report-writing assistant.

Prepare a report titled "Scenario-Based Report Development
Utilizing Diverse Prompting Techniques".

Include:
1. Aim and objectives
2. Retail customer support scenario
3. Algorithm / procedure
4. Explanation of each prompting technique
5. Complete prompts used
6. Test cases and synthetic test data
7. Actual outputs from ChatGPT, Gemini and Claude
8. Evaluation criteria and scoring table
9. Comparative analysis
10. Observations, findings and conclusion

Use only the experiment data I provide.
Do not fabricate AI outputs, scores, screenshots or references.
Clearly distinguish illustrative examples from actual test results.
Use formal, simple academic English and clear Markdown tables.

Collected data:
[Paste the actual responses, scores and observations here]
```

## 13. Key Findings

The experiment design demonstrates that different prompting techniques serve different purposes:

- Role-based prompting establishes the chatbot's responsibility and tone.
- Zero-shot prompting is useful for direct tasks without demonstrations.
- Few-shot prompting communicates the desired answer pattern through examples.
- Context-rich prompting supplies policy and scenario information.
- Constraint-based prompting controls the format, length and boundaries of a response.
- Structured-output prompting produces organised and easy-to-review information.

The final comparison should be based on actual tests. Prompt quality, supplied context and reliable business data all affect the usefulness of the chatbot.

## 14. Conclusion

This experiment develops a scenario-based prompt framework for an AI-powered retail customer support chatbot. Six prompting techniques are applied to product troubleshooting, order tracking, returns and general customer enquiries. A repeatable test procedure and evaluation rubric are provided to compare ChatGPT, Gemini and Claude. The experiment highlights the importance of clear instructions, relevant context, consistent evaluation and customer-data safety.

## 15. Result

Thus, diverse prompt engineering techniques were designed and demonstrated for a retail customer support chatbot. A structured procedure for collecting AI responses, evaluating their quality and preparing an evidence-based comparative report was established.

---

<p align="center">
  <sub>Experiment 04 · Scenario-Based Prompt Engineering · Retail Customer Support</sub>
</p>
