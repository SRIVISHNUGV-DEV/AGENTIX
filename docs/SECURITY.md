# Security Model & Disclosure Policy

## Status & Scope

- **Reference implementation (testnet only):** Contracts are deployed on Base Sepolia for local and testnet experimentation—not mainnet funds.
- **Unaudited contracts:** The Solidity contracts in `contracts/src/` and Circom circuits in `circuits/` have not undergone an independent third-party security audit.
- **Upgradeability & admin keys:** Most contracts use UUPS upgradeability, and `OrganizationRegistry` is administered by a single owner key in V1 (see [`docs/PROTOCOL_ASSUMPTIONS.md`](PROTOCOL_ASSUMPTIONS.md)).
- **Transitive dependencies:** The ZK proving path uses `snarkjs`, whose transitive dev-tooling dependencies carry published DoS-class advisories. Those code paths are not invoked by `groth16.fullProve`, though `bun audit` will report them until upstream packages update.

## Local Runtime Trust Model

The local runtime (`agentix/`) is designed for single-user local execution, not multi-tenant or network-exposed hosting. Its security rests on three boundaries:

1. **Loopback binding (`127.0.0.1`):** The REST API binds strictly to localhost and must not be exposed to an untrusted network or shared host.
2. **Per-run localhost token & CORS allowlist:** Every state-changing REST endpoint requires `X-Agentix-Token`, generated randomly on each server startup (printed once in logs and written `0600` to `~/.agentix/.local-token`). CORS reflects only allowlisted local dashboard origins (`http://localhost:3000`, `http://127.0.0.1:3000`, and `AGENTIX_DASHBOARD_ORIGINS`)—never `*`. The sole exemption is `POST /api/bundler/send`, which authenticates by caller possession of a session key (stored-key relays still require `X-Agentix-Token`; bare session IDs are rejected).
3. **Runtime signer key (`AGENTIX_PRIVATE_KEY`):** Gateway-executed transactions sign with the configured local runtime key, protected by the loopback and token boundaries above.

### Enforced Runtime & Gateway Invariants

- **Action normalization:** Gateway intents normalize action names (lowercase + alias map) before every policy, owner-only, authority, and execution gate, preventing alias or case-spelling bypasses.
- **Fail-closed policy checks:** State-changing gateway actions without a wallet address in request parameters (never caller-supplied context objects) or without an active owner policy are denied by default.
- **Cryptographic owner approvals:** Policy updates require an owner signature verified against the wallet's registered owner; MCP plan approvals require owner attestation; REST plan approvals require `X-Agentix-Token`. MCP bundler tools pass through the same risk and policy gate as REST relays.
- **Key handling:** The x402 policy endpoint never returns stored session keys; session preparation returns a private key only when `selfCustody` is explicitly requested. Browser-generated session keys use `sessionStorage` rather than `localStorage`.

## Explicit Design Constraints & Known Limitations

- **Token spend scoping (contracts & runtime):** On-chain session `maxValue` caps native ETH value only; ERC-20/ERC-721 transfer amounts are not summed into `maxValue`. Instead, token selectors (`transfer`, `approve`, `transferFrom`, `safeTransferFrom`) are denied on-chain unless the token contract is explicitly present in the session's target allowlist (empty allowlist denies all token moves). Core protocol contracts (`EntryPoint`, the wallet itself, `SessionManager`, `CredentialRegistry`, `DelegationManager`) are unconditionally denied as session targets. Off-chain policy and risk gates additionally decode token-transfer selectors against action and target allowlists.
- **Two-step timelocked root updates:** Credential, delegation, and anchor roots update via a two-step `propose` -> 2-day timelock -> `accept` (or `cancel`) flow; pending proposals block concurrent proposals.
- **Browser-generated agent keys:** Relaying a dashboard-generated agent key through the local bundler passes the key transiently to the local API server without persisting it. Prefer the token-gated server-stored-key relay where possible.
- **Organization request approval:** The REST approval endpoint is gated by `X-Agentix-Token` rather than a separate request-body signature schema.
- **x402 local defaults:** Default local settings enable auto-approval up to $0.10/tx and $10/day across all domains; configure stricter limits outside local demos.
- **MCP transport boundary:** The MCP server operates over local stdio and inherits the trust boundary of the local spawning process (with bundler risk gating and owner-attested plan approval). Do not bridge it to a network transport without adding authentication.
- **Base Sepolia deployment record:** The recorded Base Sepolia proxy addresses currently read zeroed ERC-1967 implementation slots; run a fresh deployment via `contracts/scripts/` before executing live testnet demos.

## Reporting a Vulnerability

Please report security issues privately via GitHub Private Vulnerability Reporting on this repository or by emailing `<your-outreach-email>`. Include a clear description, affected file paths, and reproduction steps; avoid opening public issues for unpatched vulnerabilities.
