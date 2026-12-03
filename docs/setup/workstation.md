# Workstation

Current state of the maintainer's machines (pc1 and pc2): what is installed today, before the setup automation exists. Recommendations must integrate with this state and avoid duplicating it. Who the environment is for and how tools are chosen: [docs/project/vision.md](../project/vision.md).

Version: v2.0 · Last Updated: 2026-12-03 · Replaces `research/research-environment.md` v1.3 (see [docs/README.md](../README.md), Former Locations).

The installed components below were last verified on 2026-07-02; re-verification is pending (T-89). Hardware is not recorded here.

---

## System

| Item | Value |
|------|-------|
| Operating system | Debian 13, GNOME |
| Terminal emulator | Kitty |
| Terminal multiplexer | Zellij |
| Shell | Bash |
| File manager | Yazi |
| Git interface | GitUI |
| Version control | Git, GitHub |

## AI Platforms

| Platform | State |
|----------|-------|
| OpenCode | Current primary platform. Target version OpenCode 2 from 2026-12-03 (ADR-012); the installed version on pc1 and pc2 is not recorded, and the migration is tracked in T-127. |
| Claude Code, Codex CLI, Gemini CLI, Cursor | Compatibility targets with the same priority as OpenCode (AD-5, ADR-005); installed state not recorded. |

## Installed MCP Servers

| MCP | Status | Notes |
|------|--------|-------|
| Context7 | Installed | Documentation and library context |
| Engran | Installed | Custom MCP. Matches Engram (`Gentleman-Programming/engram`, persistent memory); product to be confirmed (ADR-012) |
| GitHub | Installed | GitHub integration |
| Playwright | Installed | Browser automation |
| Sequential Thinking | Installed | Structured reasoning |
| Filesystem | Installed (Issue) | Currently not working correctly |

## Installed Plugins

| Plugin | Status | Notes |
|---------|--------|-------|
| Engran | Installed | Engram OpenCode plugin; the same `engram.ts` supports OpenCode 1.18.29 or later and OpenCode 2 (ADR-012) |
| OpenCode Agent Skills | Installed | Not needed on OpenCode 2 (native skills; its OpenCode 1 code does not load); removed during the migration (ADR-012) |

## Installed Agents

| Agent | Purpose |
|--------|---------|
| build | Build tasks |
| dev-code | General software development |
| doc-master | Documentation |
| general-code | General programming |
| plan | Planning and architecture |
| qa-architect | Code review and quality assurance |

## Installed Skills, Subagents and LSPs

- Skills: none beyond those provided by the installed plugins.
- Subagents: none.
- LSPs: managed by the operating system and the development environment. OpenCode 2 does not run language servers (ADR-012); agents use the project's lint, type check and test commands instead.

## Current Workflows

AI-assisted programming, documentation generation, code review, project planning, terminal-first work and Git workflow.

## Repositories

| Repository | State | Responsible for |
|------------|-------|-----------------|
| `linux-dev-workstation` | Active | Dotfiles, GNOME configuration, package installation, bootstrap scripts, terminal environment |
| `ai-knowledge-base` | Active | Research, decisions, platform organization and setup automation of the AI platforms and adopted components (ADR-007; not implemented yet, T-125) |
| `ai-workspace` | Not created (confirmed on 2026-11-13) | New purpose not defined. Its original responsibilities (platform configurations, adapters, shared agents, skills, MCP servers, prompts and workflows) moved to this repository on 2026-12-02 (ADR-007). |

## Automation

| State | Items |
|-------|-------|
| Implemented (`linux-dev-workstation`) | Dotfiles synchronization, GNOME export and import, package installation, bootstrap scripts |
| Planned (this repository, T-125) | AI bootstrap, automatic installation of MCP servers, agents and skills, environment validation |
