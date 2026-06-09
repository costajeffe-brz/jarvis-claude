# Setup Guide

Complete guide to get JARVIS running in your Claude setup.

---

## Requirements

- **Claude Desktop** (for Skills and Filesystem MCP)
- **Claude Pro or Max** subscription (Skills require it)
- **Obsidian** (optional but recommended for full functionality)

---

## Step 1 — Create a Claude Project

1. Open Claude Desktop
2. Click **New Project**
3. Name it something like `JARVIS` or `Personal OS`
4. Go to **Project Settings**

---

## Step 2 — Add the System Prompt

1. Copy the contents of `JARVIS/core/system-prompt.md`
2. Paste into the **System Prompt** field of your project
3. **Edit the `## About You` section** with your actual context:

```markdown
## About You

Name: Jane
Location: London, UK
Professional context:
- Freelance product designer
- 3 active client projects
- Part-time course on motion design

Current priorities:
- Finish Acme Corp rebrand by June 30
- Follow up with 2 pending proposals
```

The more specific this section is, the more useful JARVIS becomes.

---

## Step 3 — Add the Skills

In Claude Desktop:

1. Go to **Settings → Skills**
2. Click **Add Skill** for each file below:

| Skill | File |
|---|---|
| jarvis-briefing | `JARVIS/skills/jarvis-briefing/SKILL.md` |
| jarvis-closing | `JARVIS/skills/jarvis-closing/SKILL.md` |
| jarvis-war | `JARVIS/skills/jarvis-war/SKILL.md` |
| board-super-simulation | `board-super-simulation/SKILL.md` |

---

## Step 4 — Set Up Obsidian (Optional but Recommended)

### 4a — Enable Filesystem MCP

1. In Claude Desktop, go to **Settings → Developer**
2. Find **MCP Servers** and add:

```json
{
  "filesystem": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/your/vault"]
  }
}
```

Replace `/path/to/your/vault` with your actual Obsidian vault path.

### 4b — Create Required Files

Create these files in your Obsidian vault:

**`JARVIS/pendencias.md`** — Your active task list:
```markdown
# Pendências Ativas

## 🔴 Nível 1 — Agora

- [ ] [Example: Follow up with client X — no response in 2 days]

## 🟡 Nível 2 — Hoje

- [ ] [Example: Update proposal for project Y]

## 🟢 Nível 3 — Semana

- [ ] [Example: Research tool Z for potential use]
```

**`JARVIS/contexto.md`** — Your context file:
```markdown
# My Context

## Professional
[Your role, business, current situation]

## Active Projects
| Project | Status |
|---|---|
| [Project A] | [Brief status] |

## Active Clients
| Client | Notes |
|---|---|
| [Client A] | [Brief context] |

## Priority Rules
- Level 1: [your definition]
- Level 2: [your definition]
- Level 3: [your definition]
```

**`JARVIS/rotina.md`** — Your weekly schedule:
```markdown
# Weekly Routine

## Monday
- 06:00 Gym
- 09:00 Deep work
- 17:00 Check-ins
- 19:00 /closing

## Tuesday
[...]

[Continue for each day]
```

---

## Step 5 — Test It

Start a new conversation in your JARVIS project and type:

```
briefing
```

JARVIS should:
1. Read your pendencias.md (if Obsidian is connected)
2. Present your priority radar
3. Map today's tasks by project/context
4. Show today's schedule
5. Give one day recommendation

---

## Step 6 — Board Super Simulation

Test the board with a simple project:

```
Board, analyze this idea: [describe any project or business idea]
```

JARVIS will ask 5 questions, then generate a full HTML strategic analysis document.

---

## Daily Workflow

```
Morning:  /briefing  →  See priorities + day map
Day:      Work in focused sessions  →  Handoff each session
Evening:  /closing  →  Consolidate + update task list
```

For chaotic moments:
```
/war  →  Emergency triage → The One Thing to do now
```

---

## Troubleshooting

**"JARVIS isn't reading my Obsidian files"**
- Check that Filesystem MCP is enabled in Developer settings
- Verify the vault path in your MCP config is correct
- Make sure the required files exist in the vault

**"Skills aren't activating"**
- Make sure Skills are enabled in Project Settings
- Check that the skill files are correctly added in Settings → Skills
- Try being more explicit: "Run the /briefing ritual"

**"Board output is too generic"**
- Provide more specific project details when answering the 5 questions
- Include market size estimates if you have them
- Mention specific competitors by name

---

## Tips for Best Results

1. **Update your `contexto.md` weekly** — JARVIS is only as good as the context it has
2. **Always end sessions with a handoff** — this preserves context across conversations
3. **Be specific in the "About You" section** — vague context = generic responses
4. **Use exact commands** — `/briefing`, `/war`, `/closing` trigger the rituals reliably
5. **Let JARVIS route** — describe your intent naturally, let JARVIS decide the workflow
