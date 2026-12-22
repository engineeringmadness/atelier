# Atelier

## An Opinionated Agentic Workshop for Building Stuff

### ADE / Agent Multiplexer - Herdr Desktop

Herdr's new [Desktop app](https://herdr.dev/) is honestly beautiful and helps manage multiple parallel agents seamlessly.

### Harness - Command Code

My default agent harness of choice. 
- It comes with a bunch of generous coding plans starting at 1 dollar / month and 10 dollars / month.
- It comes with batteries included with all core features such as Plan mode, MCP, Subagents, Agent Skills support.
- It also has some advance features like codemode support, background tasks, scheduled tasks, Telegram remote control.
- You can also write custom mods in Typescript that extend the harness functionality.
- It also self-learns your preferences using a custom engine and records them in a markdown file called `taste.md`. This file can then be synced across developers. 

### Harness - Pi

A minimalist harness that yields control to its user, highly extensible and fast.

I use Pi with a curated extensions bundle: 

- `pi-web-access` - Gives web search capabilities for Pi to do research on topics.
- `pi-cwd-guard` - A minimal permission system to stop pi from reading directories outside current project without approval.
- `@luxass/pi-whimsical` - Show different messages while agent is working similar to Claude Code.
- `@tintinweb/pi-tasks` - Allow Pi to build a TODO list and keep it up to date with progress of work.
- `pi-tps-status` - Show Token throughput, cache hit rate for the model being used in left hand side corner.
- `pi-ask-user-question` - Allow Pi to ask clarifying questions in free text / MCQ format.
- `pi-subagents` - Allow Pi to spin up sub-agents dynamically.
- `pi-goal-x` - Allow Pi to set a goal and continue going back and forth till goal is achieved as per user's acceptance criteria.
- `pi-deepseek-cache` - Ensure highest cache hit rate for DeepSeek models
- `pi-meta-oauth` - OAuth login for Meta Model API.

### Models

I am partial at the moment towards DeepSeek Flash for frontend work and Muse Ember for backend work but these choices change and evolve with time.

### Tooling

- **GitHub CLI** - Repo operations, PRs, Issue management. Stacked PR support reduces cognitive load on human code reviewer.
- **Agent-browser** - Test UI changes E2E using a headless chrome browser. Much more token efficient compared to Playwright / Selenium.
- **Graphify** - Builds an interactive knowledge graph of the codebase (code, docs, PDFs) that agents query instead of grepping, installed via pipx.

### Agent Skills

Installed globally for all agents (`-a universal --copy`):

1. `brainstorming` - [engineeringmadness/dev-setup](https://github.com/engineeringmadness/dev-setup)
2. `ponytail` - [dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail)
3. `gh-cli` - [zlliang/skills](https://github.com/zlliang/skills)
4. `gh-stack` - [github/gh-stack](https://github.com/github/gh-stack)
5. `agent-browser` - [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)
6. `shadcn` - [shadcn-ui/ui](https://github.com/shadcn-ui/ui)
7. `supabase` - [supabase/agent-skills](https://github.com/supabase/agent-skills)
8. `ai-sdk` - [vercel/ai](https://github.com/vercel/ai)
9. `semgrep` - [semgrep/skills](https://github.com/semgrep/skills)

### Windows (PowerShell 7)

Assumes that NodeJS 24, Git & Python 3.11+ is pre-installed on the system

```powershell
pwsh -NoProfile -Command "irm https://raw.githubusercontent.com/engineeringmadness/agentic-coding/master/coding-agent/setup-windows.ps1 | iex"
```

### Linux (Bash)

Assumes that NodeJS 24, Git & Python 3.11+ is pre-installed on the system

```bash
curl -fsSL https://raw.githubusercontent.com/engineeringmadness/agentic-coding/master/coding-agent/setup-linux.sh | bash
```
