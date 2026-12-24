# QEDFY

**Hardware-attested pre-execution verification for autonomous payments.**

One signed ALLOW/BLOCK check before an AI agent moves money. The verdict is an
Ed25519 receipt (M4CALL01, 332 bytes) from an Intel TDX enclave, verifiable
offline with no trust in us. Pay per call via x402 (0.25 USDC on Base).
Non-custodial: we never hold keys or funds.

Live: https://qedfy.com

## Repositories
| Repo | What it is |
|---|---|
| [qedfy-mcp](https://github.com/qedfy/qedfy-mcp) | MCP server: `qedfy_check` / `qedfy_guard_payout` tools (PyPI `qedfy-mcp`) |
| [qedfy-verify](https://github.com/qedfy/qedfy-verify) | Offline receipt verifier, TypeScript (JSR `@qedfy/verify`) |
| [qedfy-verify-py](https://github.com/qedfy/qedfy-verify-py) | Offline receipt verifier, Python |
| [qedfy-guard](https://github.com/qedfy/qedfy-guard) | Wallet guard, verify-before-execute (JSR `@qedfy/guard`) |
| [safe-treasury-agent-starter](https://github.com/qedfy/safe-treasury-agent-starter) | Starter kit: guarded agent wallet on Base |

Three public invariant domains: `time_reserve_netting`, `backing_roots`, `ledger_conservation`.
