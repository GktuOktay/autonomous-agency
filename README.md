# Autonomous Agency

[🇹🇷 Türkçe](README.tr.md)

An enterprise-grade, multi-IDE multi-agent skill ecosystem designed to bring deterministic software-factory workflows to AI coding IDEs.
Single Source of Truth: `src/skills/` → Cursor, Windsurf, Roo Code, Aider/Copilot, and Antigravity.

> **Using Claude Code?** → See [claude-agency-v2](https://github.com/GktuOktay/claude-agency-v2) *(supersedes the archived [claude-agency](https://github.com/GktuOktay/claude-agency))* for native subagents, hooks-enforced gates, and Claude Code workflows.

---

## Supported IDEs

| IDE | Format | Output |
|---|---|---|
| Cursor | `.mdc` | `rules/*.mdc` |
| Windsurf | `.windsurfrules` | `.windsurfrules` |
| Roo Code / Cline | `.clinerules` | `.clinerules` |
| Aider / GitHub Copilot | `CONVENTIONS.md` | `CONVENTIONS.md` |
| Antigravity (Gemini CLI) | flat skills | `~/.gemini/config/skills/` |

---

## Installation

```bash
git clone https://github.com/GktuOktay/autonomous-agency.git
cd autonomous-agency
python setup.py
```

For Cursor/Windsurf only:
```bash
python setup.py --cursor-only
```

For Antigravity only:
```bash
python setup.py --antigravity-only
```

---

## Repository Structure

```text
autonomous-agency/
├── src/skills/              # Single Source of Truth — all skills are compiled from here
│   ├── 01_orchestrators/    # Orchestrators
│   ├── 02_specialists/      # Domain specialists
│   ├── 03_quality_gates/    # Quality gates
│   ├── 04_meta/             # Meta skills
│   └── _TEMPLATE/           # New skill template
├── .agents/skills/          # Antigravity / agent-runner format
├── rules/                   # Cursor .mdc output (generated on build)
├── docs/
│   ├── en/                  # English documentation
│   └── tr/                  # Turkish documentation
└── setup.py                 # Multi-IDE build script
```

---

## Skill Template

To create a new skill, copy `src/skills/_TEMPLATE/SKILL.md`:

```bash
cp -r src/skills/_TEMPLATE src/skills/04_meta/my-new-skill
# Edit SKILL.md
python setup.py
```

---

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/en/core/ARCHITECTURE.md) | System architecture |
| [Hierarchy Protocol](docs/en/core/HIERARCHY_PROTOCOL.md) | Agent hierarchy |
| [Skills Catalog](docs/en/catalogs/SKILLS_CATALOG.md) | Complete skills list |
| [Installation](docs/en/core/INSTALLATION.md) | Detailed installation guide |
| [Principles](docs/en/core/PRINCIPLES.md) | Engineering principles |

---

## autonomous-agency vs claude-agency

| | `autonomous-agency` | `claude-agency` / `claude-agency-v2` |
|---|---|---|
| **Target** | Cursor, Windsurf, Cline, Aider, Antigravity | Claude Code only |
| **Build** | `setup.py` compile pipeline | Native / hook-enforced harness |
| **Subagents** | Skill-based | Native subagents |
| **Hooks** | IDE-dependent | Native tool-call hooks & gates |
| **MCP** | Optional per IDE | Integrated MCP workflow |
| **CLAUDE.md** | None | Included |
