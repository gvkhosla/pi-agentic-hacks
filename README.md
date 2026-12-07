# Pi Agentic Hacks

**Matt Van Horn's "[Every Agentic Engineering Hack I Know](https://x.com/mvanhorn/article/2061877533885473181)" (June 2026)** — adapted for **Pi**.

> **Original article**: https://x.com/mvanhorn/article/2061877533885473181
> **Author**: @mvanhorn — Co-founded June (acquired by Weber) & the company that became Lyft. Building again.
> **His projects**: [@slashlast30days](https://github.com/slashlast30days) (26K★) · [@ppressdev](https://github.com/ppressdev) (4.1K★)

Matt built his workflow on Claude Code + Compound Engineering. This repo brings the same patterns to **Pi** — using Pi's native skill system, extensions, and tools.

**Real implementations** based on Matt's actual open-source repos:
- `mvanhorn/last30days-skill` (29K★) — Research engine
- `mvanhorn/cli-printing-press` — CLI generator
- `mvanhorn/printing-press-library` — Generated CLI registry (50+ CLIs)
- `mvanhorn/agentcookie` — Cookie sync over Tailscale
- `mvanhorn/agentmail-to-claude-code` — Email → agent daemon

---

## 🎯 The Core Insight

> **"The biggest level-up isn't using agents. It's teaching them tricks that stick. Anything I do more than twice, I turn into a skill."** — Matt Van Horn, Hack #17

**Pi's skill system IS this hack.** Every skill you write compounds across all future sessions.

---

## 📖 Matt's 22 Hacks (Article Reference)

| # | Hack | Key Idea | Pi Skill |
|---|------|----------|----------|
| 1 | **CE plan.md for everything** | `/ce-plan` on any idea, bug, screenshot, error | `plan-md` |
| 2 | **Don't read the plan** | Plans are for agents; ask inline: "TLDR?", "eli5" | `plan-md` |
| 3 | **Plan for the plan** | `/ce-plan make a plan for the plan` for deep work | `plan-md --meta` |
| 4 | **Get voice-pilled** | Monologue/Wispr Flow (Mac), Apple dictation (phone) | — |
| 5 | **Lots of cmux tabs** | 4-6 tabs, parallel sessions | Native tmux/cmux |
| 6 | **Terminal → agent by default** | New tab = Claude Code, not shell | Pi skill launcher |
| 7 | **Remote control + email** | `remoteControlAtStartup`, AgentMail daemon | `agentmail-daemon` |
| 8 | **YOLO permissions** | `skipDangerousModePermissionPrompt`, sound hook | Pi approval-first |
| 9 | **Codex without opening Codex** | IDE ext, `/ce-work --codex`, Printing Press `codex` | `codex-delegate` |
| 10 | **Research before plan: last30days** | Search Reddit, X, HN, GitHub, YT in parallel | `research-last30days` |
| 11 | **Granola raw transcripts** | Drop full transcript into `/ce-plan`, no summary | `granola-ingest` |
| 12 | **Human signal** | You = taste/direction; agents = volume/hands | — (mindset) |
| 13 | **HyperFrames for video** | `script.md` → MP4, no editor | `hyperframes-video` |
| 14 | **Notes = agent KB** | Bear, Obsidian, gbrain, supermemory via CLI/API | `notes-kb` |
| 15 | **Work from anywhere: Mac mini** | Mosh, tmux, Hermes, OpenClaw, Agent Cookie | `agentcookie-sync` |
| 16 | **Proof for sharing** | Send plan.md to non-terminal humans, sync comments | `proof-share` |
| 17 | **Write your own skills** | "Look at X skill, make one for Y" — compounding | `skill-factory` |
| 18 | **Open source: contribute** | Real PRs → meet maintainers → friends/hiring | — (action) |
| 19 | **Hardware: never sleep** | M5 Max 64GB, Anker brick, `pmset disablesleep` | — |
| 20 | **Printing Press: CLIs for life** | `tesla preheat 72`, `instacart add milk`, Agent Cookie | `printing-press`, `cli-factory`, `agentcookie-sync` |
| 21 | **AI Psychosis** | Agents = best video game; don't lose people | — (warning) |
| 22 | **This article was written this way** | Voice → cmux → CE → Proof → last30days | This repo |

---

## 📦 Included Pi Skills

| Skill | Matt's Hack | What It Does |
|-------|-------------|--------------|
| `plan-md` | #1, #2, #3 | Structured planning: `/plan`, `/work`, `/brainstorm` — with plan-for-the-plan support |
| `research-last30days` | #10 | Research before planning: searches Reddit, X, HN, GitHub, YouTube, web in parallel (wraps last30days-skill) |
| `granola-ingest` | #11 | Drop raw Granola transcripts → structured plans (integrates ppress granola CLI) |
| `notes-kb` | #14 | Connect Pi to Bear, Obsidian, gbrain, supermemory as knowledge bases |
| `codex-delegate` | #9 | Hand work to Codex from inside Pi (IDE extension, CLI, Printing Press) |
| `hyperframes-video` | #13 | Script.md → MP4 via HyperFrames, no editor needed |
| `proof-share` | #16 | Export plan.md to Proof, get comments back into Pi |
| `skill-factory` | #17 | **Meta-skill**: "Look at X skill, make one like it for Y" — scaffolds new skills |
| `printing-press` | #20 | **Generator**: `/printing-press Notion` → ship-ready CLI with SQLite, MCP, offline search |
| `cli-factory` | #20 | **Your CLIs**: Wraps printing-press + agentcookie for browser-session auth |
| `agentcookie-sync` | #15, #20 | Sync Chrome cookies laptop→Mac mini over Tailscale (agentcookie) |
| `agentmail-daemon` | #7 | Email → Pi session daemon (AgentMail + cmux/Ghostty) |

---

## 🚀 Quick Start

```bash
# Clone into your Pi skills directory
git clone https://github.com/YOUR_USERNAME/pi-agentic-hacks.git ~/.pi/agent/skills/pi-agentic-hacks

# Or symlink for development
ln -s ~/pi-agentic-hacks ~/.pi/agent/skills/pi-agentic-hacks

# Restart Pi or run: /skill reload
```

Then in Pi:
```
/skill pi-agentic-hacks.plan-md
/skill pi-agentic-hacks.research-last30days
# etc.
```

---

## 🔄 The Pi Agentic Loop

```
┌─────────────────────────────────────────────────────────────┐
│                        IDEA / BUG / TASK                      │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  /plan "make a plan for the plan"                           │
│  research-last30days feeds context                          │
│  granola-ingest adds meeting context                        │
│  notes-kb pulls prior decisions                             │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  /work executes the plan                                    │
│  codex-delegate for heavy builds                            │
│  printing-press generates CLIs for real-world APIs          │
│  agentcookie-sync keeps sink authenticated                  │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  proof-share for human review                               │
│  Comments flow back → /plan adjusts                         │
└───────────────────────────────────────────────────────────┘
```

---

## 🛠 Skill Development Workflow

```bash
# 1. Use skill-factory to scaffold a new skill
/skill pi-agentic-hacks.skill-factory "look at plan-md skill and make one for [my workflow]"

# 2. Edit the generated skill in ~/.pi/agent/skills/my-new-skill/

# 3. Test in Pi
/skill my-new-skill

# 4. Publish to GitHub, add to this repo as submodule or PR
```

---

## 📚 Matt's Hacks → Pi Mapping (Complete)

| Matt's Hack | Pi Adaptation | Source Repo |
|-------------|---------------|-------------|
| `/ce-plan` / `/ce-work` | `/plan` / `/work` skills | `plan-md/plan_manager.py` |
| `/ce-brainstorm` | `/brainstorm` skill | `plan-md` |
| `last30days` CLI | `research-last30days` skill | `mvanhorn/last30days-skill` |
| Granola CLI | `granola-ingest` skill | `@ppressdev/granola-cli` |
| Compound Engineering plugin | Native Pi skills (no plugin needed) | — |
| cmux tabs | Pi runs in tmux/cmux — same workflow | — |
| Remote control + email | `agentmail-daemon` skill | `mvanhorn/agentmail-to-claude-code` |
| YOLO permissions | Pi has approval-first; `work-agent-harness` for trusted actions | — |
| Codex delegation | `codex-delegate` skill | — |
| Bear/Obsidian/gbrain | `notes-kb` skill with CLI integrations | — |
| HyperFrames | `hyperframes-video` skill | `hyperframes` |
| Proof | `proof-share` skill | `@every/proof-cli` |
| Writing skills | `skill-factory` skill (meta!) | — |
| Printing Press generator | `printing-press` skill | `mvanhorn/cli-printing-press` |
| Printing Press library | `cli-factory` install | `mvanhorn/printing-press-library` |
| Agent Cookie | `agentcookie-sync` skill | `mvanhorn/agentcookie` |
| Agent Cookie (CLI auth) | `cli-factory --browser-session` | `mvanhorn/agentcookie` |

---

## 🔧 Required External Tools

```bash
# Research engine
git clone https://github.com/mvanhorn/last30days-skill ~/.pi/engines/last30days
cd ~/.pi/engines/last30days && pip install -r requirements.txt

# Printing Press generator
go install github.com/mvanhorn/cli-printing-press/v4/cmd/cli-printing-press@latest

# Agent Cookie (cookie sync + browser auth)
go install github.com/mvanhorn/agentcookie/cmd/agentcookie@latest

# HyperFrames (video)
npm i -g hyperframes

# Proof (doc review)
npm i -g @every/proof-cli

# Granola CLI (meeting search)
npm i -g @ppressdev/granola-cli
```

---

## 🤝 Contributing

1. Fork this repo
2. Add a skill in `skills/` following the pattern
3. Update this README
4. PR — we'll merge and it becomes part of the collective Pi toolkit

---

## 📄 License

MIT — Use freely, contribute back.

---

## 🙏 Credits

- **Matt Van Horn** (@mvanhorn) — [Original hacks article](https://x.com/mvanhorn/article/2061877533885473181) & all open-source implementations
- **Kieran Klaassen & Trevin** — Compound Engineering
- **Every** — Proof, Printing Press, Agent Cookie, Monologue
- **Pi team** — The harness that makes skills possible

---

## 🔗 Matt's Open Source Projects (For Inspiration)

| Project | Stars | Description |
|---------|-------|-------------|
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | 29K★ | Research any topic across Reddit, X, YouTube, HN, GitHub, web in parallel |
| [cli-printing-press](https://github.com/mvanhorn/cli-printing-press) | — | Generate ship-ready CLIs for any API (research → generate → build → shipcheck) |
| [printing-press-library](https://github.com/mvanhorn/printing-press-library) | — | Registry of 50+ generated CLIs (Tesla, Instacart, Stripe, Notion, Linear, etc.) |
| [agentcookie](https://github.com/mvanhorn/agentcookie) | — | Sync Chrome cookies laptop→Mac mini over Tailscale, peer-to-peer, no cloud |
| [agentmail-to-claude-code](https://github.com/mvanhorn/agentmail-to-claude-code) | — | Email → agent daemon (AgentMail WebSocket → cmux/Ghostty sessions) |
| [slashlast30days](https://github.com/slashlast30days) | 26K★ | The CLI product (last30days)
| [ppressdev](https://github.com/ppressdev) | 4.1K★ | Printing Press org

---

*Built with the same loop: `/plan` → `/work` → `/proof-share` → iterate. Every skill compounds.*
