# Workflow Mapping

## Overview

This workflow maps the process from receiving a customer request to scheduling and communicating the proposed service.

Each step is classified as:

- **Deterministic** — Rule-based logic, database operations, calculations, or system actions.
- **LLM Judgment** — Tasks that require interpretation of natural language or generation of customer-facing text.
- **Human-in-the-loop** — Decisions that require human validation, especially for safety-critical or high-risk situations.

---

## Step 1: Receive Customer Request

**Channels:**

- WhatsApp
- Email
- Phone

**Type:**  
✅ Deterministic

**Reason:**  
Messages are simply collected and stored.

---

## Step 2: Create Service Ticket

The system generates a unique ticket for the customer request.

**Example:**

```text
Ticket: INC-2026-000145
```

**Type:**  
✅ Deterministic

**Reason:**  
Ticket creation and ID generation are rule-based system operations.

---

## Step 3: Extract Problem Description

The AI analyzes the customer's message and extracts structured information.

**Input:**

```text
"The elevator is making a loud noise and stops suddenly."
```

**Output:**

```json
{
  "issue": "mechanical malfunction",
  "equipment": "elevator",
  "symptom": "sudden stop and noise"
}
```

**Type:**  
🤖 LLM Judgment

**Reason:**  
Customers describe problems using natural language, which can be ambiguous and vary significantly between requests. The LLM converts this unstructured description into structured information.

---

## Step 4: Determine Urgency

The AI analyzes the customer's description and identifies potential urgency and safety indicators.

**Possible urgency levels:**

- Critical
- High
- Medium
- Low

**Examples:**

```text
"People are trapped inside the elevator."
→ Critical

"The elevator makes an unusual noise but is still operating."
→ High

"The lobby mirror is scratched."
→ Low
```

**Type:**  
🤖 LLM Judgment

**Reason:**  
Customers describe problems using natural language, and determining urgency requires contextual understanding.

The LLM identifies urgency and potential safety indicators, but it does not make the final operational decision.

**Example output:**

```json
{
  "urgency": "critical",
  "safety_risk": true,
  "reason": "People are trapped inside the elevator."
}
```

---

## Step 5: Apply Safety and Business Rules

The system applies predefined company policies to the information extracted by the LLM.

**Example rules:**

```text
IF safety_risk = true
THEN priority = CRITICAL

CRITICAL → Immediate dispatch
HIGH     → Same day
MEDIUM   → Within 48 hours
LOW      → Schedule normally
```

**Type:**  
👤 Human-in-the-loop + Deterministic

**Reason:**  
Safety and operational policies should be implemented as explicit, predictable, and testable business rules rather than relying on LLM behavior.

The deterministic system makes the final priority decision based on the company's predefined policies.

**Example:**
```text
LLM output:
safety_risk = true

Deterministic rule:
safety_risk = true → CRITICAL

Final result:
Priority = CRITICAL
Action = Immediate dispatch
```

---

## Step 6: Human Review for High-Risk Cases

High-risk or ambiguous requests are reviewed by a qualified human.

**Examples:**

- People trapped inside an elevator
- Brake failure
- Automation controller failure
- Conflicting or incomplete information

**Type:**  
👤 Human-in-the-loop

**Reason:**  
Safety-related decisions and ambiguous cases require human supervision. The LLM can assist with interpretation, but it should not be the final authority for safety-critical decisions.

---

## Step 7: Quote Request Classification

The AI identifies the type of service requested by the customer and maps it to a predefined service category.

**Examples:**

```text
"Replace the cabin mirror."
→ cabin_mirror_replacement

```text
"Replace the door motor."
→ door_motor_replacement

```text
"Install new LED lighting."
→ lighting_installation
```

**Type:**  
🤖 LLM Judgment

**Reason:**  
Customers may describe the requested work in different ways and using natural language. The LLM interprets the request and maps it to a predefined service category.

The LLM only identifies the requested service. It does not determine the required parts, prices, labor hours, or final quote.

**Output:**

```json
{
  "service": "door_motor_replacement"
}
```

---

## Step 8: Cost Estimation

The system retrieves material prices and labor costs from the company's existing databases.

**Example:**

```text
Service: door_motor_replacement

Parts database:
- Door Motor X: $700

Labor database:
- Estimated labor: 4 hours
- Labor rate: $62.50/hour

Total: $950
```

**Type:**  
✅ Deterministic

**Reason:**  
Prices, labor rates, and calculations come from predefined business data and deterministic formulas.

---

## Step 9: Draft Quote Generation

The LLM generates a customer-facing quote using the structured service, parts, labor, and pricing information provided by the deterministic cost-estimation system.

**Example:**

```text
Door motor replacement

Materials:
- Motor unit

Labor:
- 4 hours

Estimated total:
$950
```

**Type:**  
🤖 LLM Judgment

**Reason:**  
The LLM is useful for generating natural language and presenting structured information in a clear customer-facing format.

The LLM does not determine the price. All prices and calculations come from the deterministic cost-estimation system.

---

## Step 10: Manager Approval

A manager reviews the quote before it is sent to the customer.

**Type:**  
👤 Human-in-the-loop

**Reason:**  
Final verification is required before sending a quote, particularly for expensive, unusual, or complex work.

---

## Step 11: Appointment Coordination

The operations team contacts the customer by phone to coordinate the service visit.

**Information discussed:**

- Preferred date
- Preferred time
- Building access requirements
- Availability of maintenance personnel
- Emergency constraints

**Type:**  
👤 Human-in-the-loop

**Reason:**  
Scheduling depends on real-world constraints that may not be available in the company's systems and often require direct communication with the customer and building administration.
The final appointment is confirmed by a human operator.

**Examples:**

```text
Customer is only available after 5 PM.
Building administration only allows maintenance
between 9 AM and 12 PM.
```

---

## Step 12: AI-Assisted Communication

After the appointment has been confirmed by the operations team, the AI drafts customer-facing communications using the confirmed appointment and service information.

**Type:**  
🤖 LLM Judgment

**Reason:**  
Natural language generation is valuable for producing clear, professional, and consistent customer communications.

The LLM does not determine the appointment date, time, technician, or service. These values are provided by the existing operational systems and the human operator.

The final communication should be validated before being sent to the customer.

**Examples:**

```text
Your elevator service has been scheduled for
Friday, September 18th at 10:00 AM.
Our technician will replace the door operator
and perform a safety inspection.
```


---

# Deterministic vs. Non-Deterministic Classification

| Workflow Step | Classification |
|---|---|
| Receive Customer Request | Deterministic |
| Create Service Ticket | Deterministic |
| Problem Extraction | LLM |
| Urgency Analysis | LLM |
| Safety and Business Rules | Human + Deterministic |
| High-Risk Review | Human |
| Quote Request Classification | LLM |
| Cost Estimation | Deterministic |
| Quote Generation | LLM |
| Manager Approval | Human |
| Appointment Coordination | Human |
| AI-Assisted Communication | LLM |

---

# AI Audit and Evaluation

Before deploying the AI-powered steps, the system should be evaluated using representative historical or synthetic customer requests.

## Evaluation Metrics

For the problem extraction and classification steps:

- Classification accuracy
- Structured output validity
- Urgency classification accuracy
- Safety-risk detection accuracy
- Human override rate

For quote and customer communication:

- Factual accuracy
- Hallucination rate
- Required-field preservation
- Human approval/rejection rate

## Production Monitoring

After deployment, the same metrics should be monitored continuously.

Examples of signals that should trigger investigation include:

- Increase in human overrides
- Increase in invalid LLM outputs
- Incorrect urgency classifications
- Hallucinated prices or scheduling information
- Increased customer complaints

The evaluation results should be used to improve prompts, rules, models, or workflow boundaries rather than automatically expanding AI usage.
