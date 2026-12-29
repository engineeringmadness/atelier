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
- Setup also installs the custom [Herdr Command Code mod](https://github.com/engineeringmadness/commandcode-herdr-desktop-mod) when Herdr Desktop is installed.

### Harness - Pi

A [minimalist harness](https://pi.dev/) that yields control to its user, highly extensible and fast.

I use Pi with a curated extensions bundle: 

- `pi-web-access` - Gives web search capabilities for Pi to do research on topics.
- `pi-cwd-guard` - A minimal permission system to stop pi from reading directories outside current project without approval.
- `@luxass/pi-whimsical` - Show different messages while agent is working similar to Claude Code.
- `@tintinweb/pi-tasks` - Allow Pi to build a TODO list and keep it up to date with progress of work.
- `pi-tps-status` - Show Token throughput, cache hit rate for the model being used in left hand side corner.
- `pi-ask-user-question` - Allow Pi to ask clarifying questions in free text / MCQ format.
- `pi-subagents` - Allow Pi to spin up sub-agents dynamically.
- `pi-goal-x` - Allow Pi to set a goal and continue going back and forth till goal is achieved as per user's acceptance criteria.
- `pi-smart-router` - Automatically route each turn to the optimal model, balancing cost, capability, latency and time-to-first-token.

### Models

I am partial at the moment towards DeepSeek Flash for frontend work and Muse Ember for backend work but these choices change and evolve with time.

### Tooling

- **GitHub CLI** - Repo operations, PRs, Issue management. Stacked PR support reduces cognitive load on human code reviewer. The optional GitHub CLI component installs the `gh` CLI, the `gh-stack` extension, and the `gh-cli` and `gh-stack` agent skills.
- **Agent-browser** - Test UI changes E2E using a headless chrome browser. Much more token efficient compared to Playwright / Selenium. The optional Agent Browser component installs the `agent-browser` tool and headless Chrome together with the `agent-browser` agent skill.
- **Graphify** - Builds an interactive knowledge graph of the codebase (code, docs, PDFs) that agents query instead of grepping, installed via pipx.
- **Semgrep** - Static analysis and security scanning for code and dependencies. The optional Semgrep component installs the `semgrep` CLI via pip together with the `semgrep` agent skill.
- **Netlify CLI** - Create, deploy, and manage Netlify sites and functions from the terminal. The optional Netlify component installs `netlify-cli` via npm together with the `netlify-deploy` agent skill.

### Agent Skills

The core skills bundle is installed globally for all agents (`-a universal --copy`) via the optional Agent skills component:

1. `brainstorming` - [engineeringmadness/dev-setup](https://github.com/engineeringmadness/dev-setup)
2. `ponytail` - [dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail)
3. `shadcn` - [shadcn-ui/ui](https://github.com/shadcn-ui/ui)
4. `supabase` - [supabase/agent-skills](https://github.com/supabase/agent-skills)
5. `ai-sdk` - [vercel/ai](https://github.com/vercel/ai)

Tool-paired skills (`gh-cli`, `gh-stack`, `agent-browser`, `semgrep`, `netlify-deploy`) are installed together with their CLI components; see the Tooling section above.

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
