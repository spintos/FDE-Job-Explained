# AI Deployment Strategy for Elevator Maintenance Services

## Overview

This project demonstrates how a Forward Deployed Engineer (FDE) would analyze and redesign the workflow of an elevator maintenance company.

The company provides:

- Elevator repairs
- Door replacements
- Button panel replacements
- Lighting repairs
- Mirror installation
- Brake repairs
- Lubrication and preventive maintenance
- Automation board and chip replacements

Customers contact the company through:

- Phone calls
- WhatsApp
- Email

The goal is to determine where AI should be used, where deterministic software is sufficient, and where human review remains necessary.

## Workflow

The workflow analyzed in this project covers the process from the initial customer request to service completion:

1. Receive customer request
2. Capture and structure the request
3. Identify the type of service required
4. Determine required parts and technician skills
5. Schedule the service
6. Dispatch the technician
7. Perform the maintenance or repair
8. Generate the service report
9. Notify the customer
10. Process billing

Each step is evaluated to determine whether it should use deterministic software, LLM-based judgment, or human review.

The complete workflow mapping is documented in [workflow.md](workflow.md).

## AI Strategy

AI is used primarily for tasks that require interpretation of unstructured information, such as customer messages and technician reports.

Deterministic software is used for rule-based operations such as scheduling, pricing, validation, database updates, and billing.

Human-in-the-loop is retained for decisions where ambiguity, safety, or operational risk requires human judgment.

## FDE Lifecycle

The project follows the FDE lifecycle:

1. **Audit** — Analyze the existing workflow and identify where intelligence is required.
2. **Evals** — Define evaluations to measure the accuracy and reliability of AI-powered steps.
3. **Deployment** — Integrate AI into the existing workflow while keeping deterministic systems and human review where appropriate.
4. **Monitor and Improve** — Monitor production performance, identify failures, and continuously improve the system.

## System Integration

The proposed solution integrates with the company's existing operational systems, including:

- CRM / customer management
- WhatsApp, email, and phone channels
- Technician management
- Scheduling
- Inventory and parts management
- Billing

AI is introduced as a component within the existing workflow rather than replacing the entire system.