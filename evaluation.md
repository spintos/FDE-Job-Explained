# Evaluation Strategy

## Audit Phase

### Current Process

Before AI adoption, the company handles requests manually:

- Operators read emails, WhatsApp messages, and call summaries.
- Requests are manually categorized.
- Urgency is determined by an operations employee.
- Quotes are manually prepared.
- Appointments are coordinated through phone calls with customers.
- Customer updates are written manually.

### Identified Pain Points

- Inconsistent request classification.
- Slow response times during peak workload.
- Time-consuming quote preparation.
- Delays in identifying emergency cases.
- Manual communication effort for routine updates.

---

## Evaluation Metrics

### 1. Issue Classification Accuracy

Measures how often the AI correctly identifies the service request type.

Formula:

```text
Correct classifications / Total classifications
```

Examples:

- Door malfunction
- Brake failure
- Lighting issue
- Button panel replacement
- Preventive maintenance

Target:

```text
> 95%
```

---

### 2. Urgency Detection Accuracy

Measures agreement between AI recommendations and experienced operations managers.

Formula:

```text
Matching priority assessments / Total requests
```

Priority levels:

- Critical
- High
- Medium
- Low

Target:

```text
> 90%
```

---

### 3. Emergency Detection Recall

Critical incidents must not be missed.

Examples:

- People trapped in elevator
- Elevator stopped between floors
- Brake system failure
- Door safety malfunction

Formula:

```text
Correctly detected emergencies /
Total actual emergencies
```

Target:

```text
> 98%
```

---

### 4. Quote Preparation Time

Measures the reduction in time required to prepare a quote draft.

Before AI:

```text
20 minutes average
```

After AI:

```text
5 minutes average
```

Goal:

```text
75% reduction
```

---

### 5. Human Review Rate

Measures how often requests require manual review due to low AI confidence.

Formula:

```text
Manually reviewed requests /
Total requests
```

Target:

```text
< 20%
```

---

### 6. Customer Response Time

Measures the time between receiving a request and sending the first response.

Before AI:

```text
2 hours average
```

Target:

```text
< 30 minutes average
```

---

### 7. Customer Satisfaction

Measured using post-service surveys.

Questions may include:

- Was the problem understood correctly?
- Was the response quick?
- Was the quote clear?
- Was the communication professional?

Target:

```text
> 4.5 / 5 average rating
```

---

## Deployment Evaluation Plan

### Phase 1: Shadow Mode

The AI analyzes requests but does not influence business operations.

Human operators continue working normally while AI predictions are recorded.

Objectives:

- Measure classification accuracy.
- Measure urgency detection accuracy.
- Identify failure cases.

---

### Phase 2: Assisted Operations

The AI provides:

- Issue classification suggestions
- Urgency recommendations
- Draft quotes
- Draft customer communications

Humans make all final decisions.

Objectives:

- Reduce administrative workload.
- Collect feedback from operators.
- Monitor confidence scores.

---

### Phase 3: Partial Automation

The AI automatically handles low-risk administrative tasks.

Examples:

- Ticket categorization
- Internal tagging
- Draft customer notifications

Human review remains mandatory for:

- Safety-critical incidents
- Emergency dispatch decisions
- Final quote approval
- Appointment coordination

---

## Success Criteria

The deployment will be considered successful if:

- Classification accuracy exceeds 95%.
- Emergency detection recall exceeds 98%.
- Quote preparation time decreases by at least 75%.
- Average customer response time falls below 30 minutes.
- Customer satisfaction remains above 4.5/5.
- No safety-critical incidents are incorrectly handled by AI.

---