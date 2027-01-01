# Specification: closing-escalation-extension

> **Guidelines**: Read [guidelines.md](../guidelines.md) and [guidelines-agent-extension.md](../guidelines-agent-extension.md) before executing ANY tasks below. Follow all constraints described there throughout execution.

## Basic Setup

- [x] Read the project input (`product-requirements-document.md`, `intent.md`)
- [x] Confirm the base agent to extend:
  - ordId: `sap.agtcloass:agent:financial-closing-assistant:v1`
  - version: `1.0.0`

## Feature Flag Constraints

- [x] Confirm feature flags (already checked: `enable_agent_extension_mcp_server = false`, `enable_agent_extension_n8n_hooks = false`)
  - No MCP tools section in `extension.yaml`
  - No hooks section in `extension.yaml`
  - Extension scope: instruction only

## Extension Instruction Requirements

- [ ] Define the extension instruction that encodes the three Stonebridge escalation rules:

  **Rule 1 — Critical – Immediate Action Required**
  - Identify closing documents with posting errors where the amount exceeds €100,000
  - Classify as: `Critical – Immediate Action Required`

  **Rule 2 — Urgent – Deadline Imminent**
  - Identify incomplete closing tasks with fewer than 4 hours remaining before the official period-end deadline
  - Classify as: `Urgent – Deadline Imminent`

  **Rule 3 — Flag – Schedule Risk**
  - Identify closing tasks that have passed their scheduled completion time AND are blocking at least one downstream dependency
  - Classify as: `Flag – Schedule Risk`

  **Output format:**
  - Produce a consolidated escalation summary ordered: Critical → Urgent → Flag
  - Each entry must include: task or document reference, escalation classification, escalation reason, recommended next steps
  - If multiple rules apply to the same item, list all applicable conditions for that item
  - If no items qualify, respond: "No escalation items found for this period."

  **Read-only constraint:**
  - The extension must not post documents, complete tasks, approve entries, or modify the closing schedule
  - All output is advisory only

- [x] Include the instruction in `extension.yaml` under `capabilityImplementations[0].instruction`

## Generate Extension Files

- [x] Invoke the `create-agent-extension` skill from `assets/closing-escalation-extension/` to generate `extension.yaml` and `asset.yaml`
- [x] Ensure `extension.yaml` contains:
  - `agent.ordId: sap.agtcloass:agent:financial-closing-assistant:v1`
  - `capabilityImplementations[0].capabilityId: default`
  - `capabilityImplementations[0].instruction` — the full escalation instruction text (no `tools`, no `hooks` sections)
- [x] Ensure `asset.yaml` contains:
  - `type: agent-extension`
  - `requires` entry with `kind: agent`, `ordId: sap.agtcloass:agent:financial-closing-assistant:v1`, `version: 1.0.0`

## Final Validation

- [x] `assets/closing-escalation-extension/extension.yaml` exists and is well-formed
- [x] `assets/closing-escalation-extension/asset.yaml` exists and references the base agent correctly
- [x] `solution.yaml` `assets:` list includes `./assets/closing-escalation-extension/asset.yaml`
- [x] No `tools` or `hooks` sections present in `extension.yaml` (flags are disabled)
- [x] Extension preserves the base agent's existing capabilities (instruction-only augmentation)
