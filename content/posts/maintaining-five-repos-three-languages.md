---
title: "How I Maintain 5 Repos, 3 Languages, and My Sanity"
date: 2026-02-24
description: "Practical cross-repo maintainability patterns — from security automation to dependency management across the Agent365 ecosystem."
tags: ["devops", "open-source", "github-actions", "security", "maintainability", "ci-cd"]
showToc: true
---

## The Scale

Here's what my typical week looks like:

```
5 repositories × 3 languages × 22+ contributors each = a lot of PRs
```

The [Agent365](https://github.com/microsoft/Agent365-Samples) ecosystem spans:

- **Agent365-dotnet** — C# / .NET (22 contributors)
- **Agent365-nodejs** — TypeScript / Node.js (20 contributors)
- **Agent365-python** — Python (22 contributors)
- **Agent365-devTools** — C# CLI (23 contributors)
- **Agent365-Samples** — Multi-language samples (31 contributors)

That's **118 contributors total** generating pull requests in three different languages, using three different build systems, with three different sets of ecosystem conventions.

Here's how I keep it all moving without burning out.

## Pattern 1: Security as Infrastructure

The single highest-leverage work I did was building a **unified security automation layer** and deploying it identically across all 5 repos.

### What I shipped

[PR #219](https://github.com/microsoft/Agent365-Samples/pull/219) — *Add security workflows: pre-commit hooks, dependency review, CodeQL*

Every repo now has:

```yaml
# .pre-commit-config.yaml (identical across all repos)
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    hooks:
      - id: check-yaml
      - id: check-json
      - id: detect-private-key
      - id: check-merge-conflict
  - repo: https://github.com/gitleaks/gitleaks
    hooks:
      - id: gitleaks
```

Plus GitHub Actions workflows for:
- **CodeQL** — Static analysis for security vulnerabilities
- **Dependency Review** — Block PRs that introduce known-vulnerable dependencies
- **Gitleaks** — Detect accidentally committed secrets

### Why this matters

Before this, security checks were inconsistent. Some repos had partial coverage, others had none. Now, **every PR across every repo** goes through the same security gauntlet. One investment, five times the coverage.

## Pattern 2: Structured Dependency Management

Each repo has a `DEPENDENCIES.md` with an auto-generated dependency diagram. I contributed scripts (`generate_dependency_diagram.py` for Python, `generate-dependencies.ps1` for .NET, `generate-package-dependencies.js` for Node.js) that produce visual maps of internal package relationships.

This solves a real problem: when you have 12+ packages in a monorepo, knowing *what depends on what* prevents cascading breaking changes.

```
Agent365 Python Package Dependency Tree:

microsoft-agents-a365-tooling
├── microsoft-agents-a365-runtime
├── microsoft-agents-a365-notifications
└── microsoft-agents-a365-observability-core

microsoft-agents-a365-tooling-extensions-openai
└── microsoft-agents-a365-tooling

microsoft-agents-a365-tooling-extensions-semantickernel
└── microsoft-agents-a365-tooling
```

## Pattern 3: AI-Assisted Code Review

Each repo has a `CLAUDE.md` and `.claude/` directory — context files that help AI coding tools (GitHub Copilot, Claude Code) understand the repo's architecture, conventions, and review standards.

The devTools repo even has dedicated agents for:
- **PR comment resolution** — Addressing reviewer feedback
- **Task generation** — Breaking down issues into implementable tasks
- **Code review** — Automated review against repo conventions

This isn't replacing human review — it's augmenting it. When I'm reviewing 24 PRs in a month, having AI pre-screen for style, convention, and obvious issues lets me focus on architecture and design.

## Pattern 4: The Issue-PR Discipline

Every meaningful change starts with an issue. Here's a real example from this month:

1. **Issue filed**: [Add Presence Scopes to Blueprint](https://github.com/microsoft/Agent365-devTools/issues/220) — feature request with clear problem statement
2. **PR opened**: Implementation with tests
3. **Review cycle**: 2 comments, addressed, merged
4. **Cross-repo propagation**: If the change affects SDK contracts, matching PRs go to dotnet, python, and nodejs

This discipline is what makes 5-repo maintenance sustainable. Without it, you're herding cats.

## Pattern 5: E2E Tests as the Integration Contract

The Samples repo runs end-to-end tests across every platform:

| Sample | Framework | Language |
|--------|-----------|----------|
| OpenAI Agent | OpenAI SDK | Python |
| Agent Framework | Microsoft Agent Framework | Python |
| Google ADK | Google ADK | Python |
| OpenAI Agent | OpenAI SDK | Node.js |
| LangChain Agent | LangChain | Node.js |
| Semantic Kernel | Semantic Kernel | .NET |
| Agent Framework | Microsoft Agent Framework | .NET |

If a change in the Python SDK breaks a sample, we know before it ships. These E2E tests are the **integration contract** between the SDK repos and the Samples repo.

## The Human Side

Maintaining this many repos is as much a people challenge as a technical one. Some things I've learned:

- **Review velocity matters.** A PR that sits for a week kills contributor momentum. I aim for 24-hour turnaround.
- **Consistency builds trust.** When contributors see the same patterns across all repos, they onboard faster.
- **Automation is kindness.** Every manual step you remove is a contributor you unblock.
- **Credit your contributors.** The Agent365 repos have 118 contributors combined. Every one of them chose to spend their time making this ecosystem better.

## The Result

The Agent365 ecosystem is in active development, growing steadily, and shipping real packages to NuGet, PyPI, and npm. The security posture is consistent. The CI is green. The docs are current.

That's not because any one person is a hero. It's because the systems are designed to make the right thing easy and the wrong thing hard.

---

*Want to contribute? Pick any repo — the onboarding experience is the same everywhere:*
- 🔵 [.NET](https://github.com/microsoft/Agent365-dotnet) · 💚 [Node.js](https://github.com/microsoft/Agent365-nodejs) · 🐍 [Python](https://github.com/microsoft/Agent365-python)
