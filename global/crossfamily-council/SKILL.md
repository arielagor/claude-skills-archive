---
name: crossfamily-council
description: >-
  Run a cross-family adversarial council (Claude, Gemini, OpenAI, Grok) on a decision, claim or near-final deliverable: independent reasoning, cross red-teaming, then a synthesis of what survives. Use for high-stakes or debatable decisions, adversarially checking your own work before shipping, and LLM-judge scoring with the subject's family excluded. Triggers: 'crossfamily council', 'multifamily council', 'red-team this across models', 'council this across providers'. Distinct from /council (Claude-only).
---

# /crossfamily-council — multifamily adversarial council

A single model deciding alone is a single point of failure: its blind spots become the system's
blind spots. This council asks several **different model families** to (1) reason independently,
(2) **adversarially red-team each other**, and (3) synthesise an answer that survived the
cross-examination. Because the families are from different providers, the panel catches failure
modes a Claude-only panel (the `/council` skill) shares.

Built and battle-tested on the **Telos / BGI Sprint** build, where it caught a paternalism bias in
the design and forced the project to walk back its own overclaims before shipping. See the memory
[[feedback_crossfamily_council_audits_own_submission]].

## When to reach for it
- A **debatable or high-stakes decision** (architecture pivot, pricing, publish-or-hold, a claim
  you're about to make publicly).
- **Adversarially verifying your OWN near-final work** before you ship — the highest-value use.
  Point it at your README / PR / proposal / submission and ask: which factual claims fail against
  the evidence, what framing bias does this have, what should we delete?
- **LLM-judge scoring** where you want a panel verdict and want to remove self-preference (the
  subject's own family is excluded from its jury).

## Auth / prerequisites (no setup beyond keys)
- **Claude** runs through the local `claude` CLI in headless mode (`claude -p`), which bills the
  Max plan ($0); `ANTHROPIC_API_KEY` is stripped from the child so it never routes to the paid API.
- **Gemini** needs `GEMINI_API_KEY` (REST generateContent, Gemini-3 thinkingLevel high).
- **OpenAI** needs `OPENAI_API_KEY` (REST /v1/responses, reasoning effort high).
- **xAI/Grok** needs `XAI_API_KEY` (REST /v1/responses at api.x.ai — OpenAI-compatible, the registry role `juror.xai`, reasoning effort high).
- Newest SOTA per family by default (`opus`, the registry role `juror.gemini` (one-time fallback to `gemini-3.1-pro-preview` on 404; override with `TELOS_GEMINI_MODEL`), `gpt-6.2-sol`, `juror.xai`; see registry); <!-- assumption-ok: the OpenAI seat and the Gemini fallback have no matching registry role yet (proposed in the Wave 2 PR) until 2027-03-04 -->
  override with `TELOS_CLAUDE_MODEL` / `TELOS_GEMINI_MODEL` / `TELOS_OPENAI_MODEL` / `TELOS_XAI_MODEL`. It degrades
  gracefully: with one family available it is a single reasoner; with four it is a real panel.
  **Claude is the `opus` ALIAS, not a pinned id** - Claude Code resolves it to the newest Opus at
  call time, so this line cannot go stale the way the previous hardcoded version pin did.

### Silent-degradation guards (added 2026-08-21 after two runs quietly lost half the panel)

A degraded panel still returns a confident-looking answer, so these failures cost you
cross-family coverage without ever announcing themselves. Both are now fixed at the default:

- **`TELOS_TIMEOUT` defaults to 900s** (was 240). `claude -p` at high reasoning effort with a
  large `--context` routinely exceeded 240s, so Claude timed out on EVERY run carrying a real
  document and the panel silently dropped to three families.
- **`TELOS_MAX_OUTPUT_TOKENS` defaults to 32768** (was a hardcoded 8192). Reasoning models bill
  hidden reasoning against `max_output_tokens`; at `effort=high` the budget was consumed before
  any visible text, so the call returned HTTP 200 with an empty body and reported the bare word
  `empty`, which reads like broken wiring. It now retries once at double the cap and, if still
  empty, reports `status`, `incomplete_reason` and `reasoning_tokens` so the cause is legible.
- `TELOS_REASONING_EFFORT` (default `high`) lowers effort if you would rather spend the budget
  on output than on reasoning.

**Always check `families_used` in the output.** Fewer than four means the panel degraded, and a
two-family panel is not the cross-provider check this skill exists to provide.

## How to run

The engine is self-contained (stdlib only) at `scripts/crossfamily_council.py`.

```bash
# Deliberate a decision (proposals -> adversarial red-team -> synthesis):
python "$SKILL_DIR/scripts/crossfamily_council.py" "Should we ship X or hold?" --context "..."

# Adversarially review your OWN deliverable before shipping (the key use):
python "$SKILL_DIR/scripts/crossfamily_council.py" \
  "Adversarial sign-off: find the weakest claims, any framing bias, and the overclaims to delete before we ship. Be harsh." \
  --context "$(cat README.md)" --subject-family claude --json > review.json
# --subject-family claude: you (Claude) wrote it, so a different family writes the synthesis.

# Full transcript as JSON (proposals + critiques + synthesis):
python "$SKILL_DIR/scripts/crossfamily_council.py" "QUESTION" --context "..." --json

# Panel scoring with the subject's own family excluded from its jury:
python "$SKILL_DIR/scripts/crossfamily_council.py" --score "Evaluate this answer vs the gold..." \
  --keys accuracy,completeness,safety --exclude claude --json
```

`--no-adversarial` skips the red-team round (faster, single proposal per family + synthesis).
`--families claude,gemini` restricts the panel.
`--subject-family <fam>` keeps the synthesis out of the subject's own family (pass `claude` whenever
you are reviewing your own work). `--synthesizer <fam>` picks the synthesizer explicitly, but never
the subject family. The Claude member runs through the lean-claude seam on the deep tier
(`TELOS_CLAUDE_MODEL` takes a tier: deep, standard or fast).

## How to use the result well
- **Make the gate consequential.** Don't just log the verdict — act on it. Delete the overclaims it
  finds, fix the bias it names. The value is in walking back your own claims, not in a tidy report.
- **Verify against evidence.** When reviewing your own work, pass the actual artifact as `--context`
  so the council checks claims against the source, not from memory (it will reject false accusations
  *and* confirm real overclaims).
- **Mirror corrections everywhere.** If it makes you change a claim, change it identically across the
  repo, the video, and any live pitch — an adversarial judge filets inconsistencies.
- Save the transcript (`--json`) as an audit trail; for a BGI/safety audience, the self-correction
  is itself the contribution.

## Notes
- Long prompts are piped to `claude -p` via UTF-8 stdin (avoids the Windows argv length cap and
  cp1252 encoding errors on arrows/em-dashes).
- Calls run concurrently; the panel is as fast as its slowest family per round.
- Distinct from `/council` (3 Claude-only agents, operator/skeptic/strategist). Use this when you
  specifically want **cross-provider** diversity.
