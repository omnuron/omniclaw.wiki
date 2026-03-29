# Compliance Design

Agentic payments introduce a question that traditional compliance frameworks were not built to answer: **who authorized this transaction — and is that authorization provable?**

OmniClaw is designed with this question at the center of its execution layer.

## Core Compliance Principles

### 1. Authorization Traceability

Every payment call is tied to an explicit agent identity and operator policy, creating an auditable authorization chain from instruction to settlement. This means:

- Each `pay()` call records which agent initiated it and under what policy
- Operator-level controls define what an agent is allowed to do
- The full chain — from instruction to execution — is traceable

### 2. Pre-Execution Simulation

`simulate()` creates a compliance checkpoint before funds move. This allows operators to:

- Review high-value transactions before execution
- Catch anomalous patterns before funds leave the wallet
- Implement approval workflows for transactions above certain thresholds

### 3. Operator-Controlled Guardrails

Spending limits, velocity checks, and trust thresholds are set at the operator level, not hardcoded. This supports:

- Jurisdiction-specific policy enforcement
- Different risk profiles for different agent types
- Dynamic policy updates without code changes

### 4. Regulatory Alignment

OmniClaw's architecture anticipates emerging frameworks like the **CLARITY Act**, where the core question is whether payment flows were actively authorized vs passively accrued.

Every OmniClaw transaction has an explicit authorization event on record, making it straightforward to demonstrate compliance with authorization-based regulatory requirements.

### 5. Separation of Concerns

```
+-----------+     +------------+     +--------------+
|   Agent   | --> |  Operator  | --> |  Compliance  |
| Executes  |     |  Controls  |     |   Enforces   |
|           |     |   Policy   |     |              |
+-----------+     +------------+     +--------------+
```

No single component conflates execution, policy, and enforcement. This separation makes audit and oversight tractable.

## Trust Layer (ERC-8004)

When an autonomous agent initiates a payment, the trust layer evaluates:

- **Who is this agent?** — identity verification and reputation scoring
- **What trust signals exist?** — on-chain history, operator endorsements, behavioral patterns
- **Should this payment proceed?** — automated trust-based decision making
- **When should a payment be held, confirmed, or blocked?** — risk-based routing

The trust evaluation is integrated directly into the payment flow via ERC-8004-style interfaces, so developers get trust-aware payment logic without building a separate reputation system.

## Audit Architecture

OmniClaw produces audit-ready transaction logs that include:

- Agent identity and operator context
- Policy evaluation results (which rules were checked, which triggered)
- Simulation results (if `simulate()` was called)
- Trust evaluation scores and signals
- Execution outcome and settlement details
- Timestamps and sequence information for forensic reconstruction

## Implications for AML/KYT

The authorization traceability model aligns naturally with AML and Know-Your-Transaction (KYT) requirements:

- Every transaction has a clear originator (the agent) and controller (the operator)
- Policy enforcement creates a documented compliance checkpoint
- Trust scoring provides risk-based transaction monitoring
- The separation of concerns allows compliance teams to operate independently from engineering

## Further Reading

- [Architecture](Architecture) — system design overview
- [API Reference](API-Reference) — `simulate()`, `pay()`, and trust evaluation methods