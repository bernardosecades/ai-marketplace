# Claude Code Plugin Marketplace — Skeleton

A minimal skeleton to bootstrap a shared [Claude Code plugin](https://docs.anthropic.com/en/docs/claude-code) marketplace for your engineering team.

Clone this, try the example plugin, then copy the template and add your own team's skills.

---

## What's included

```
ai-marketplace/
├── .claude-plugin/
│   └── marketplace.json          ← central plugin registry
├── plugins/
│   ├── example/backend/          ← COMPLETE example showing all patterns
│   │   ├── .claude-plugin/plugin.json
│   │   ├── skills/example-skill/SKILL.md    ← contextual knowledge
│   │   ├── agents/example-reviewer.md       ← specialized sub-agent
│   │   ├── commands/example-hello.md        ← user-invocable command
│   │   └── hooks/hooks.json                 ← lifecycle automation
│   └── my-team/backend/          ← EMPTY template — copy this for your team
│       ├── .claude-plugin/plugin.json
│       ├── skills/
│       ├── agents/
│       ├── commands/
│       └── hooks/
└── README.md
```

### Plugin primitives

| Primitive | What it does | File location |
|-----------|--------------|---------------|
| **Skill** | Contextual knowledge Claude applies automatically | `skills/<name>/SKILL.md` |
| **Agent** | Specialized sub-agent with a focused system prompt | `agents/<name>.md` |
| **Command** | User-invocable workflow via `/<name>` | `commands/<name>.md` |
| **Hook** | Shell command that runs on lifecycle events | `hooks/hooks.json` |

---

## Quickstart

### 1. Add the marketplace

From a local path:

```bash
claude plugin marketplace add /path/to/ai-marketplace
```

From a GitHub repo (once published):

```bash
claude plugin marketplace add yourorg/ai-marketplace
```

### 2. Install the example plugin

```bash
claude plugin install example-backend@my-plugins
```

### 3. Test it

Open Claude Code in any Git repository and run:

```
/example-hello
```

You should see a greeting and a summary of your current Git branch.
This confirms the plugin is installed and working.

Then try the agent:

```
/example-reviewer
```

Claude will review your current changes using the `example-reviewer` agent (Sonnet model).

### 4. Verify the skill is active

Open a `.go` file and ask Claude:

> "What error handling pattern should I use here?"

Claude should answer following the Go standards defined in `plugins/example/backend/skills/example-skill/SKILL.md`.

---

## Model selection guide

Each agent targets a model tier based on task complexity:

| Model | Use when | Example tasks |
|-------|----------|---------------|
| **Opus** (`claude-opus-4-7`) | Deep reasoning, high-impact decisions | Security audits, RFC compliance, complex refactors |
| **Sonnet** (`claude-sonnet-4-6`) | Balanced accuracy and speed | Code review, API design, feature implementation |
| **Haiku** (`claude-haiku-4-5`) | Fast, simple, repetitive tasks | Docs generation, summaries, triage, linting |

Declare the model in the agent frontmatter:

```markdown
---
model: claude-sonnet-4-6
---
```

---

## Add your team's plugin

### 1. Copy the template

```bash
cp -r plugins/my-team/backend plugins/<your-team>/backend
```

### 2. Fill in `plugin.json`

Edit `.claude-plugin/plugin.json`:

```json
{
  "name": "<your-team>-backend",
  "description": "Short description of what this plugin provides",
  "version": "0.1.0",
  "author": { "name": "<Your Team Name>" }
}
```

### 3. Write a skill

Create `skills/<skill-name>/SKILL.md`:

```markdown
---
name: <skill-name>
description: >
  One sentence describing when this skill activates.
  Be specific: mention the language, framework, or task type.
---

# Your Skill Title

Write here what Claude should know when working in this domain.
Coding standards, architecture rules, naming conventions, common patterns.
```

### 4. Write an agent (optional)

Create `agents/<name>.md`:

```markdown
---
name: <agent-name>
description: What this agent does and when to invoke it.
model: claude-sonnet-4-6
user_invocable: true
tools:
  - Read
  - Bash
---

System prompt for the agent. Be specific about:
- Role and scope
- Output format
- What NOT to do
```

### 5. Write a command (optional)

Create `commands/<name>.md`:

```markdown
---
description: What the command does when invoked via /<name>.
argument-hint: [optional argument]
---

# Command Title

Step-by-step instructions for Claude to follow when this command is invoked.
Use $ARGUMENTS to access the text the user typed after the command name.
```

### 6. Add a hook (optional)

Create `hooks/hooks.json`. Runs a shell command on lifecycle events:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "description": "What this validates",
            "command": "bash -c '...your shell logic...'"
          }
        ]
      }
    ]
  }
}
```

Available events: `PreToolUse`, `PostToolUse`, `Notification`.

### 7. Register in `marketplace.json`

Add an entry to `.claude-plugin/marketplace.json`:

```json
{
  "name": "<your-team>-backend",
  "source": "./plugins/<your-team>/backend",
  "description": "Short description",
  "category": "backend",
  "keywords": ["relevant", "search", "terms"]
}
```

### 8. Install and test

```bash
claude plugin install <your-team>-backend@my-plugins
```

---

## Checklist for a new plugin

- [ ] Directory created at `plugins/<team>/<domain>/`
- [ ] `.claude-plugin/plugin.json` filled in
- [ ] At least one `skills/<name>/SKILL.md` written
- [ ] Plugin registered in `.claude-plugin/marketplace.json`
- [ ] Plugin installed and tested locally

Optional but recommended:
- [ ] At least one agent in `agents/`
- [ ] At least one command in `commands/`
- [ ] Hook in `hooks/hooks.json` if you want automated validation
