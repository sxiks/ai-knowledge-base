# Research Environment

> Current state of my AI development workstation.

This document represents the current software, tools, AI ecosystem, workflows and configurations already available in my environment.

Recommendations should avoid unnecessary duplication and should integrate naturally with this ecosystem.

---

Version: v1.3
Last Updated: 2026-12-03

---

# System Information

## Operating System

- Debian 13
- GNOME

---

# Developer Profile

Current level

- Programming student

Current knowledge

- Python
- HTML
- CSS
- JavaScript

Current interests

- AI Engineering
- Data Analysis
- Machine Learning
- Linux
- Software Engineering

---

# Development Environment

## Terminal Emulator

- Kitty

## Terminal Multiplexer

- Zellij

## Shell

- Bash

## File Manager

- Yazi

## Git Interface

- GitUI

## Version Control

- Git
- GitHub

---

# AI Platforms

## Current Primary Platform

- OpenCode — target version OpenCode 2 from 2026-12-03 (ADR-012). The installed version on pc1 and pc2 is not recorded; the migration is tracked in T-127.

## Target Platforms

All five platforms are compatibility targets with the same priority. Any of them may become the primary platform (decision AD-5, 2026-11-13; see ADR-005).

- OpenCode
- Claude Code
- Codex CLI
- Gemini CLI
- Cursor

---

# Current AI Ecosystem

## Installed MCP Servers

| MCP | Status | Notes |
|------|--------|-------|
| Context7 | Installed | Documentation and library context |
| Engran | Installed | Custom MCP. Matches Engram (`Gentleman-Programming/engram`, persistent memory); product to be confirmed (ADR-012) |
| GitHub | Installed | GitHub integration |
| Playwright | Installed | Browser automation |
| Sequential Thinking | Installed | Structured reasoning |
| Filesystem | Installed (Issue) | Currently not working correctly |

---

## Installed Plugins

| Plugin | Status | Notes |
|---------|--------|-------|
| Engran | Installed | Engram OpenCode plugin; the same `engram.ts` supports OpenCode 1.18.29 or later and OpenCode 2 (ADR-012) |
| OpenCode Agent Skills | Installed | Not needed on OpenCode 2 (native skills; its OpenCode 1 code does not load); removed during the migration (ADR-012) |

---

## Installed Agents

| Agent | Purpose |
|--------|---------|
| build | Build tasks |
| dev-code | General software development |
| doc-master | Documentation |
| general-code | General programming |
| plan | Planning and architecture |
| qa-architect | Code review and quality assurance |

---

## Installed Skills

Currently none beyond those provided by the installed plugins.

This area is one of the main objectives of the research.

---

## Installed Subagents

Currently none.

This area is one of the main objectives of the research.

---

## Installed LSPs

Managed by the operating system and development environment.

OpenCode 2 does not run language servers (ADR-012); agents use the project's lint, type check and test commands instead.

No AI-specific LSP ecosystem has been defined yet.

---

# Current Workflows

Already used regularly:

- AI-assisted programming
- Documentation generation
- Code review
- Project planning
- Terminal-first workflow
- Git workflow

---

# Existing Repositories

## Active

### linux-dev-workstation

Responsible for:

- Dotfiles
- GNOME configuration
- Package installation
- Bootstrap scripts
- Terminal environment

---

### ai-knowledge-base

Responsible for:

- Technical research
- Knowledge base
- Tool evaluation
- Architecture decisions
- Documentation
- Component organization of each AI platform
- Setup automation of the target platforms and adopted components (ADR-007; not implemented yet, T-125)

---

## Planned

### ai-workspace

Not created yet (confirmed on 2026-11-13).

Its new purpose has not been defined yet.

Original responsibilities, moved to this repository on 2026-12-02 (ADR-007):

- OpenCode configuration
- Claude Code configuration
- Codex CLI configuration
- Gemini CLI configuration
- Cursor configuration
- Platform adapters (ADR-005)
- Shared agents
- Shared skills
- Shared MCPs
- Shared prompts
- Shared workflows

---

# Existing Automation

Already implemented

- Dotfiles synchronization
- GNOME export/import
- Package installation
- Bootstrap scripts

Planned

- AI bootstrap
- Automatic MCP installation
- Automatic Agent installation
- Automatic Skill installation
- Automatic environment validation

---

# Current Gaps

The following areas require research:

- Better Agent ecosystem
- Specialized Subagents
- Reusable Skills
- Additional MCP Servers
- Additional Plugins
- Prompt libraries
- Engineering methodologies
- AI workflows
- LSP ecosystem
- Cross-platform compatibility

---

# Constraints

Recommendations should prioritize:

- Open Source
- Active maintenance
- Excellent documentation
- Provider independence
- Cross-platform compatibility
- Reusability
- Automation
- Long-term maintainability

Recommendations should avoid:

- Duplicate functionality
- Vendor lock-in
- Abandoned projects
- Unnecessary complexity
- Tools that overlap with already installed capabilities unless they provide a clear improvement.

---

# Research Focus

The objective is **not** to discover every available tool.

The objective is to build a high-quality AI ecosystem that:

- Works across the five target platforms, with OpenCode (OpenCode 2, ADR-012) as the current primary platform.
- Is modular.
- Is reproducible.
- Can be automatically installed through a bootstrap process (implemented in this repository; ADR-007, T-125).
- Maximizes productivity while minimizing maintenance.

---

# Research Preferences

When multiple tools solve the same problem, recommendations should prioritize:

1. Reusable across multiple AI platforms.
2. Provider-agnostic solutions.
3. CLI-first tools.
4. Open-source projects.
5. Active maintenance.
6. Excellent documentation.
7. Modular architecture.
8. Easy automation.
9. Integration with Git-based workflows.
10. Long-term scalability.

Quality is preferred over quantity.

A smaller, well-integrated ecosystem is preferred over a large collection of overlapping tools.

---
# Notes

This document should be updated before every new research cycle.

The installed components listed above were last verified on 2026-07-02. Versions v1.1 and v1.2 only update platform priorities and repository responsibilities; v1.3 records the OpenCode 2 target and the plugin notes of ADR-012.

Its purpose is to inform the AI about the current workstation state so recommendations are personalized and avoid unnecessary duplication.
