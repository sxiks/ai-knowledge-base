# Research Context

## Project Purpose

Build a complete, maintainable and reproducible AI development ecosystem.

The objective is not to collect the largest number of tools.

The objective of adoption is to identify the smallest set of high-quality tools that together provide a complete AI-assisted software development environment. Research itself is exhaustive (see `research-goals.md` · Selection Policy).

This repository provides the knowledge, the decisions and the setup automation that applies them (ADR-007). Operating system packages and dotfiles are materialized by `linux-dev-workstation` (see Desired End State).

---

Version: v1.3
Last Updated: 2026-12-02

---

# Developer Profile

Current level

- Programming student

Current knowledge

- Python
- HTML
- CSS
- JavaScript

Learning goals

- AI Engineering
- Machine Learning
- Data Analysis
- Software Engineering
- Linux

---

# Long-Term Goals

The ecosystem should support:

- Daily software development
- AI-assisted programming
- Code review
- Specification Driven Development
- Automation
- Knowledge management
- Development across the ten domains listed in `research-goals.md` (ADR-009): backend, UI/UX design, frontend, cybersecurity, AI engineering, machine learning, data analysis, data engineering, DevOps and infrastructure, and mobile

---

# Design Principles

Always prioritize

- Simplicity
- Reproducibility
- Automation
- Provider independence
- Reusability
- Scalability
- Long-term maintainability

Avoid

- Duplicate tools
- Vendor lock-in
- Unmaintained repositories
- Over-engineering
- Unnecessary complexity

---

# Desired End State

Starting from a clean Debian installation:

git clone

↓

bootstrap.sh

↓

Automatic installation

↓

Ready-to-use AI workstation

This end state is achieved by `linux-dev-workstation` (system, dotfiles and packages) and by this repository (AI platforms and adopted components; ADR-007). The setup automation is not implemented yet (T-125).

`ai-knowledge-base` documents components, their compatibility and how each platform organizes skills, agents, plugins and MCP servers (ADR-005), and automates the setup of what it adopts once each step has been tested (ADR-007).

---

# Expected Deliverables

Research should recommend:

- Platforms
- Ecosystems
- Agents
- Subagents
- Skills
- MCP Servers
- Plugins
- LSPs
- Utilities
- Workflows
- Methodologies

Every recommendation must include technical justification.
