# Financial Closing Escalation Extension — Stonebridge Equipment Group

Agent extension for the SAP Financial Closing Assistant to identify and prioritize critical period-end closing issues.

## Business challenge

Stonebridge Equipment Group's finance team manages a complex period-end closing process across multiple legal entities with hundreds of interdependent tasks. The current Financial Closing Assistant lacks company-specific rules to identify critical closing issues, prioritize time-sensitive tasks, and prevent delays affecting financial reporting deadlines. It currently takes up to two hours to identify and escalate critical closing issues, far exceeding the target of 15 minutes.

## Business Goals & Success Criteria

| Metric | Baseline | Target | Timeline | Process / Capability | Source |
|--------|----------|--------|----------|----------------------|--------|
| Time to identify and escalate critical closing issues | 2 hours | 15 minutes | Per period-end close | Financial Period-End Closing | user |

## Business Architecture (RBA)

### End-to-End Process

Finance — Record to Report (generic)

### Process Hierarchy

```
Finance (E2E)
└── Record to Report (generic)
    └── Perform accounting and financial close (BPS-413)
        └── Perform financial closing
        └── Perform financial reporting
```

### Summary

The challenge maps to the "Perform accounting and financial close" sub-process (BPS-413) within the Record to Report E2E, specifically the need to monitor closing task status, detect posting errors above defined thresholds, and escalate overdue or deadline-critical items in real time.

## Fit Gap Analysis

| Requirement (business) | Standard asset(s) found | API ORD ID | MCP Server ORD ID | MCP Server Version | Webhook API ORD ID | Data Product ORD ID | Gap? | Notes / assumptions |
|---|---|---|---|---|---|---|---|---|
| Identify posting errors > €100,000 (Critical) | SAP Advanced Financial Closing, SAP S/4HANA Finance | — | — | — | — | — | Yes | AFC Scheduling API unavailable (not_in_connected_system); instruction-based rules applied via agent extension |
| Detect tasks with < 4 hours to deadline (Urgent) | SAP Advanced Financial Closing | — | — | — | — | — | Yes | Task Provider API unavailable; instructions embed escalation logic |
| Flag overdue tasks blocking dependencies (Flag) | SAP Advanced Financial Closing | — | — | — | — | — | Yes | No connected API; agent uses existing Financial Closing Assistant data |
| Consolidated prioritized escalation summary | Financial Closing Assistant (base agent) | — | — | — | — | — | No | Base agent extended with instruction; read-only advisory output |
| Read-only mode enforcement | Financial Closing Assistant (base agent) | — | — | — | — | — | No | Extension instruction explicitly prohibits any write actions |

### Key findings

- All external APIs for SAP Advanced Financial Closing are not connected to the Agent Gateway, so no MCP tool integration is possible.
- The MCP server and n8n hooks feature flags are both disabled, confirming instruction-only extension scope.
- The Financial Closing Assistant supports `instructionSupported: true`, enabling rich company-specific escalation rules via instruction alone.
- The single-extension constraint is active; no existing extension was found — creation may proceed.
- The extension must be strictly read-only and advisory; all three escalation tiers (Critical, Urgent, Flag) are implemented as instruction logic.

## Recommendations

### Instruction-Based Agent Extension for Closing Escalation

#### Executive Summary

Extend the Financial Closing Assistant with company-specific escalation instructions.

#### Recommended Solution

Extend the existing SAP Financial Closing Assistant (ordId: `sap.agtcloass:agent:financial-closing-assistant:v1`, version `1.0.0`) with a custom instruction set that encodes Stonebridge's three escalation rules:
1. **Critical – Immediate Action Required**: Closing documents with posting errors and amounts > €100,000.
2. **Urgent – Deadline Imminent**: Incomplete tasks with < 4 hours to the official period-end deadline.
3. **Flag – Schedule Risk**: Overdue tasks that are blocking downstream dependencies.

The extension produces a consolidated escalation summary, ordered Critical → Urgent → Flag, with task/document reference, escalation reason, and recommended next steps. It is strictly read-only and advisory.

#### Recommended solution category

Agent Extension (instruction-based)

#### Intent fit
95%
