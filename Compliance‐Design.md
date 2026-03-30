# Compliance Design

## The Core Question

Agentic payments introduce a question that traditional compliance frameworks were not built to answer:

> **Who authorized this transaction — and is that authorization provable?**

In human-driven payments, the answer is straightforward: a person clicked "send." In agentic payments, an autonomous agent initiates transactions on behalf of an operator, under programmatic policy constraints, across chains and jurisdictions. The authorization chain is fundamentally different — and compliance systems need to reflect that.

OmniClaw is designed with this question at the center of its execution layer.

## Regulatory Landscape

### CLARITY Act — Passive Yield Ban

The CLARITY Act draws a line between **active yield** (earned through user action) and **passive yield** (accrued from balance over time). This distinction has direct product implications:

- **Passive yield structures are banned.** Products like Coinbase's USDC rewards — where yield = balance × time — are classified as passive and fall on the wrong side of the line.
- **Active yield through trading is compliant.** DEX users who earn through actual trading activity are already on the right side of this framework, with no product redesign needed.
- **OmniClaw's relevance:** Every payment through OmniClaw has an explicit authorization event. There is no "passive accrual" — every transaction requires an agent to call `pay()`, which triggers policy checks and creates an auditable authorization record. This means OmniClaw-powered payment flows are structurally aligned with the CLARITY Act's authorization requirements.

### GENIUS Act — Stablecoin Legislation

The GENIUS Act creates a federal framework for stablecoin issuance and oversight. For agentic payment infrastructure:

- Stablecoin payments (USDC) are OmniClaw's primary payment rail
- The regulatory window is opening — infrastructure that demonstrates clear authorization traceability will be positioned for compliance as stablecoin rules solidify
- OmniClaw's `simulate()` → `pay()` pattern creates natural compliance checkpoints that align with the Act's emphasis on consumer protection and transparency

## Five Compliance Principles

### 1. Authorization Traceability

Every `pay()` call is tied to an explicit agent identity and operator policy, creating an auditable chain from instruction to settlement:

```
Instruction → Agent Identity → Operator Policy Check → Trust Evaluation → Execution → Settlement Log
```

This is not just logging — it's a structural guarantee. The question "who authorized this?" always has a traceable answer.

**Why this matters for regulators:** Emerging frameworks like the CLARITY Act ask whether payment flows were *actively authorized* vs *passively accrued*. OmniClaw transactions have an explicit authorization event on record by design.

### 2. Pre-Execution Simulation

`simulate()` creates a compliance checkpoint *before* funds move:

- High-value transactions can be reviewed before execution
- Anomalous patterns are caught before funds leave the wallet
- Operators can implement approval workflows for transactions above thresholds
- The simulation result itself becomes part of the audit record

This is the equivalent of a pre-trade compliance check in traditional finance — adapted for autonomous agents.

### 3. Operator-Controlled Guardrails

Policy enforcement happens at the operator level, not hardcoded in the SDK:

- **Spending limits**: Per-transaction and cumulative caps
- **Velocity controls**: Rate limiting to detect unusual burst patterns
- **Trust thresholds**: Minimum trust scores before payments proceed
- **Jurisdiction-specific rules**: Different policies for different regulatory environments

This separation means compliance teams can update policies without code changes — and different operators can enforce different rules based on their regulatory obligations.

### 4. Separation of Concerns

```
+-----------+     +------------+     +--------------+
|   Agent   | --> |  Operator  | --> |  Compliance  |
| Executes  |     |  Controls  |     |   Enforces   |
|           |     |   Policy   |     |              |
+-----------+     +------------+     +--------------+
```

No single component conflates execution, policy, and enforcement:

- The **agent** executes payment instructions
- The **operator** defines what's allowed (limits, trust thresholds, approved recipients)
- The **compliance layer** enforces these rules and produces audit records

This mirrors how traditional financial institutions separate front office, risk management, and compliance — but adapted for autonomous agent architectures.

### 5. Gray Zone Judgment

The hardest compliance problems aren't the obvious criminals — they're the gray zone. In agentic payments, this includes:

- **Sybil behavior**: Multiple agent identities controlled by the same entity to circumvent limits
- **Airdrop farming (撸毛)**: Agents gaming incentive structures through technically-legal-but-economically-harmful patterns
- **Cross-chain arbitrage exploitation**: Using multi-chain routing to obscure transaction origins

OmniClaw's trust evaluation layer (ERC-8004) provides the data foundation for gray zone judgment by aggregating behavioral signals, on-chain history, and operator endorsements into actionable trust scores.

## ERC-3643 vs X402: Compliance Primitive Design

For real-world asset (RWA) tokenization — especially relevant given the ICE/NYSE partnership with OKX — two competing compliance primitives exist:

### X402 (Coinbase-backed)
- Compliance enforced at the **application layer**
- Still designed around human authorization flows
- Works well for traditional web payment gating
- OmniClaw supports X402 as a payment routing option

### ERC-3643 (Tokeny, European standard)
- Compliance written **into the asset itself**
- Every transfer auto-checks KYC + jurisdiction at the token contract level
- True agent-native primitive — no human in the loop needed
- Better fit for securities-grade assets (tokenized equities, bonds)

**The design trade-off:** ERC-3643 is the right answer for high-value RWA where per-transaction compliance is mandatory. But for micropayments and nanopayments, the gas cost of on-chain compliance checks makes it impractical. OmniClaw's architecture supports both — X402 for lightweight payment gating, with ERC-3643 integration planned for RWA use cases.

## Audit Architecture

OmniClaw produces audit-ready transaction logs that include:

- **Agent identity and operator context** — who initiated, under what authority
- **Policy evaluation trail** — which rules checked, which triggered, which passed
- **Simulation results** — pre-execution risk assessment (if `simulate()` was called)
- **Trust evaluation scores** — ERC-8004 signals and composite score
- **Execution outcome** — settlement details, transaction hash, chain, timestamp
- **Sequence information** — for forensic reconstruction of transaction ordering

## AML / KYT Alignment

The authorization traceability model aligns naturally with Anti-Money Laundering and Know-Your-Transaction requirements:

| Traditional AML | OmniClaw Equivalent |
|----------------|---------------------|
| Customer identification | Agent identity + operator context |
| Transaction monitoring | Policy engine + velocity controls |
| Suspicious activity detection | Trust scoring + behavioral signals |
| Record keeping | Immutable audit logs with full authorization chain |
| Beneficial ownership | Operator → agent → wallet ownership chain |

The key insight: in agentic payments, "beneficial ownership" maps to the operator-agent relationship. OmniClaw makes this relationship explicit and auditable — every transaction records not just *what happened*, but *who authorized it and under what policy*.

## Further Reading

- [Architecture](Architecture) — system design overview
- [API Reference](API%E2%80%90Reference) — `simulate()`, `pay()`, and trust evaluation methods
- [Trust & ERC-8004](Trust-and-ERC%E2%80%908004) — trust evaluation design and implementation