# Changelog

Notable changes to this personal operations playbook.

## 2026-12-06 — retired
- OpenClaw removed from mino (rowan-apps RA-33). Host ops moved to rowan-apps `packages/pipelines/ops/`; this repo is kept as history.

## [Unreleased]
### Added
- Baseline runbooks and runtime templates for migrating OpenClaw from user-session execution to containerized hosting on Mac mini.
- Upgrade runbook: dry-run `config validate` against the new image before touching prod, and a `security audit` step.
- `docs/journal/ops-journal.md` — post-migration ops decision journal. The migration journal is closed at its 2026-02-22 baseline; upgrades, model changes, hardening and incidents now land here.

### Changed
- OpenClaw upgraded 2026.3.28 → 2026.7.1; Slack now an external `@openclaw/slack` plugin; primary model → `openai/gpt-5.6-luna`, fallbacks `gpt-5.6-terra` then `claude-sonnet-5` (cross-provider, so one provider outage cannot take out the whole chain).
- Upgrade backups widened from `openclaw.json` to the whole config dir — upgrades migrate cron and Memory Core state.
- Refreshed `docs/reference/model-cost-comparison.md` with the GPT-5.6 family; it had gone stale in March and was still naming `gpt-5-mini` as the live primary.
- Verified the whole stack across a deliberate mino reboot: all four containers returned healthy unattended, Slack reconnected, cron and credentials perms survived.

### Fixed
- OpenClaw credentials dir was world-writable (777) since 2026-02-22; hardened to 700/600. Must be fixed host-side — the container cannot `chmod` across a macOS bind mount, so it never self-heals.
