# Ops Journal

Purpose: preserve decisions, rationale, and context for **post-migration**
operation of the containerized Rowan host.

[`migration-journal.md`](./migration-journal.md) covers the Feb 2026 move off the
legacy host and is closed — its final entry declares the migration complete and
freezes the baseline. Everything after that baseline (upgrades, model changes,
hardening, incidents) belongs here.

## Journal rules
- Log entries are chronological and dated.
- Each decision records rationale and implications.
- Open questions remain explicit until resolved.

## Entry template
- Date:
- Context:
- Decision:
- Rationale:
- Tradeoffs:
- Follow-ups:

## Entries

### 2026-07-20 — OpenClaw 2026.3.28 → 2026.7.1
- Context: Four months and several minors behind stable. No forcing incident;
  drift itself was the risk.
- Decision: Upgrade in place, but only after dry-running `openclaw config
  validate` from the new image against a *copy* of the live config dir.
- Rationale: A multi-minor jump across a strict config schema can fail on
  unrecognized keys, and the release notes are not a reliable inventory of what
  moved. The dry-run is cheap and runs against a copy, so it cannot hurt prod.
- Tradeoffs: Extra step in the runbook; needs a scratch dir under `/Users/rrao`
  because `/tmp` is not in Docker Desktop's shared paths on macOS.
- Follow-ups: Dry-run step is now mandatory in
  [`runbooks/openclaw-upgrade.md`](../runbooks/openclaw-upgrade.md).

**What the dry-run caught:** Slack was externalized from a bundled channel to an
`@openclaw/slack` npm plugin somewhere between 3.28 and 7.1, with no mention in
the release notes or CHANGELOG. 7.1 happened to auto-install it into
`~/.openclaw/npm/projects/` (inside the config mount, so it persists), meaning a
blind upgrade would have survived — but by luck, not by knowledge. Recorded
because the *next* externalization may not auto-install.

**Also corrected:** the March 2026 upgrade log claimed migrations had run. They
had not — `lastTouchedVersion` had been stuck at `2026.2.21` the entire time.
7.1 did run them (`lastTouchedVersion` now `2026.7.1`, `update-check.json`
archived as a `.migrated` sidecar). Backups were widened from `openclaw.json`
alone to the whole config dir as a result: upgrades migrate cron and Memory Core
state into SQLite, so the JSON by itself is not a rollback.

### 2026-07-20 — Primary model → GPT-5.6 Luna
- Context: Agent was on a 5-series mid-tier daily driver chosen in March, with a
  four-deep same-provider fallback chain. GPT-5.6 (Sol / Terra / Luna) had since
  shipped.
- Decision: Primary `openai/gpt-5.6-luna`; fallbacks `openai/gpt-5.6-terra` then
  `anthropic/claude-sonnet-5`.
- Rationale: Luna is the cheapest and fastest tier of the 5.6 family
  ($1/$6 per 1M vs Sol's $5/$30), aimed at latency-sensitive work where
  Sol-grade reasoning is overkill — which describes most of what Rowan does
  (Slack turns, cron check-ins, routine tool calls). The chain then **escalates**
  on failure: Terra is the stronger middle tier, and Sonnet 5 is deliberately
  **cross-provider**. The old chain was four OpenAI models deep, so a single
  OpenAI outage or auth failure took out every fallback at once.
  `openclaw security audit` independently flagged the old chain via
  `models.weak_tier`.
- Tradeoffs: Luna will lose to Sol on genuinely hard reasoning. Accepted: the
  failure mode is a visibly worse answer on a rare task, not an outage, and
  escalation is a one-line model switch when it matters.
- Follow-ups: None open. Cost table refreshed in
  [`reference/model-cost-comparison.md`](../reference/model-cost-comparison.md).

**Trap worth remembering:** the bare `gpt-5.6` alias routes to **Sol**, not Luna.
Since Sol is 5x Luna's price, naming the family without the variant silently
buys the flagship. Always write the variant explicitly.

### 2026-07-20 — Credentials directory hardening
- Context: `openclaw security audit` returned 1 CRITICAL —
  `fs.credentials_dir.perms_writable`. Verified real, not a mount artifact: host
  dir was `drwxrwxrwx` with `-rw-rw-rw-` files, and had been since 2026-02-22.
- Decision: `chmod 700` the dir and `600` the files, **from the host**.
- Rationale: The container cannot `chmod` across a macOS bind mount (EPERM), so
  OpenClaw's own permission-hardening pass can never self-heal this. It has to be
  done host-side or not at all. This also explains the recurring
  `[state/db] skipped permission hardening ... EPERM` log lines, which had been
  dismissed as cosmetic — they share a root cause with the CRITICAL.
- Tradeoffs: Host-side fix is not declarative; a fresh runtime dir would
  reintroduce it. `scripts/prepare-runtime-dirs.sh` should set these modes.
- Follow-ups: Audit went 1 critical → 0. Remaining 4 warnings are the Control-UI
  -via-tunnel set (`dangerouslyAllowHostHeaderOriginFallback`, empty
  `gateway.trustedProxies`) plus unpinned plugin specs — deferred, see below.

### 2026-07-21 — Post-reboot verification
- Context: Deliberate reboot of mino after the upgrade, to prove the new stack
  survives a cold start rather than only a `compose up`.
- Decision: Treat this as the acceptance test for the upgrade. Nothing is
  considered done until it comes back clean unattended.
- Rationale: An upgrade that only works on a warm host is a latent outage.
- Tradeoffs: None.
- Follow-ups: None. Result below.

All four containers returned healthy unattended under `restart: unless-stopped`;
no manual intervention. Slack reconnected ~1s after the gateway. Cron survived
the SQLite migration. Credentials perms survived (host-side, so persistent). All
three repos clean and identical to origin on both machines.

Two assumptions upgraded to verified facts:
- **Migrations genuinely ran** — `lastTouchedVersion` is `2026.7.1`, versus the
  `2026.2.21` it had been stuck at.
- **The EPERM chmod warnings are benign** — previously called cosmetic on
  reasoning alone. The state SQLite files are already `-rw-------`; OpenClaw
  simply cannot *set* perms across the bind mount, and the perms it wants are
  already in place. No action needed.

Unrelated to the stack, both needing manual attention after the reboot:
Tailscale required a restart, and the CDP browser profiles had to be relaunched.
Worth folding into a host-reboot checklist if it recurs.

### 2026-12-06 — OpenClaw retired; this repo closes
- Context: rowan-apps RA-33 retired OpenClaw. Backup taken 2026-11-25; the X
  and LinkedIn Chromes moved to launchd agents from rowan-apps, profiles under
  `~/rowan-browser/`; the stack was stopped 2026-11-26 and removed 2026-12-04.
- Decision: rowan-apps carries mino's host ops. `scripts/diagnose-mino-net.sh`
  and the port-exhaustion lessons moved to `packages/pipelines/ops/`; the
  browser launchers to `packages/pipelines/ops/browser/`. Slack stays for
  pipeline alerts through the Rowan app's bot token.
- Follow-ups: the operator revokes the gateway token, the Slack app-level
  token, the Brave key, the tunnel and its DNS record (RA-33 step 8). The open
  items below lapse with the stack.

## Open items

Carried forward, none blocking:

| Item | Detail | Why deferred |
|------|--------|--------------|
| Control UI origin fallback | `gateway.controlUi.dangerouslyAllowHostHeaderOriginFallback=true`; should be disabled with explicit `allowedOrigins` | Needs the cloudflared tunnel hostname and a login test to close without locking ourselves out |
| Empty `gateway.trustedProxies` | Local-client checks spoofable if Control UI is proxied | Same change window as above; low risk while `gateway.bind` is loopback |
| Unpinned plugin specs | `@openclaw/slack`, `@openclaw/brave-plugin` install unpinned | Supply-chain hygiene; pin once versions have settled |
| Vestigial state mount | `openclaw-state -> /var/lib/openclaw` is mounted but empty; real state lives under the config mount | Harmless; tidy on next compose edit |
| Backup pruning | 89M config backup + cached 3.28 image | Keep until 7.1 has a few clean days behind it |
