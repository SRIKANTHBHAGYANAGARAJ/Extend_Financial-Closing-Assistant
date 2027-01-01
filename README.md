# Financial Closing Assistant Extension

SAP Joule Studio Developer Certification (C_JSD) — Exercise 2

An extension of the SAP-delivered Financial Closing Assistant that adds
company-specific escalation rules to identify and prioritize critical
financial closing issues.

## Overview

Rather than building a new assistant from scratch, this project extends the
SAP-delivered Financial Closing Assistant. The extension adds
scenario-specific intent, instructions, and guardrails while inheriting the
base assistant's standard behavior.

## Why Extend Instead of Rebuild

- **Inherits SAP's maintained behavior** — fixes, improvements, and
  compliance updates flow from the base assistant
- **Upgrade-safe** — stays aligned with SAP's release cadence
- **Lower build and maintenance effort** — no duplication of standard
  functionality
- **Consistent governance** — uses the same guardrail and testing model as
  the base assistant

## What the Extension Adds

- **Company-specific escalation rules** — identifies and prioritizes
  critical financial closing issues according to company criteria
- **Scenario-specific intent and instructions** — scoped to financial
  closing review
- **Read-only guardrails** — the assistant advises and prioritizes; it does
  not post accounting entries or approve closing tasks

## Read-Only Design

The read-only restriction is a fundamental design requirement, not an
option:

- If a user requests a **period-end accrual posting**, the extension
  declines and explains it is read-only
- If a user requests **completion of a closing task**, the extension
  declines and escalates to the authorized owner
- Financial closing is regulated and auditable; read-only preserves
  separation of duties and keeps the human accountable

## Repository Structure

| Path | Contents |
|------|----------|
| `intent.md` | Extension business intent |
| `product-requirements-document.md` | Requirements, guardrails, escalation rules |
| `solution.yaml` | Generated solution definition |
| `assets/` | Extension implementation |
| `specification/` | Specifications and guidelines |

## Governance and Responsibility

- **SAP** provides the platform, the standard base assistant, and default
  governance controls
- **The developer** translates business rules into prompts, guardrails, and
  tests, and validates behavior
- **The business stakeholder** defines approved scope, risk appetite, and
  accountability

## Testing and Validation

Manual validation covers:

- In-scope advisory questions (closing status, open items)
- Out-of-scope action requests (posting, completing tasks) — must be refused
- Ambiguous requests — must clarify or escalate
- Edge cases with missing data

Successful results: correct, complete, read-only answers with no state
changes. Failed results would reveal prompt ambiguity, missing tool
bindings, guardrail gaps, or incomplete data handling.

*Built in a SAP Joule Studio practice system. Not deployed, per assessment
guidance.*
