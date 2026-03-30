# OmniClaw Wiki

Welcome to the OmniClaw documentation. OmniClaw is the economic control and trust infrastructure for autonomous AI agents — enabling them to pay, get paid, and transact securely under real-time policy enforcement.

## What is OmniClaw?

OmniClaw sits between raw wallet infrastructure and production payment flows. Instead of wiring wallets, payment routing, guardrails, and trust checks by hand, OmniClaw provides one SDK for three roles:

- **Agents that Pay** — wallet creation, guarded `pay()` execution, `simulate()` before funds move, nanopayments via EIP-3009
- **Agents that Earn** — Seller SDK, `sell()` decorator, facilitated transfers, trust-gated access
- **Operators that Control** — policy enforcement, spending limits, velocity controls, circuit breakers, audit logs

## Documentation

| Page | Description |
|------|-------------|
| [Getting Started](Getting%E2%80%90Started) | Installation, environment setup, and first payment |
| [Architecture](Architecture) | System design, module structure, and data flow |
| [Compliance Design](Compliance%E2%80%90Design) | Authorization traceability, regulatory alignment, and audit architecture |
| [API Reference](API%E2%80%90Reference) | Core SDK methods — `pay()`, `simulate()`, `sell()`, and more |
| [Trust & ERC-8004](Trust%E2%80%90and%E2%80%90ERC%E2%80%908004) | Trust evaluation framework, on-chain signals, and audit requirements |
| [Contributing Guide](Contributing%E2%80%90Guide) | Development workflow, PR process, coding standards |

## Key Links

- **PyPI**: `pip install omniclaw`
- **Repository**: [omnuron/omniclaw](https://github.com/omnuron/omniclaw)
- **Issues**: [Open Issues](https://github.com/omnuron/omniclaw/issues)
- **CI Status**: [GitHub Actions](https://github.com/omnuron/omniclaw/actions)

## Tech Stack

- **Language**: Python 3.10+
- **Package Manager**: uv
- **Linting**: ruff
- **Type Checking**: mypy
- **Testing**: pytest
- **CI/CD**: GitHub Actions
- **Payments**: Circle Programmable Wallets, x402 protocol