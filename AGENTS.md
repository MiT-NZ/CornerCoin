# Corner Coin — Codex research instructions

Status: experimental, not production. Baselines: CORE 5.6 (ledger and agent experiments) and DCC 6.9 (certification research). Import the original archives into a private development workspace before modifying code; this public branch contains the handoff specification only.

## Non-negotiable principles
- Minimal deterministic trusted core; no AI inference or discretionary authority in consensus validation.
- Open PoW and independent certification domains; certification nodes do not mine. Founder identity is independent, not a mandatory online authority or master key.
- Voluntary identity and protection; no arbitrary seizure of anonymous assets.
- Two proposed 0.1% reward pools, one per domain; reward base remains unspecified.
- Post-quantum cryptography using reviewed standards and libraries; no invented security claims.
- No production deployment, real funds, external targets or physical-node rollout until explicit approval.

## Development process
Inventory both archives, preserve originals, reproduce baseline tests, document dependencies and exact commands. Maintain a P0 register, threat model, protocol specification, decision log and reproducible test reports. Prioritize deterministic asset conservation, authorization, consensus safety and liveness assumptions, independent history verification, safe membership transitions, recovery semantics, and isolation of optional privacy and AI services. Use established reviewed consensus protocols rather than inventing cryptography. Distinguish local persistence from global finality and document impossibility boundaries. Build an independent Rust verifier with shared test vectors. Run local defensive invariant and regression tests; do not publish sensitive vulnerability reproductions. Never mark a P0 closed solely because a test passes. Commit small reviewed changes on a research branch and report remaining blockers. Stop before mainnet, real funds, or physical deployment.