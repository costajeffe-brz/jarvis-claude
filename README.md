# JARVIS — Claude Personal Operating System

> *"Just A Rather Very Intelligent System"*  
> Inspired by Tony Stark's AI — built for real daily operations.

JARVIS is a personal operating system built on top of Claude. It transforms Claude from a chatbot into a structured daily command center — with slash commands, priority routing, ritual workflows, and deep context management.

This repository also includes **Board Super Simulation**, a strategic decision-making framework that assembles a virtual board of 59 world-class experts across 7 specialized panels to pressure-test any decision, product, or business idea.

---

## What's Inside

```
jarvis-claude/
├── JARVIS/
│   ├── core/
│   │   └── system-prompt.md        ← The main JARVIS identity + routing logic
│   ├── skills/
│   │   ├── jarvis-briefing/        ← Morning briefing ritual
│   │   ├── jarvis-closing/      ← End-of-day closing ritual
│   │   └── jarvis-war/          ← Emergency/overwhelm mode
│   └── docs/
│       ├── setup-guide.md          ← How to install and configure
│       └── customization.md        ← How to adapt to your workflow
└── board-super-simulation/
    └── SKILL.md                    ← The full board framework
```

---

## Why JARVIS?

Most people use Claude as a reactive Q&A tool. JARVIS makes it **proactive and operational**:

- **Slash commands** — type `/briefing`, `/war`, `/closing` and get structured output instantly
- **Context routing** — JARVIS reads your intent and routes to the right workflow without you knowing the skill names
- **Daily rituals** — morning radar, end-of-day consolidation, emergency triage
- **Obsidian integration** — reads and writes to your vault (optional but powerful)
- **Priority system** — 4-level urgency model with automatic escalation rules

---

## Quick Start

### 1. Set up JARVIS Core

Copy the contents of `JARVIS/core/system-prompt.md` into your Claude project's **System Prompt** field.

Edit the `## About You` section with your own context:
- Your name and location
- Your professional context
- Your weekly schedule
- Your active projects and clients

### 2. Add the Skills

In Claude Desktop, go to **Settings → Skills** and add each skill from the `/skills/` folder.

Each skill is a self-contained `.md` file that Claude activates contextually.

### 3. Set Up Obsidian (Optional)

JARVIS works best with an Obsidian vault as its memory. Enable the **Filesystem MCP** in Claude Desktop and point it to your vault.

Required files in your vault:
```
your-vault/
├── JARVIS/
│   ├── pendencias.md     ← Active task list
│   ├── contexto.md       ← Your professional context
│   └── rotina.md         ← Your weekly schedule
```

Templates for these files are in `JARVIS/docs/setup-guide.md`.

### 4. Add Board Super Simulation

Add `board-super-simulation/SKILL.md` as a skill. Then say:
> *"Board, analyze this project: [description]"*

---

## The Three Modes

| Command | When to use | What it does |
|---|---|---|
| `/briefing` | Morning, ~5-6am | Reads your pending tasks, maps the day, gives 1 priority recommendation |
| `/war` | When overwhelmed | Emergency triage — cuts noise, identifies the 1 thing that matters |
| `/closing` | End of day | Consolidates what was done, updates task list, previews tomorrow |

---

## Board Super Simulation

A strategic pressure-testing framework with **59 world-class experts across 7 specialized panels**, operating at 3 levels of depth.

| Panel | Members | President |
|---|---|---|
| Psychology & Influence | 7 | Daniel Kahneman |
| Marketing & Copy | 7 | David Ogilvy |
| Brand & Experience | 7 | Steve Jobs |
| Tech & Trends | 5 | Jensen Huang |
| Sales & Conversion | 9 | Alex Hormozi |
| Design & Product | 7 | Dieter Rams |
| Strategy & Capital | 17 | Warren Buffett |

**3 levels of analysis:**
- **Level 1** — Quick Panel: 5 most relevant members, direct verdict
- **Level 2** — Specialized Board: 7 members across disciplines, debate + verdict
- **Level 3** — Full Super Board: all 7 panels deliberate, presidents converge for final synthesis

Each member speaks in their own authentic voice. Disagreement is preserved — conflict is where the value lives.

---

## Philosophy

JARVIS is built on three principles:

**1. Commands, not conversations**  
You shouldn't have to explain yourself every morning. A slash command does the work.

**2. Context is king**  
JARVIS reads your vault before responding. It knows what was pending yesterday, what changed, and what matters today — without you repeating it.

**3. Rituals create leverage**  
The /briefing → work → /closing cycle compounds over time. Consistent daily rituals outperform sporadic productivity sprints.

---

## Contributing

This is a living system. If you adapt JARVIS to your workflow and find improvements, PRs are welcome.

**Especially valuable:**
- Translations (currently PT-BR first, EN secondary)
- New skill modules
- Alternative board member configurations
- Integrations with other tools (Notion, Linear, etc.)

---

## License

MIT — use it, adapt it, build on it.

---

*Built by a solo digital operator who needed a real operating system, not another productivity framework.*
