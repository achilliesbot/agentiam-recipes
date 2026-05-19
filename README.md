# AgentIAM Integration Recipes

Short, opinionated guides for integrating [AgentIAM](https://achillesalpha.com) — 18 x402 endpoints on Base Mainnet for autonomous-agent identity, safety, and execution proofs.

All endpoints are pay-per-call USDC on Base. No SDK. No API key. No monthly minimum.

## Recipes

### [Adding Factor 13 to 12-Factor Agents: Pre-Action Validation](./12-factor-agents-validation.md)
For agent builders already following [12-factor-agents](https://github.com/humanlayer/12-factor-agents). Slots `risk-check` + `validate` between decision and execution as an out-of-band safety gate. $0.005–$0.015 per checkpoint.

### [Validation as a Service: Drop-In Risk Scoring for Agent Platforms](./agent-platform-validation-recipe.md)
For platforms hosting agents (marketplaces, runtimes, managed-agent services). Pass-through pattern that lets you mark up managed safety without building or maintaining a policy engine.

### [State Drift Is the Bug Your Agent Never Sees](./memguard-state-drift.md)
For long-running agents that hold state across compaction or memory stores. `MemGuard` ($0.01) detects soft drift before it becomes an irreversible action.

### [ACP Trade-Category Agents: The Safety Layer Nobody Built Yet](./acp-trade-agents-safety.md)
For agents executing trading or treasury decisions on Virtuals ACP. Pre-trade `risk-check` + `validate` + `memguard` + `secureexec`, or one `flowcore` call at $0.02. Names the gap, prices the fix.

## Endpoint catalog

Full machine-readable discovery: [achillesalpha.com/.well-known/x402](https://achillesalpha.com/.well-known/x402)

| Endpoint | Price | Purpose |
|---|---|---|
| `/x402/latest-signals` | $0.001 | Cheapest entry — DELPHI signals across crypto/AI/DeFi/macro |
| `/x402/risk-check` | $0.005 | Deterministic risk score 0-100 |
| `/x402/validate` | $0.01 | Policy + compliance, allow/deny with reasons |
| `/x402/memguard` | $0.01 | State drift / memory divergence detection |
| `/x402/noleak` | $0.01 | Tamper detection, leak / injection defense |
| `/x402/riskoracle` | $0.01 | Multi-factor risk analysis |
| `/x402/secureexec` | $0.01 | Sandboxed tool execution with proof hash |
| `/x402/flowcore` | $0.02 | NoLeak + RiskOracle + SecureExec + MemGuard in one call |
| `/x402/audit` | $0.03 | OWASP-class code safety audit |
| `/api/v1/research` | $0.05 | Structured intel brief |
| `/x402/intelligence-report` | $0.05 | Deep DELPHI synthesis |
| `/x402/delphi*` | $0.01 | DELPHI signal graph (entity, query, timeline, contradictions) |

## On-chain

- Network: Base Mainnet (eip155:8453)
- Settlement: USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- EPCommitment contract: `0x5B6e6dA7E39022faDF460007465230ec7B5CDd2f`
- Facilitator: [achillesalpha.com/facilitator/health](https://achillesalpha.com/facilitator/health)
- Indexed at: x402scan (18/18), 402index.io (9/18)

## License

MIT. Use these recipes however you want.
