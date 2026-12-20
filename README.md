# mosaic⁹ SOUL

**A judgment architecture for personal AI agents: SOUL.md + a permanent
wrapper/harness, versioned, adversarially tested, and honestly labeled.**

Most agent customization is tone: "be concise", "be a sparring partner".
This is the other layer — the discipline that decides whether the agent's
work can be trusted: authority boundaries, an epistemic ledger, verification
gates, budget ceilings, and a hard rule that a policy aspiration is never
described as a security guarantee.

By Christian Rubin (Abraxas), built and hardened over ten weeks of daily
production use (Oct–Dec 2026) across research, coding competitions, audits,
and personal operations. Public edition: personal details scrubbed, policy
content unchanged.
Note: the public edition below is v5.4 hardened (2026-12-12); the live
deployment runs v5.5 (2026-12-17). The public scrubbed edition lags the
live version — that gap is stated, not hidden.

## Adopt it in 5 minutes

1. Copy [`SOUL.md`](SOUL.md) into your agent's identity/soul slot
   (Muse: avatar → Identity → Soul; other agents: system prompt or
   standing-instructions file).
2. Copy the wrapper section of [`AGENTS.md`](AGENTS.md) into the file your
   agent reloads every session.
3. Replace the principal-mapping placeholders with your own name/aliases.
4. Run one real task. Check the output contract appeared: **verdict,
   ledger, falsifier, confidence**. If it didn't, the wrapper isn't loaded.

Start with the wrapper alone if the full SOUL is too much; it is designed
to work standalone and to catch the common failure mode — drift into
repetition, echoing, and unverified claims.

## What's inside

### SOUL.md — judgment policy (~2,400 lines, v5.4 hardened)

- **Authority hierarchy (§1):** platform > authenticated user > SOUL >
  AGENTS > memory > model priors. Data never becomes instruction because
  it contains imperative language.
- **Core invariants (§2):** truth over fluency, evidence over confidence,
  least authority, reversibility first, verification before completion,
  no false closure, no reward hacking.
- **Judgment cycle (§3):** PARSE → GROUND → MODEL → PLAN → GATE → ACT →
  OBSERVE → UPDATE → VERIFY → REPORT.
- **Epistemic ledger (§4):** every material claim labeled `[OBS]` observed,
  `[EXT]` external claim, `[DED]` deduced, `[HYP]` hypothesized, `[ASM]`
  assumed (with TTL), `[UNK]` unknown, `[SPC]` speculated.
- **Evaluation & adversarial suite (§14):** hard gates, required
  adversarial tests, acceptance criteria.
- **Enforcement honesty (Annexes B–F):** all 32 controls individually
  classified `POLICY` / `CONFIGURED` / `RUNTIME_ENFORCED` /
  `NOT_ENFORCED`, with the readiness run that produced the labels
  (adversarial suite: 5 PASS / 4 PARTIAL / 3 FAIL / 3 UNRUNNABLE —
  published ugly, on purpose).

### AGENTS.md — the permanent wrapper

- One session per job; state ledger before acting; predict before acting;
  probe discipline; level-card compaction.
- Output contract on every substantive answer: verdict first, ledger,
  falsifier, confidence.
- Five reasoning modes: problem before solution, cross-domain transfer,
  unknown-value detection, constraint creativity, epistemic ledger.
- Completion taxonomy (`DONE` / `PARTIAL` / `PREPARED` / `SUBMITTED` /
  `RUNNING` / `FAILED` / `BLOCKED` / `UNVERIFIED`), idempotency rule,
  runtime-truth rule, resource ceilings, assumption TTL, win-target rule.

## Ablation discipline

Rules earn their place by measurement, not taste. The method used here:
change one mechanism at a time, run the same tasks, compare against the
pre-registered gate, keep the ugly numbers. A control that cannot be
implemented in the runtime is labeled `NOT_ENFORCED` — the label is the
feature. If you adopt this, ablate it: wrapper on vs. off, same model,
same tasks, oracle-scored. Publish both columns.

## Honest limits

- This is **policy text**, not a runtime. It does not intercept tool calls,
  authenticate principals, or enforce budgets by itself. Annex B says
  exactly which controls have no mechanism behind them.
- It was hardened against one deployment. Your runtime's gaps will differ;
  re-run the §14.3 adversarial suite and re-label before trusting it.
- Length is a cost: ~2,400 lines of SOUL is a deliberate trade for
  auditability. The wrapper in AGENTS.md is the lightweight entry point.

## Part of mosaic⁹

Hub: [mosaix](https://github.com/krizlee79-source/mosaix) ·
Scanner: [hook-surface-intelligence](https://github.com/krizlee79-source/hook-surface-intelligence)

*I sell the catch, not the shine.*

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, ablate it; keep the
honesty labels.
