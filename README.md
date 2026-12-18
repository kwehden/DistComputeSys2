# DistComputeSys2

A [System2](https://github.com/DeliberateCode/System2) overlay that injects distributed computing guidance into the System2 agent pipeline. Composed from three pillars:

1. **Domain-Driven Design (DDD)** — where to draw boundaries
2. **Pike's 5 Rules of Programming** — whether complexity is justified
3. **The Reactive Manifesto** — what properties boundaries must exhibit

## Problem

LLMs (including Claude) bias toward transactional, database-centric architectures. They default to shared databases as integration layers, synchronous RPC everywhere, and monolithic designs that fail to scale. Naive correction produces the opposite problem: over-engineered distributed systems for systems that don't need them.

This overlay corrects both failure modes by injecting guidance at every stage of the System2 pipeline — from context framing through requirements, architecture, implementation, and code review.

## Prerequisites

This is an **overlay** for [System2](https://github.com/DeliberateCode/System2) **1.4.0 or later**. It is applied with System2's `/system2:compose`, so System2 must be installed first.

### What is System2?

[System2](https://github.com/DeliberateCode/System2) is a Claude Code plugin that provides a structured multi-agent engineering workflow with quality gates:

```
Scope → Context → Requirements → Design → Tasks → Implementation → Verification → Ship
```

It installs 13 specialized subagents (spec-coordinator, requirements-engineer, design-architect, executor, code-reviewer, etc.), validation hooks, file-access allowlists, and an orchestrator started explicitly with `/system2:run`. Overlays extend that workflow through a declarative `system2.overlay.json` manifest instead of edits to System2 or `CLAUDE.md`.

### Install System2 (if not already installed)

```
/plugin marketplace add DeliberateCode/System2
/plugin install system2@system2-marketplace
```

Restart Claude Code. No per-project initialization is required.

---

## Installation

### Step 1: Add the marketplace

```
/plugin marketplace add kwehden/DistComputeSys2
```

This registers the GitHub repo as a plugin source. Claude Code clones it to `~/.claude/plugins/marketplaces/kwehden-DistComputeSys2/` and reads `.claude-plugin/marketplace.json` to discover available plugins.

### Step 2: Install the plugin

```
/plugin install distcompute@kwehden-DistComputeSys2
```

This installs the `/distcompute:apply` helper skill and the overlay. Restart Claude Code (or run `/reload-plugins`) so the skill is available.

### Step 3: Compose the overlay

In your project, run:

```
/distcompute:apply
```

It checks that System2 supports overlays, warns about leftover 1.0 patches, and prints the compose commands with the overlay's absolute path. It does not modify files. Then run the printed commands to preview and apply:

```
/system2:compose --dry-run <OVERLAY>
/system2:compose <OVERLAY>
```

`<OVERLAY>` is the absolute path to `~/.claude/plugins/marketplaces/kwehden-DistComputeSys2/plugin/overlay` (the composer does not expand `~`). Use that marketplace path rather than the versioned plugin cache path: `spec/overlay-manifest.lock` records the source path, and the marketplace path survives plugin upgrades, so `/system2:compose --from-lock` keeps working.

`/system2:compose` validates the manifest, shows a preview, asks for approval, and then writes:

- `.system2/claude-code/orchestrator.md` — the System2 workflow plus distcompute's principles, required spec sections, and agent guidance
- `.system2/overlays/distcompute/` — local copies of the guidance files
- `spec/overlay-manifest.lock` — composition state

It never modifies `CLAUDE.md` or System2's agent files. Start a workflow with `/system2:run <task>`.

### Reuse across projects

Save the overlay as a System2 profile once, then activate it by name:

```
/system2:compose create distcompute <OVERLAY>
/system2:compose --profile distcompute
```

### Update or remove

```
/system2:compose --from-lock              # recompose after updating System2 or this plugin
/system2:compose --uninstall distcompute  # remove the overlay from this project
```

### What gets composed

| Target | Contribution | What's Added |
|--------|-------------|-------------|
| Orchestrator | Operating principles | Three-pillar principles (inlined) |
| spec-coordinator | `style_requirements` | Domain/scale assessment, polysemy and numeric-scale style rules, domain/distribution constraints template |
| requirements-engineer | `guardrails` | DDD + distributed guardrails, anti-proscriptive rules, scale-appropriate specification |
| design-architect | `design_constraints` | Bounded contexts, aggregates, ACLs, simplicity budget, reactive boundaries, alternatives template |
| code-reviewer | `review_criteria`, `surface_area_delta` | DDD checklist, future-change probes, surface-area delta items |
| executor | `implementation_discipline` | Domain-driven implementation discipline |
| spec/context.md | Required sections | Domain Model Sketch; Communication & Scale Intent |
| spec/requirements.md | Required section | Consistency & Domain Boundaries |
| spec/design.md | Required sections | Bounded Contexts & Context Map; Communication Topology |

Agent guidance is delivered the System2 overlay way: the composed orchestrator carries a one-line summary per agent and points the agent at the full guidance file in `.system2/overlays/distcompute/` when delegating.

### Verifying installation

```bash
grep "distcompute@2.0.0" .system2/claude-code/orchestrator.md
grep "Domain-first boundaries" .system2/claude-code/orchestrator.md
grep -c "from distcompute" .system2/claude-code/orchestrator.md   # agent guidance + spec sections
grep '"distcompute"' spec/overlay-manifest.lock
```

`/system2:doctor` also reports overlay drift.

---

## Migrating from 1.0

DistComputeSys2 1.0's `/distcompute:apply` patched `CLAUDE.md` and System2's agent files in place — including System2's shared plugin cache when no project-local agents existed, which affects every project. Before composing 2.0:

1. Reinstall System2 to restore its agent files:
   ```
   /plugin uninstall system2@system2-marketplace
   /plugin install system2@system2-marketplace
   ```
   If you copied agents into a project (`.claude/agents/` or `plugin/agents/`), restore those files from System2 as well.
2. Remove the distcompute bullets (starting at "Domain-first boundaries") from your project `CLAUDE.md`, along with any legacy System2 persona (see System2's migration guide).
3. Compose the overlay as in Step 3.

`/distcompute:apply` detects leftover 1.0 patches and lists the files to clean up. The 1.0 `--phase` option is gone: the overlay composes as a unit.

---

## How It Works

### Plugin Structure

```
DistComputeSys2/
├── .claude-plugin/
│   └── marketplace.json        # Marketplace discovery (required for /plugin marketplace add)
├── plugin/
│   ├── .claude-plugin/
│   │   └── plugin.json         # Plugin manifest (declares name, skills path)
│   ├── overlay/                # The System2 overlay
│   │   ├── system2.overlay.json
│   │   └── contributions/
│   │       ├── orchestrator/principles.md
│   │       └── agents/         # spec-coordinator, requirements-engineer, design-architect,
│   │                           # code-reviewer-review, code-reviewer-surface, executor
│   └── skills/
│       └── apply/
│           └── SKILL.md        # /distcompute:apply — prints the compose commands
├── docs/
│   ├── sources.md              # Full source material (Pike, Reactive, DDD)
│   └── anti-bias-analysis.md   # Both failure modes + self-test indicators
├── README.md
└── LICENSE
```

### How composition works

1. `/plugin marketplace add` and `/plugin install` place the overlay on disk; nothing is applied yet.
2. `/system2:compose <overlay>` reads `system2.overlay.json`, validates it against System2's overlay schema and anchor map, scans content for prompt-injection patterns, and previews the result.
3. On approval, System2 writes the composed orchestrator, a local copy of the overlay content, and the lock file.
4. `/system2:run` loads `.system2/claude-code/orchestrator.md` when the lock is current, so the guidance applies only inside System2 workflows.

---

## Three Pillars Composition

```
DDD says:     "Here is where the boundaries are"
              (domain language change, aggregate lifecycle)

Pike says:    "Here is whether each boundary is justified"
              (measured scale, actual complexity needs)

Reactive says: "Here is what the justified boundaries must do"
              (message-driven, resilient, elastic, responsive)
```

- Without DDD: boundaries are drawn by infrastructure enthusiasm
- Without Pike: every boundary gets full distributed treatment regardless of load
- Without Reactive: justified boundaries lack specification of runtime properties

## Source Principles

### Pike's 5 Rules
1. Bottlenecks occur in surprising places — don't optimize without measurement
2. Measure before tuning
3. Fancy algorithms are slow for small n
4. Use simple algorithms and simple data structures
5. Data dominates — right data structures make algorithms self-evident

### Reactive Manifesto (v2.0)
- **Responsive**: timely responses with reliable upper bounds
- **Resilient**: responsive in failure via containment, isolation, delegation
- **Elastic**: responsive under load via sharding, no central bottlenecks
- **Message-Driven**: async message-passing, back-pressure, flow control

### Domain-Driven Design
- **Bounded Contexts**: divide where ubiquitous language changes
- **Aggregates**: smallest consistency unit, transactions don't cross boundaries
- **Context Maps**: relationship patterns between contexts drive integration
- **Anti-Corruption Layers**: translate at alien model boundaries

## Anti-Bias Self-Check

| Failure Mode | What It Looks Like | Correction |
|---|---|---|
| Transactional bias | Shared DB, sync RPC everywhere, no failure isolation | Reactive + DDD context separation |
| Distributed enthusiasm | 9 services for 50 events/day, circuit breakers on hourly calls | Pike Rules 3-4 + DDD aggregate sizing |

## When NOT to Use

- Single-process CLI tools or libraries with no integration boundaries
- CRUD web apps with a single database and no external system integration
- Teams < 2 people who will never operate more than one deployment unit

## Author

Karl Wehden — Karl@Wehden.com

## License

MIT
