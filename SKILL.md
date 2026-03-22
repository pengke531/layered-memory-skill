---
name: layered-memory-skill
description: 自我进化 AI Agent 系统。基于真实项目调研（everything-claude-code 97k⭐、deer-flow 34k⭐），实现分层记忆 + 自动技能进化 + 验证回路 + Enforcement 机制。
---

# Layered Memory Skill — Self-Evolving Agent System

> **Version**: 3.0  
> **Based on**: Real GitHub research — everything-claude-code (97k⭐), deer-flow (34k⭐), browser-use  
> **Core**: Self-evolution is the engine, memory is the foundation

---

## Overview

This skill implements a self-evolving AI agent system built from analyzing the world's most successful agent projects. It combines **layered memory** (context efficiency) with **self-evolution** (continuous improvement from every session), wrapped in **enforcement** (no perfunctory behavior allowed).

The core insight from research: the best agent systems don't just store memory — they automatically extract successful patterns and evolve them into reusable skills.

---

## Research Findings — What Real Projects Actually Do

### everything-claude-code (97k stars, Anthropic Hackathon Winner)
**Self-evolution mechanism**:
- Auto-extract patterns from sessions → convert to reusable skills
- Skill evolution foundation: verified successes become new skills
- Session hooks: automatic context save/load across sessions (SQLite state store)
- Continuous learning: patterns from 10+ months daily real usage
- Token optimization: system prompt slimming, model routing
- Verification loops: deterministic harness audit scoring, pass@k metrics
- Security scanning: AgentShield integration (1282 tests, 102 rules)

### deer-flow (34k stars, #1 GitHub trending Feb 2026)
**Architecture**:
- Long-term memory + skills + subagents in one harness
- Context engineering: layered context management
- Sub-agent orchestration for multi-step tasks
- Modular skill system (extensible by design)
- Sandbox isolation for file system operations

### Common Patterns Across Top Projects
1. **Skills as the evolution unit** — successful patterns become skills
2. **Session persistence** — context survives between sessions
3. **Verification loops** — nothing counts as done until verified
4. **Incremental improvement** — each session improves the system
5. **Sub-agent orchestration** — complex tasks split across specialized agents

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Self-Evolution Engine (CORE)                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Pattern Extractor: successful completions → skills  │    │
│  │ Skill Repository: versioned, testable skills       │    │
│  │ Verification Loop: pass@k metrics, audit scoring   │    │
│  │ Enforcement: no perfunctory behavior allowed       │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│  Layered Memory (Foundation)                                │
│  L0: MEMORY.md (master index)                              │
│  L1: memory/*.md (user/tech/project/lessons)               │
│  L2: memory/YYYY-MM-DD.md (daily logs)                     │
│  L3: knowledge/ (detailed docs, blueprints)                │
│  L4: evidence/ (raw traces, tool outputs)                  │
├─────────────────────────────────────────────────────────────┤
│  Temperature Zones (loading strategy)                       │
│  Hot ≤7d: L0-L2 | Warm 7-30d: L2-L3 | Cold >30d: L3-L4  │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Evolution Engine

### How It Works

```
Every Task Completion
  │
  ├─→ [Was it successful?]
  │     │
  │     ├─ YES → Extract pattern → Add to Skill Repository
  │     │           Update memory (L1-L2)
  │     │           Update evidence (L4)
  │     │
  │     └─ NO → Classify failure → Add to Failure Taxonomy
  │               Update guardrails
  │               Trigger Self-Correction if needed
  │
  └─→ Verification Loop runs automatically
        │
        ├─ Pass → Skill becomes available for reuse
        └─ Fail → Skill flagged, needs rework
```

### Skill Evolution Protocol

**Trigger**: A task is completed successfully with verifiable output.

**Step 1 — Pattern Extraction**
Ask: What made this task succeed?
- What approach worked?
- What context/flags/steps were essential?
- What can be abstracted into a reusable template?

**Step 2 — Skill Creation**
- Create `skills/[pattern-name]/SKILL.md`
- Include: what it does, when to use, success criteria, examples
- Include: test/validation case

**Step 3 — Verification**
- Run enforcement_validator.py
- Pass all checks before committing

**Step 4 — Repository Update**
- Add to skill index
- Update MEMORY.md reference
- Increment skill version

### Verification Loop

**Based on**: everything-claude-code's harness audit scoring

**Audit dimensions**:
1. **Completeness** — all承诺 items delivered
2. **Correctness** — output meets success criteria
3. **Efficiency** — no wasted steps or redundant work
4. **Documentation** — code/docs have meaningful content
5. **Learning** — new patterns extracted and stored

**Pass threshold**: 4/5 for skill-worthy; 2/5 for acceptable but not reusable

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

### Temperature Zones

| Zone | Time | Layers | Notes |
|------|------|--------|-------|
| Hot | ≤7 days | L0-L2 | Frequent access |
| Warm | 7-30 days | L2-L3 | On-demand |
| Cold | >30 days | L3-L4 | Archive only |

### Memory Writing Rules

- **Daily**: Write raw log to `memory/YYYY-MM-DD.md`
- **Weekly**: Extract key decisions → update L1 files
- **On success**: Extract pattern → create/update skill
- **On failure**: Classify → update failure taxonomy
- **L0**: Index only, never raw content

---

## Enforcement Mechanism

### Pre-Commit Checklist (5/5 required)

```
Before git commit:
[ ] 1. Real content (not skeleton docs)
[ ] 2. README complete (Overview + Architecture + Usage + Files + License)
[ ] 3. Related files complete (SKILL.md → README → examples → tests)
[ ] 4. Tests/validation exists (not optional)
[ ] 5. User confirmed (or explicitly not needed)

2+ items failed → BLOCK commit
```

### Perfunctory Behavior Detection

| Type | Signal | Action |
|------|--------|--------|
| Skeleton documentation | Headers only, no content | Block or complete |
| Untested features | Claims completion, no verification | Block until tested |
| Unconfirmed changes | Commit without user sign-off | Revert, then confirm |
| "Basically done" hedging | Vague language instead of specifics | Complete or quantify |
| Skipped steps | Missing verification/confirmation | Complete missing step |
| Repeated failures | Same failure 3+ times | Trigger Self-Correction |

### Self-Correction Protocol

**Trigger conditions** (any one):
- Post-task audit score ≤ 10/25
- Same failure type 2+ times
- User explicitly dissatisfied
- Systematic pattern of skipped steps

**Steps**:
1. **Acknowledge** — specific, not generic ("README was truncated" not "sorry")
2. **Root cause** — not symptom ("rushed due to time pressure" not "network was slow")
3. **Fix** — one concrete action, immediately
4. **Verify** — confirm the fix works
5. **Record** — write to `memory/经验教训.md`

---

## Skill Template

Every evolved skill must have:

```markdown
---
name: [skill-name]
description: [what this skill does, when to use it]
---

# [Skill Name]

## What This Skill Does
[Clear description]

## When To Use
[Specific trigger conditions]

## Success Criteria
[How to know if it worked]

## How It Works
[Step-by-step process]

## Examples
[At least one real example]

## Anti-Patterns
[When NOT to use this skill]

## Evolution Log
- YYYY-MM-DD: Created from [task name] — [what was extracted]
```

---

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | This file — core specification |
| `README.md` | Full documentation |
| `research/github-analysis.md` | Real GitHub project analysis (this) |
| `examples/loading-example.md` | 5 loading scenarios |
| `examples/skill-evolution-example.md` | How patterns become skills |
| `tests/validation-cases.md` | 8 test cases |
| `tests/enforcement-test.md` | Enforcement mechanism tests |

---

## Research Sources

- [everything-claude-code](https://github.com/affaan-m/everything-claude-code) — 97k stars, skill evolution, session persistence
- [deer-flow](https://github.com/bytedance/deer-flow) — 34k stars, memory + skills + subagents
- [browser-use](https://github.com/browser-use/browser-use) — agent harness with skills
- [TradingAgents](https://github.com/TauricResearch/TradingAgents) — multi-agent framework
