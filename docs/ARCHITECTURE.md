# Architecture

AGENTIX consists of two layers: a local-first TypeScript runtime and an on-chain Solidity + Circom protocol.

## Runtime — `agentix/`

Local-first with no cloud control plane, PostgreSQL, or Redis. All local state lives in SQLite (`~/.agentix/db/agentix.db`).

| Part | Contents |
|---|---|
| `agentix/src/` | `core/` (event bus, service wiring), `mcp/` (MCP server), `runtime/` (HTTP server, bundler, risk gate), `tools/`, `sdk/`, `blockchain/`, `compiler-gateway.ts`, `trees/`, `types.d.ts`, `utils/` |
| `agentix/packages/` | `shared/`, `core/`, `services/`, `compiler/`, `scheduler/`, `merkle-tree/`, `agent-manifest/` |
| `agentix/apps/dashboard/` | Local Next.js dashboard served by the runtime |
| `agentix/bin/` | CLI entry points (`agentix`, `agentix-mcp`) |
| `agentix/tests/` | Vitest and end-to-end suites (run sequentially against an isolated test SQLite DB) |

Execution flow for a gated agent action: normalize action -> validate credentials, capabilities, and owner policy -> check session, time, and budget bounds -> compile, simulate, and risk-score -> generate explanation -> submit on-chain only if approved.

The runtime REST API binds strictly to `127.0.0.1`, enforces allowlisted dashboard CORS origins, and requires a per-run `X-Agentix-Token` (`0600` in `~/.agentix/.local-token`) on state-changing routes (see `docs/SECURITY.md`).

## Protocol — `contracts/` + `circuits/`

| Contract | Role |
|---|---|
| `CredentialRegistry` | Merkle roots for active and revoked credential trees, nullifier tracking |
| `SessionManager` | ZK and lightweight sessions, spend limits |
| `CapabilityRegistry` | Capability definitions and grants |
| `DelegationManager` | Scoped delegation chains |
| `OrganizationRegistry` / `OrganizationCredentialAnchor` | Organization onboarding and per-org trust domains |
| `AgentWallet` / `AgentWalletFactory` | ERC-4337 smart account and deterministic deployment |
| `CredentialVerifierV1` | Groth16 verifier generated from the Circom circuit |
| `AgentIdentity` | On-chain agent identity |

The ZK circuit is `circuits/credential_V1.circom` (Groth16 over BN128, Merkle depth 20, 7 public signals: active root, revoked root, max value, session expiry, wallet, credential version, nullifier). See `circuits/artifacts.manifest.json` for circuit parameters.

Protocol trust assumptions—including centralized V1 organization administration—are documented in `docs/PROTOCOL_ASSUMPTIONS.md` and `contracts/PROTOCOL_ASSUMPTIONS.md`.
