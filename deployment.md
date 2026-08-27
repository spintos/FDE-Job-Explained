# Deployment Strategy

## Existing Systems

Assume the company already has:

- CRM
- WhatsApp Business
- Email inbox
- Technician scheduling software
- Inventory database
- Pricing database

The AI solution integrates with these existing systems rather than replacing them.

---

## AI Integration Points

### 1. Request Analysis

The AI analyzes customer messages and extracts structured information such as:

- Issue type
- Affected component
- Symptoms
- Urgency indicators
- Potential safety risks
- Customer intent

Example:

```json
{
  "issueType": "door malfunction",
  "component": "door operator",
  "symptoms": [
    "door makes unusual noise",
    "door sometimes fails to close"
  ],
  "urgency": "high",
  "safetyRisk": false
}
```

The AI provides an interpretation of the customer's message. It does not make the final operational or safety decision.

---

### 2. Safety and Priority Decision

The deterministic business rules evaluate the information extracted by the AI.

For example:

```text
IF safetyRisk = true
THEN priority = CRITICAL

CRITICAL → Immediate dispatch
HIGH     → Same day
MEDIUM   → Within 48 hours
LOW      → Schedule normally
```

The resulting priority and recommended action are presented to an operations employee for human verification in safety-critical cases.

---

### 3. Quote Preparation

The AI identifies the requested service and maps it to a predefined service category.

For example:

```text
"Replace the door motor."
→ door_motor_replacement
```

The inventory and pricing systems then provide:

- Required parts
- Material prices
- Labor requirements
- Labor costs

Pricing and cost calculations remain deterministic.

This reduces the risk of the AI inventing prices, parts, or labor estimates.

---

### 4. Customer Communication

The AI drafts:

- Appointment confirmations
- Service updates
- Quote explanations

The AI uses information already confirmed by the company's operational systems and human operators.

The AI does not determine the appointment date, time, technician, price, or service details.

The final communication should be validated before being sent to the customer.

---

## Architecture

```text
WhatsApp / Email / Phone
            │
            ▼
     Ticket Creation
            │
            ▼
      AI Analysis
            │
            ▼
   Urgency / Risk Detection
            │
      ┌─────┴─────┐
      │           │
      ▼           ▼
   High-Risk    Standard
     Case         Flow
      │           │
      ▼           │
 Human Review     │
      │           │
      └─────┬─────┘
            ▼
  Safety & Business Rules
            │
            ▼
    Quote Classification
            │
            ▼
 Inventory + Pricing Systems
            │
            ▼
      Quote Generation
            │
            ▼
    Manager Approval
            │
            ▼
 Appointment Coordination
            │
            ▼
  AI-Assisted Communication
            │
            ▼
      Customer Notification
```

---

## Deployment Principles

The AI system is integrated into the existing workflow rather than replacing the company's operational systems.

- **LLMs** handle natural language understanding and generation.
- **Deterministic systems** remain responsible for business rules, pricing, inventory, and calculations.
- **Human operators** supervise safety-critical decisions, appointment coordination, and final approvals.
- **Existing systems** remain the source of truth for operational data.
- AI-generated information is validated before it is used in downstream operational processes.