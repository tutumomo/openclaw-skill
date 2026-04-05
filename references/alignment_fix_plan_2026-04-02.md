# openclaw-skill Alignment Fix Plan

**Date:** 2026-04-02
**Basis:** `references/alignment_audit_2026-04-02.md`
**Goal:** Bring `openclaw-skill` closer to the latest OpenClaw official documentation baseline without changing the original skill content yet.

---

## Priority 0 — Do not modify yet

These areas are currently informational only and should remain untouched until a second-pass review confirms the exact official semantics:
- Core `SKILL.md` narrative structure
- Any user-facing wording that is already broadly correct
- Existing reference file names unless a clear doc mismatch is found

---

## Priority 1 — Verify manifest and discovery behavior

### Target files
- `references/skills.md`
- `SKILL.md`

### What to verify
- Whether `openclaw.plugin.json` is still the correct mandatory manifest gate for all skill directories
- Whether YAML frontmatter in `SKILL.md` is still required for tool extraction
- Whether agent skill loading precedence and `skills.load.extraDirs` semantics are current

### Why this matters
If the discovery model changed, the skill may be technically present but not actually loadable in the intended way.

---

## Priority 2 — Verify config schema parity

### Target files
- `references/config_reference.md`
- `references/gateway_ops.md`
- `references/install.md`
- `references/clawhub.md`

### What to verify
- `gateway` section behavior and restart/reload semantics
- `channels` and multi-account semantics
- `agents.defaults` / sandbox / heartbeat / compaction settings
- `tools.exec` / `tools.fs` / `tools.web` semantics
- `skills.entries.*` / `env` / `apiKey` semantics
- any new official fields introduced after 2026.3.31

### Why this matters
The skill is only fully aligned if it describes the same config model that the gateway actually enforces.

---

## Priority 3 — Verify CLI command parity

### Target files
- `references/exec.md`
- `references/exec_approvals.md`
- `references/skills.md`
- `references/gateway_ops.md`
- `references/clawhub.md`
- `references/remote_access.md`
- `references/heartbeat.md`

### What to verify
- Whether each listed command still exists
- Whether flags and subcommands have changed
- Whether any commands have been renamed or split
- Whether examples still match current behavior

### Why this matters
A docs skill is only useful if its command examples are current.

---

## Priority 4 — Verify metadata completeness

### Target files
- skill root (`SKILL.md`, `_meta.json` if required)
- `references/skills.md`

### What to verify
- Whether `_meta.json` is mandatory for this installation type
- Whether the local skill packaging convention requires a metadata file
- Whether the skill should be treated as bundled, managed/local, or workspace-scoped

### Why this matters
Without reliable metadata, update detection and sync logic may be inaccurate.

---

## Priority 5 — Align local operational notes

### Target files
- `references/alignment_audit_2026-04-02.md`
- `references/alignment_fix_plan_2026-04-02.md`
- relevant troubleshooting docs if mismatches are found

### What to do
- Record confirmed mismatches here before editing the skill itself
- Keep change history separate from source docs
- Use this plan as the staging area for later real edits

---

## Recommended next step sequence

1. Compare `references/skills.md` against the latest official docs
2. Compare `references/config_reference.md` against the latest official docs
3. Cross-check CLI command lists in `references/*.md`
4. Confirm metadata requirements (`_meta.json`, manifest, loader behavior)
5. Only then decide whether actual skill content should be edited

---

## Current status

- **Audit complete**: yes
- **Fix plan created**: yes
- **Skill content modified**: no
- **Official parity proven**: no

---

## Working principle

Do not patch the skill blindly. Verify the current official semantics first, then edit the smallest necessary scope.
