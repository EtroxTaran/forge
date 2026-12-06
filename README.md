# 🔨 FORGE — AI Game Development Studio

> Where AI agents hammer out games.

Früher Entwurf, Februar 2026 / Early draft, February 2026: architecture sketch only, no implementation. Kept as the starting point of a series of iterations.

FORGE is an architecture sketch of a multi-agent game-development studio, related to Hive. Orchestration, agents, and shared infrastructure are planned and not implemented anywhere. Public clean-room: [hive-showcase-public](https://github.com/EtroxTaran/hive-showcase-public).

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
| F1-COMMAND | Producer / Project Director | Project management, coordination |
| F2-PRODUCT | Game Designer | Game concept, mechanics, GDD |
| F3-ARCHITECT | Technical Director | Engine architecture, ECS, networking |
| F4-GAMEPLAY | Gameplay Programmer | Player mechanics, AI, UI |
| F5-ENGINE | Engine Programmer | C++ core, rendering, physics, audio integration |
| F6-PIPELINE | Tools & Pipeline Engineer | Asset pipeline, CI/CD, packaging |
| F7-QA | QA Lead / Playtesting | Testing, playtesting, profiling |
| F8-SECURITY | Security / Anti-Cheat Engineer | Server authority, anti-cheat |
| F9-LIVEOPS | Live Operations Engineer | Game servers, matchmaking, updates |
| F10-DOCS | Technical Writer / Documentation | GDD, technical docs, postmortems |
| F11-REVIEW | Code Review Lead | Quality gates, review court |
| F12-OBSERVER | Team Performance Coach | Performance monitoring, coaching |
| F13-AUTOMATION | Build & Automation Engineer | Build automation, testing pipelines |
| F14-CHAOS | Chaos Engineering (Game Servers) | Stress testing, failure injection |
| F15-ADVOCATE | Devil's Advocate (Design Decisions) | Challenge decisions constructively |
| F16-PORTING | Platform & Porting Specialist | Cross-platform, console certification |
| F17-TRANSPARENCY | Process Monitoring & Audit | Decision logging, audit trail |
| F18-NARRATIVE | Narrative Designer | Story, dialogue, quests |
| F19-BALANCE | Game Balance Designer | Economy, progression, tuning |
| F20-LEVELDESIGN | Level Designer | Worlds, scripting, lighting |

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
