# 🔨 FORGE — AI Game Development Studio

> Where AI agents hammer out games.

Früher Entwurf, Februar 2026 / Early draft, February 2026: architecture sketch only, no implementation. Kept as the starting point of a series of iterations.

FORGE is an architecture sketch of a multi-agent game-development studio, related to Hive. Orchestration, agents, and shared infrastructure sit outside this repository. Public clean-room: [hive-showcase-public](https://github.com/EtroxTaran/hive-showcase-public).

## What is FORGE?

The sketch describes roles that would collaborate on games.

- 🎮 Planned roles for game-development disciplines
- 🏗️ Unreal Engine 5.5+ is the intended primary engine in the sketch (Godot as an alternative)
- 🧠 Monitoring, a knowledge base, and a consensus engine are ideas noted next to Hive, not components in this repo
- 🔄 The sketch notes a path from concept toward live service, with no implementation

## Planned roles

Planned roles in the February 2026 sketch. The rows below are the design, not a running roster.

| Label | Planned role | Focus |
|-------|--------------|-------|
| F1-COMMAND | Producer | Project management, coordination |
| F2-PRODUCT | Game Designer | Game concept, mechanics, GDD |
| F3-ARCHITECT | Technical Architect | Engine architecture, ECS, networking |
| F4-GAMEPLAY | Gameplay Programmer | Player mechanics, AI, UI |
| F5-ENGINE | Engine Programmer | C++ core, rendering, physics |
| F6-PIPELINE | Build Engineer | Asset pipeline, CI/CD, packaging |
| F7-QA | Quality Assurance | Testing, playtesting, profiling |
| F8-SECURITY | Security + Anti-Cheat | Server authority, anti-cheat |
| F9-LIVEOPS | LiveOps Engineer | Game servers, matchmaking, updates |
| F10-DOCS | Documentation | GDD, technical docs, postmortems |
| F11-REVIEW | Code Review | Quality gates, review court |
| F12-OBSERVER | Team Coach | Performance monitoring, coaching |
| F13-AUTOMATION | Workflow Automation | Build automation, testing pipelines |
| F14-CHAOS | Chaos Engineering | Stress testing, failure injection |
| F15-ADVOCATE | Devil's Advocate | Challenge decisions constructively |
| F16-PORTING | Platform Engineer | Cross-platform, console cert |
| F17-LEVELDESIGN | Level Designer | Worlds, scripting, lighting |
| F18-NARRATIVE | Narrative Designer | Story, dialogue, quests |
| F19-BALANCE | Balance Designer | Economy, progression, tuning |
| F20-AUDIO | Audio Engineer | Sound, music, spatial audio |

## Relationship to Hive

A relationship diagram from the sketch. It records an intended relationship only.

```
Sketch only
├── HIVE — web/fullstack idea
└── FORGE — game-dev role sketch (Unreal/C++ noted as the intended stack)
```

## Current Status

🚧 **Draft** — February 2026 architecture sketch. No implementation.

## License

TBD

---

*A project by [EtroxTaran](https://github.com/EtroxTaran)*
