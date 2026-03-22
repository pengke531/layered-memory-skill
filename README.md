# Layered Memory System — OpenClaw Skill

A production-ready layered memory architecture for AI agents, designed to balance memory completeness with context efficiency.

## What It Does

Implements an L0–L4 layered memory system with temperature zones (hot/warm/cold), enabling agents to load memory on-demand rather than drowning in irrelevant history.

## Architecture

```
L0: Master Index (MEMORY.md)
    ↓ [on domain match]
L1: Domain Indexes (user, tech, projects, lessons)
    ↓ [on task match]
L2: Daily Logs + Topic Summaries
    ↓ [on complex task]
L3: Detailed Records + Design Docs
    ↓ [on audit only]
L4: Raw Evidence (conversations, tool outputs, external fetches)
```

See `SKILL.md` for the complete specification.

## Quick Start

1. Copy this directory into your OpenClaw skills directory
2. Follow the loading sequence in `SKILL.md`
3. Use the decision tree to determine how deep to load

## Files

```
layered-memory-skill/
├── SKILL.md                      # Core skill specification
├── README.md                     # This file
├── LICENSE                      # MIT License
├── examples/
│   └── loading-example.md        # 5 real loading scenarios
└── tests/
    └── validation-cases.md        # 8 test cases
```

## Temperature Zones

- **Hot** (≤7 days): Active projects → L0–L2
- **Warm** (7–30 days): Recent past → L2–L3
- **Cold** (>30 days): Archival → L3–L4

## Decision Tree

```
Simple task?       → L0 only
Project task?      → L0 → L1 → L2
Complex task?      → L0 → L1 → L2 → L3
Audit / dispute?   → May access L4
```

## License

MIT — free to use, modify, and distribute.
