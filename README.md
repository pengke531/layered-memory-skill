# Layered Memory Skill — Self-Evolving AI Agent System

> **Version**: 3.0  
> **Based on**: Real GitHub research — everything-claude-code (97k⭐), deer-flow (34k⭐)  
> **Core**: Self-evolution is the engine, memory is the foundation

---

## Overview

A self-evolving AI agent system that combines layered memory with automatic skill evolution. Built from analyzing the world's most successful agent projects, this skill implements what actually works in production agent systems — not theoretical frameworks.

**What it does**: Gives an AI agent the ability to remember efficiently (layered memory) AND improve from every session (self-evolution engine), with enforcement mechanisms that block perfunctory behavior.

**Who it's for**: AI agents running in OpenClaw that need to handle complex multi-session tasks without context overflow, repeated failures, or敷衍 (perfunctory) work.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Self-Evolution Engine (CORE)                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Pattern Extractor: successful completions → skills  │    │
│  │ Skill Repository: versioned, testable skills        │    │
│  │ Verification Loop: pass@k metrics, audit scoring   │    │
│  │ Enforcement: no perfunctory behavior allowed       │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│  Layered Memory (Foundation)                                │
│  L0: MEMORY.md (master index)                              │
│  L1: memory/*.md (user/tech/project/lessons)               │
│  L2: memory/YYYY-MM-DD.md (daily logs)                     │
│  L3: knowledge/ (detailed docs, blueprints)                 │
│  L4: evidence/ (raw traces, tool outputs)                  │
├─────────────────────────────────────────────────────────────┤
│  Temperature Zones                                          │
│  Hot ≤7d: L0-L2 | Warm 7-30d: L2-L3 | Cold >30d: L3-L4   │
└─────────────────────────────────────────────────────────────┘
```

### The Core Insight

The best agent systems (everything-claude-code, deer-flow) don't just store memory — they **automatically extract successful patterns and evolve them into reusable skills**. Every session teaches the system something new.

---

## Self-Evolution Engine

### How Patterns Become Skills

```
Every task completion
  │
  ├─ Successful?
  │   ├─ YES → Extract pattern → Create skill in skills/
  │   │           Update memory (L1-L2)
  │   │           Update evidence (L4)
  │   │
  │   └─ NO  → Classify failure → Update Failure Taxonomy
  │               Trigger Self-Correction if needed
  │
  └─ Verification Loop (automatic)
        ├─ Pass → Skill available for reuse
        └─ Fail → Flagged, needs rework
```

### Skill Template

Every evolved skill follows this structure:

```markdown
---
name: [skill-name]
description: [when to use, what it does]
---

# [Skill Name]

## What This Skill Does
## When To Use
## Success Criteria
## How It Works
## Examples
## Anti-Patterns (when NOT to use)
## Evolution Log
```

---

## Layered Memory System

### Loading Decision Tree

```
Receive task
  → L0 (MEMORY.md) — always, every session
  → Task domain matches? → Load L1 (matched files only)
  → L1 sufficient? → YES: execute / NO: continue
  → Task is project-specific? → Load L2 (daily log + project notes)
  → L2 sufficient? → YES: execute / NO: continue
  → Complex task? → Load L3 (blueprints, detailed docs)
  → Audit/dispute? → May access L4 (raw evidence)
```

### Layer Definitions

| Layer | Name | Content | Load Trigger |
|-------|------|---------|-------------|
| L0 | Master Index | MEMORY.md — index only | Every session (required) |
| L1 | Domain Index | user, tech, projects, lessons | Domain keywords matched |
| L2 | Daily Logs | YYYY-MM-DD.md + topic summaries | Specific project/task |
| L3 | Detailed Docs | blueprints, design docs, rules | Complex tasks |
| L4 | Raw Evidence | traces, tool outputs, research | Audit/dispute only |

### Temperature Zones

| Zone | Time Range | Active Layers | Access Pattern |
|------|-----------|---------------|----------------|
| Hot | ≤7 days | L0-L2 | Frequent, default |
| Warm | 7-30 days | L2-L3 | On-demand |
| Cold | >30 days | L3-L4 | Archive, audit only |

---

## Enforcement Mechanism

### Three-Layer Defense

**Layer 1 — Pre-Commit Checklist (5/5 required)**

```
Before git commit:
[ ] 1. Real content (not skeleton docs)
[ ] 2. README complete (Overview + Architecture + Usage + Files + License)
[ ] 3. Related files complete
[ ] 4. Tests/validation exists
[ ] 5. User confirmed (or explicitly not needed)

2+ items failed → BLOCK commit
```

**Layer 2 — Perfunctory Detection**

| Type | Signal | Action |
|------|--------|--------|
| Skeleton docs | Headers only | Block or complete |
| Untested features | Claims completion, no verification | Block until tested |
| Unconfirmed changes | Commit without user sign-off | Revert, then confirm |
| "基本上" hedging | Vague language | Complete or quantify |
| Skipped steps | Missing verification | Complete missing step |
| Repeated failures | Same failure 3+ times | Trigger Self-Correction |

**Layer 3 — Self-Correction Protocol**

Trigger: score ≤10/25 OR same failure 2+ times OR user不满

Steps: Acknowledge → Root cause → Fix → Verify → Record

---

## Research Foundation

This skill is built from analyzing real GitHub projects:

### everything-claude-code (97k stars)
- **Skill evolution**: auto-extract patterns → reusable skills
- **Session persistence**: SQLite state store, hooks
- **Verification loops**: deterministic audit scoring
- **Token optimization**: system prompt slimming
- **997 internal tests** passing

### deer-flow (34k stars, #1 trending Feb 2026)
- **Memory + skills + subagents** in one harness
- **Context engineering**: layered context management
- **Sub-agent orchestration** for complex tasks
- **Sandbox isolation** for file operations

### browser-use
- **SKILL.md as standard skill format**
- **Agents.md integration**
- **Template-based initialization**

---

## Usage

### Activating the Skill

```
Every session:
  1. Read MEMORY.md (L0)
  2. Match task to L1 domain files
  3. Load L2 for project-specific tasks
  4. Load L3 for complex tasks (on demand)
  5. Access L4 only for audits

After every task:
  6. Run Post-Task Review
  7. Extract pattern if successful
  8. Classify failure if not
  9. Update relevant memory layer
```

### Pre-Commit Validation

```bash
python skills/self-improvement-enforcement/scripts/enforcement_validator.py <skill-dir>
```

Exit codes: 0 = all pass | 1 = warnings | 2 = serious errors

---

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core specification — architecture, engine, enforcement |
| `README.md` | This file — full documentation |
| `research/github-analysis.md` | Real GitHub project research data |
| `examples/loading-example.md` | 5 scenarios showing layer loading |
| `examples/skill-evolution-example.md` | How patterns become skills |
| `tests/validation-cases.md` | 8 memory system test cases |
| `tests/enforcement-test.md` | 10 enforcement mechanism tests |

---

## Design Principles

1. **Self-evolution is the engine, not a feature** — it's the core differentiator
2. **Memory is layered, not flooded** — index-first, drill down on match
3. **Enforcement over intention** — rules without enforcement are just documents
4. **Skills are the evolution unit** — successful patterns become reusable skills
5. **Verification is mandatory** — nothing counts as done until verified
6. **Evidence over assertion** — all claims backed by research or trace

---

## Relationship to AgentOS v2

This skill implements:
- **L4 Context System** (layered memory)
- **L6 Self-Improvement Engine** (self-evolution)

It can be used standalone or as part of the full [AgentOS v2](https://github.com/pengke531/agentos-v2) system.

---

## License

MIT
