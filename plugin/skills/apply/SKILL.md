---
name: apply
description: Show how to compose the DistComputeSys2 overlay into the current project with System2's /system2:compose. Checks for System2 1.4+ and for leftover 1.0 patches; does not modify any files.
argument-hint: ""
---

# /distcompute:apply — Compose the Distributed Computing Overlay

DistComputeSys2 2.x is a System2 overlay. System2's `/system2:compose` validates and applies it;
this skill only checks prerequisites and prints the commands. It never edits files, and it cannot
run `/system2:compose` for the user (that skill is user-invoked only).

## Steps

1. **Locate the overlay.** Set `OVERLAY` to the first of these that contains `system2.overlay.json`:
   - `~/.claude/plugins/marketplaces/kwehden-DistComputeSys2/plugin/overlay` (preferred: this path
     stays stable across plugin upgrades, so `/system2:compose --from-lock` keeps working)
   - `${CLAUDE_PLUGIN_ROOT}/overlay`

   Expand `~` to the user's home directory so the printed path is absolute.

2. **Check System2 supports overlays.** Look for a System2 plugin install that contains
   `skills/compose/SKILL.md` (for example under `~/.claude/plugins/cache/*/system2/*/`).
   If none exists, tell the user: "DistComputeSys2 2.x requires System2 1.4.0 or later with
   `/system2:compose`. Install or update System2, then re-run `/distcompute:apply`." and stop.

3. **Check for leftover 1.0 patches.** DistComputeSys2 1.0 edited agent files in place. Search the
   System2 agent files (`agents/*.md` in the System2 install from step 2, plus `.claude/agents/` and
   `plugin/agents/` in the project) and the project's `CLAUDE.md` for any of these sentinels:
   `Bounded context identification`, `Domain-Driven Design guardrails`, `Domain model integrity (DDD)`,
   `Domain-driven implementation discipline`, `Domain Model Sketch`, `Domain-first boundaries`.

   If any match, list the files and warn: "These files still contain DistComputeSys2 1.0 patches.
   Composing the overlay on top would duplicate the guidance. Reinstall the System2 plugin to restore
   its agent files, and remove the distcompute bullets from your `CLAUDE.md`, before composing."

4. **Print the commands** with the resolved absolute `OVERLAY` path:

   ```
   /system2:compose --dry-run <OVERLAY>
   /system2:compose <OVERLAY>
   ```

   Also mention:
   - Remove later with `/system2:compose --uninstall distcompute`.
   - Reuse across projects with `/system2:compose create distcompute <OVERLAY>`, then
     `/system2:compose --profile distcompute`.
   - Composition writes `.system2/claude-code/orchestrator.md`, `.system2/overlays/distcompute/`, and
     `spec/overlay-manifest.lock`; it never modifies `CLAUDE.md`. Run `/system2:run <task>` to use it.
