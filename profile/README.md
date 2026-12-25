# QEDFY

**Hardware-attested pre-execution verification for autonomous AI treasuries.**

One deterministic `ALLOW` / `BLOCK` check before an AI agent moves capital. Every verdict carries a 332-byte Ed25519 receipt (`M4CALL01`) signed inside an Intel TDX enclave on Oasis ROFL — verifiable offline in under 1 ms with zero trust in QEDFY. Pay-per-call via x402 (`0.25 USDC` on Base Mainnet). Non-custodial, zero KYC, fail-closed.

- **Live Terminal & 4-Way In-Browser Quorum Verifier:** [https://qedfy.com](https://qedfy.com/#quorum-console)
- **Drop-to-Verify (Offline WebCrypto):** [https://qedfy.com/verify.html](https://qedfy.com/verify.html)
- **Machine Discovery:** [`/llms.txt`](https://qedfy.com/llms.txt) · [`/.well-known/mcp.json`](https://qedfy.com/.well-known/mcp.json) · [`/.well-known/trust-proofs.json`](https://qedfy.com/.well-known/trust-proofs.json)
- **Verified Registry Standing:** JSR **18/18 (100% · Sigstore Rekor OIDC Provenance)** · Glama **Grade A** · **Official MCP Registry** · Google `deps.dev`

## Packages & Repositories

| Repository | Registry & Provenance | Role |
| :--- | :--- | :--- |
| [`qedfy-mcp`](https://github.com/qedfy/qedfy-mcp) | PyPI `uvx qedfy-mcp` · Official MCP Registry · Glama **Grade A** | MCP server (`qedfy_guard_payout`, `qedfy_verify_receipt`) for Claude Code, Cursor & Windsurf |
| [`qedfy-agentkit`](https://github.com/qedfy/qedfy-agentkit) | PyPI `pip install "qedfy-agentkit[agentkit]"` (`v0.1.1`) | Python x402 pre-execution ActionProvider for Coinbase AgentKit, LangChain & MCP |
| [`qedfy-guard`](https://github.com/qedfy/qedfy-guard) | JSR [`@qedfy/guard@0.1.3`](https://jsr.io/@qedfy/guard) (**18/18** · Sigstore Rekor) | TypeScript wallet guard (EIP-1193/viem, Coinbase AgentKit, ElizaOS, LangGraph, HTTP 428) |
| [`qedfy-verify`](https://github.com/qedfy/qedfy-verify) | JSR [`@qedfy/verify@0.1.3`](https://jsr.io/@qedfy/verify) (**18/18** · Sigstore Rekor · **0 deps**) | Offline Ed25519 verifier for 332-byte `M4CALL01` receipts, chains & `requireQedfyReceipt` (HTTP 428) |
| [`qedfy-verify-py`](https://github.com/qedfy/qedfy-verify-py) | Python verifier | Reference Python offline verifier for `M4CALL01` frames |
| [`safe-treasury-agent-starter`](https://github.com/qedfy/safe-treasury-agent-starter) | GitHub Template | Production starter for a guarded AI treasury agent on Base |
| [`skills`](https://github.com/qedfy/skills) | `skills.sh` / Agent rules | Drop-in `SKILL.md` / IDE rules teaching coding agents fail-closed treasury safety |

## Pinned Cryptographic Anchors (Base Mainnet · Chain `8453`)
- **Active Intel TDX Enclave Ed25519 Public Key:** `ad284d1b606fcef165989ade94f4ad4c62bcb0f303b9d1dec7b42fe2ec10a660`
- **Oasis ROFL App ID:** `rofl1qpg3cc5fjs764qjwsp7xcgd9sffmrjh80ggy4lgy`
- **Treasury Safe (`payTo`):** [`0x06FF39B10aC09d48F391aAdec277B6E093676826`](https://basescan.org/address/0x06FF39B10aC09d48F391aAdec277B6E093676826)
