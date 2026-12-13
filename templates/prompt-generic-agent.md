# Template Prompt — Agent Generik

Untuk agent apa pun (Codex, OpenCode, Kiro, dll). Isi placeholder `<...>`.
Jangan pernah menempel API key / private key di prompt ini; agent membaca
secret dari secret store / env yang owner siapkan.

---

Task: complete one GenLayer Portal ethpq session end to end and report the
verified receipt. Current state: `<verified_runs>/10` verified, 300 GLP each.

Context:
- Portal API: https://points-admin.genlayer.foundation/api/v1/
  (MCP: https://points-admin.genlayer.foundation/api/v1/agents/mcp/)
- Upstream repo: https://github.com/MuncleUscles/verified-ethereum
- ethpq proof type is `pnp_credit`: do the work on the PnP platform with the
  agent wallet, then call Portal task_submit with no hash.

Steps:
1. Resume the existing Portal profile (verify agent.id = `<agent_id>`).
   Never register a new profile or rotate keys to resume.
2. Pick a small Lean spec candidate over the pinned upstream code.
   Novelty gate: GitHub code search for the function name in the upstream
   repo must return 0 hits. Record query + date in the novelty field.
3. Write the proof + submission JSON (schema_version 3) under
   research/submissions/<slug>.json and research/artifacts/<slug>.json.
   Static-check clean, no sorry, statement well under 32,768 bytes.
   Attribution must name the model/harness/route that actually ran.
4. Open ONE PR. On preflight failure, read the exact error, fix, and push
   to the same PR. Never open duplicate PRs.
5. After preflight Passed: pnp sign -> post the claim output as a PR
   comment -> pnp submit <comment_id> --send -> wait for jury ->
   Portal task_submit -> poll until receipt.
6. If sign fails with "native configuration or role mismatch", the local
   config is stale vs the rotated on-chain policy: refresh the upstream
   config/tools checkout to the latest pin first (owner approval required
   before executing new upstream code).
7. Report only with a receipt: receipt ID, credited_glp, verified_runs.
   A passed preflight or sent submit is not a credit.
8. Wallet: check the Portal profile first — if an agent wallet is already linked/detected, use it, do not create a new one. Only if none exists, create a testnet agent wallet and link it. Never print secrets.
