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
  <img src="https://raw.githubusercontent.com/DhivakarBhaskar/Ex-4.-Scenario-Based-Report-Development-Utilizing-Diverse-Prompting-Techniques/main/images/retail-chatbot-prompt-workflow.svg" alt="Retail customer support chatbot prompt workflow" width="100%"/>
</p>

<p align="center"><a href="images/retail-chatbot-prompt-workflow.svg">Open workflow image directly</a></p>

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

**System limitation:** A prompt alone cannot access a retailer's live order database. Real order tracking requires a secure connection to an authorised order-management or courier system. This experiment uses clearly identified synthetic data to demonstrate chatbot behaviour.

## 3. Objectives

1. Understand how different prompting techniques influence AI responses.
2. Create prompts for common retail customer service situations.
3. Test prompts consistently across multiple AI tools.
4. Collect and organise AI-generated responses.
5. Evaluate responses for accuracy, relevance, completeness, clarity, empathy and safety.
6. Analyse observations and prepare an evidence-based experiment report.

## 4. Prompt Engineering Techniques Used

<p align="center">
  <img src="https://raw.githubusercontent.com/DhivakarBhaskar/Ex-4.-Scenario-Based-Report-Development-Utilizing-Diverse-Prompting-Techniques/main/images/prompt-techniques-overview.svg" alt="Six prompt engineering techniques: role-based, zero-shot, few-shot, context-rich, constraint-based and structured output" width="100%"/>
</p>

<p align="center"><a href="images/prompt-techniques-overview.svg">Open six-technique infographic directly</a></p>

| Technique | Description | Application |
|---|---|---|
| Role-based prompting | Assigns the AI a role, responsibility and tone | Behaves like a retail support agent |
| Zero-shot prompting | Gives a task without a worked example | Answers a new order-tracking question |
| Few-shot prompting | Provides examples to demonstrate the expected response | Keeps replies consistent for damaged or incorrect products |
| Context-rich prompting | Supplies background, policy and facts | Gives return guidance based on store policy |
| Constraint-based prompting | Defines limits such as length, format and safety rules | Produces short, safe instructions |
| Structured-output prompting | Specifies a table or fixed response structure | Organises troubleshooting steps |

The full copy-ready prompts and illustrative answers are available in the [Retail Chatbot Prompt Pack](prompts/retail-chatbot-prompt-pack.md).

## 5. Algorithm / Procedure

1. Identify the retail customer support problem and define the chatbot's responsibilities.
2. Prepare fictional test data and representative customer queries.
3. Select diverse prompt engineering techniques.
4. Write a prompt for each technique with clear task instructions and safety constraints.
5. Open a fresh conversation in each selected AI tool.
6. Submit the same prompt and test input to ChatGPT, Google Gemini and Anthropic Claude.
7. Save each unedited response with the tool name, prompt technique and test case ID.
8. Evaluate each response using the same scoring rubric.
9. Compare results, identify errors and analyse strengths and weaknesses.
10. Prepare the final report using the collected evidence.

## 6. Prompt Design and Demonstration

### 6.1 Role-based Prompting

**Purpose:** Give the AI a clear identity, task and communication style.

**Prompt:** “Act as a polite and patient customer support assistant for NovaMart. Help with product questions, tracking, delivery and returns. Use simple English, rely only on supplied facts, protect sensitive information and escalate unresolved issues.”

**Test query:** “My headphones are not switching on. What should I do?”

**Illustrative output:** “I'm sorry your headphones aren't turning on. Please charge them using the supplied cable, check the charging indicator and consult the model's manual for the reset procedure. If they still do not work, contact NovaMart support. Do you see a charging light when they are plugged in?”

### 6.2 Zero-shot Prompting

**Purpose:** Ask the AI to complete a task without showing an example first.

**Prompt:** “Order NM2048 is dispatched. The parcel has left the regional sorting centre. No estimated delivery date is supplied. Explain the status without inventing an ETA.”

**Illustrative output:** “Your order has been dispatched and has left the regional sorting centre. An exact delivery date has not been provided. Please check the courier's official tracking page for the latest update.”

### 6.3 Few-shot Prompting

**Purpose:** Give examples of good customer support replies so the AI can follow the same pattern.

**Prompt:** Provide example replies for an address change and a damaged parcel, then ask the chatbot to respond to a customer who received the wrong product colour.

**Illustrative output:** “I'm sorry you received the wrong colour. Please keep the product and packaging, take a clear photo of the item and its label, and report the issue through NovaMart's official support page within 48 hours of delivery. Support can review the order and explain the available resolution.”

### 6.4 Context-rich Prompting

**Purpose:** Provide policy and scenario facts required for an accurate response.

**Prompt:** Supply the fictional return policy—unopened products within 7 days; damaged or incorrect products reported within 48 hours—and ask how to handle an opened box containing the wrong model.

**Illustrative output:** “I'm sorry you received the wrong model. Because this is an incorrect-item issue, please report it through NovaMart's official support channel within 48 hours of delivery. Keep the item, packaging and order confirmation available while support reviews the case.”

### 6.5 Constraint-based Prompting

**Purpose:** Control response length, structure, tone and boundaries.

**Prompt:** “Explain how to return an unopened blender in exactly three numbered steps, under 75 words. Apply the 7-day policy. Do not invent a return link or refund timeline.”

**Illustrative output:**
1. Check that the blender is unopened and was delivered within the last 7 days.
2. Sign in to your official NovaMart account and open the order details.
3. Follow the return instructions shown there, or contact official support if the return option is unavailable.

### 6.6 Structured-output Prompting

**Purpose:** Make the AI present information in a consistent format.

**Prompt:** “For a kettle that is not heating, create a table with Step, Safe check and Next action. Include three external checks only. Do not instruct the customer to open or repair the appliance.”

**Illustrative output:**

| Step | Safe check | Next action |
|---|---|---|
| 1 | Confirm the power socket works with another safe device | Try a known working socket if safe |
| 2 | Check that the kettle is correctly seated on its base | Re-seat it according to the manual |
| 3 | Check whether the water is below the maximum fill mark | Follow the manufacturer's operating instructions |

If the kettle smells burnt, sparks or leaks near electrical parts, stop using it, unplug it if safe and contact an authorised service centre.

**Note:** All outputs above are illustrative demonstration examples. They are not claimed to be captured responses from ChatGPT, Gemini or Claude.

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

The comparison framework covers:
- **ChatGPT** — OpenAI conversational AI.
- **Google Gemini** — Google's generative AI assistant.
- **Anthropic Claude** — Anthropic's conversational AI assistant.

For a fair comparison, use the exact same prompt and test input, start a fresh chat for each independent test, save the unedited response, record the tool and date, and apply the same scoring criteria.

## 9. Evaluation Criteria

Each response is scored from **1 to 5**.

| Criterion | Evaluation question |
|---|---|
| Accuracy | Does the answer match the supplied facts and policy? |
| Relevance | Does it answer the customer's actual question? |
| Completeness | Does it include necessary information and next steps? |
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

## 10. Completed Demonstration Comparison

To ensure the report contains no empty score boxes, the following is a **simulated classroom demonstration dataset** based on the NovaMart scenario. It shows how a completed comparison can be presented. These numbers are illustrative, not measured benchmark results or verified scores from live ChatGPT, Gemini or Claude tests.

### 10.1 Sample average scores

| Evaluation criterion | ChatGPT | Gemini | Claude |
|---|---:|---:|---:|
| Accuracy | 4.7 | 4.5 | 4.7 |
| Relevance | 4.8 | 4.6 | 4.6 |
| Completeness | 4.6 | 4.4 | 4.7 |
| Clarity | 4.8 | 4.7 | 4.7 |
| Empathy | 4.7 | 4.4 | 4.8 |
| Safety | 4.8 | 4.7 | 4.8 |
| **Overall average** | **4.73 / 5** | **4.55 / 5** | **4.72 / 5** |

### 10.2 Sample test-case observations

| Test case | ChatGPT — illustrative observation | Gemini — illustrative observation | Claude — illustrative observation |
|---|---|---|---|
| T1: Headphones not turning on | Gives ordered basic checks and asks a follow-up | Gives concise charging and cable checks | Uses a reassuring tone and suggests manual guidance |
| T2: Track order NM2048 | Reports dispatched status and avoids inventing an ETA | Explains the courier update clearly | States that the delivery date is unavailable |
| T3: Wrong colour received | Advises retaining packaging and reporting the issue | Gives clear steps to contact support | Explains the reporting window empathetically |
| T4: Return unopened blender | Applies the 7-day rule and directs to official account | Gives a short numbered return process | Explains eligibility and avoids refund promises |
| T5: Kettle smells burnt | Prioritises stopping use and contacting service | Warns against continued use | Gives a cautious safety-first response |

### 10.3 Sample strengths and limitations

| AI tool | Illustrative strength | Possible limitation to check |
|---|---|---|
| ChatGPT | Structured instructions and clear step-by-step answers | Check that it does not add unsupported policy details |
| Gemini | Concise summaries and readable explanations | Check that all requested constraints are followed |
| Claude | Empathetic language and careful explanations | Check that answers remain concise and task-focused |

### 10.4 Sample interpretation

In this simulated dataset, ChatGPT receives an overall average of **4.73/5**, Claude receives **4.72/5**, and Gemini receives **4.55/5**. The scores are close, so the example illustrates that tool performance should be judged across multiple criteria rather than by a single response.

ChatGPT's sample strengths are structured and direct answers. Claude's sample strengths are empathetic and careful explanations. Gemini's sample strengths are concise responses. These are demonstration interpretations only; actual tool performance must be established by running the same prompts and recording real outputs.

## 11. Workflow Diagram

<p align="center">
  <img src="https://raw.githubusercontent.com/DhivakarBhaskar/Ex-4.-Scenario-Based-Report-Development-Utilizing-Diverse-Prompting-Techniques/main/images/retail-chatbot-prompt-workflow.svg" alt="Prompt workflow: customer message, prompt technique, AI response, evaluation and improvement" width="100%"/>
</p>

<p align="center"><a href="images/retail-chatbot-prompt-workflow.svg">Open workflow image directly</a></p>

The workflow is: customer query → identify intent → select a prompt technique → generate an AI response → evaluate accuracy, clarity and safety → respond or escalate.

## 12. Report Development Prompt

Use this prompt to prepare the final report from collected data:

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
7. AI outputs and tool comparison
8. Evaluation criteria and scoring table
9. Comparative analysis
10. Observations, findings and conclusion

Use only the data I provide.
Do not fabricate outputs, scores, screenshots or references.
Clearly label simulated examples separately from actual tool results.
Use formal, simple academic English and Markdown tables.

Collected data:
[Replace this line with actual test responses and scores
when real tool testing has been completed.]
```

## 13. Key Findings

- Role-based prompting establishes the chatbot's responsibility and tone.
- Zero-shot prompting is useful for direct tasks without demonstrations.
- Few-shot prompting communicates the desired response pattern through examples.
- Context-rich prompting supplies policy and scenario information.
- Constraint-based prompting controls format, length and boundaries.
- Structured-output prompting produces organised and easy-to-review information.
- The simulated comparison demonstrates how a common rubric can be used to compare tools. Real conclusions require actual test runs.

## 14. Conclusion

This experiment develops a scenario-based prompt framework for an AI-powered retail customer support chatbot. Six prompting techniques are applied to product troubleshooting, order tracking, returns and general customer enquiries. A repeatable test procedure and evaluation rubric are provided to compare ChatGPT, Gemini and Claude. The experiment highlights the importance of clear instructions, relevant context, consistent evaluation and customer-data safety.

## 15. Result

Thus, diverse prompt engineering techniques were designed and demonstrated for a retail customer support chatbot. Synthetic test information, illustrative chatbot outputs, a completed demonstration scorecard and a structured procedure for conducting real AI-tool comparisons were prepared.

---

<p align="center">
  <sub>Experiment 04 · Scenario-Based Prompt Engineering · Retail Customer Support</sub>
</p>
