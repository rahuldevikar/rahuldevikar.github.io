---
title: "Shipping One SDK Across Three Languages — Lessons From Agent365"
date: 2026-02-26
description: "What I learned maintaining the same SDK surface across C#/.NET, Python, and Node.js/TypeScript — and why polyglot maintainability matters more than ever."
tags: ["sdk", "microsoft", "open-source", "dotnet", "python", "typescript", "architecture"]
showToc: true
---

## The Challenge

Imagine you need to ship the same developer experience — notifications, observability, tooling, runtime — across **three entirely different ecosystems**:

| Repository | Language | Package Manager | Build System | Test Framework |
|-----------|----------|----------------|-------------|---------------|
| [Agent365-dotnet](https://github.com/microsoft/Agent365-dotnet) | C# | NuGet | `dotnet build` | xUnit |
| [Agent365-python](https://github.com/microsoft/Agent365-python) | Python | PyPI | `uv build` | pytest |
| [Agent365-nodejs](https://github.com/microsoft/Agent365-nodejs) | TypeScript | npm | `pnpm build` | Jest |

That's not three repos — it's three **worlds** with different idioms, package conventions, dependency management philosophies, and community expectations.

As a lead contributor and maintainer of all five Agent365 repositories (plus [Agent365-devTools](https://github.com/microsoft/Agent365-devTools) in C# and [Agent365-Samples](https://github.com/microsoft/Agent365-Samples) spanning all three), I've lived this challenge daily.

## What "Same SDK" Actually Means

The Agent365 SDK provides four core capabilities:

1. **Observability** — Tracing, caching, monitoring for agent applications
2. **Notifications** — Agent notification services and event models
3. **Runtime** — Core utilities and extensions for agent execution
4. **Tooling** — Developer tools, MCP integration, and framework extensions

Each of these must feel *native* in every language. A Python developer expects `snake_case` methods and `with` context managers. A C# developer expects `async/await` with `IDisposable`. A TypeScript developer expects Promises and builder patterns.

### The Package Matrix

Here's what we ship — every row must stay in sync:

| Capability | .NET (NuGet) | Python (PyPI) | Node.js (npm) |
|-----------|-------------|--------------|--------------|
| Notifications | `Microsoft.Agents.A365.Notifications` | `microsoft-agents-a365-notifications` | `@microsoft/agents-a365-notifications` |
| Observability | `Microsoft.Agents.A365.Observability` | `microsoft-agents-a365-observability-core` | `@microsoft/agents-a365-observability` |
| Runtime | `Microsoft.Agents.A365.Runtime` | `microsoft-agents-a365-runtime` | `@microsoft/agents-a365-runtime` |
| Tooling | `Microsoft.Agents.A365.Tooling` | `microsoft-agents-a365-tooling` | `@microsoft/agents-a365-tooling` |

Plus framework-specific extensions for **Semantic Kernel**, **LangChain**, **OpenAI**, **Claude/Anthropic**, **CrewAI**, **Azure AI Foundry**, and **Google ADK** — each in their respective languages.

## Three Hard Lessons

### 1. API Design Is a Translation Problem

The biggest mistake in multi-language SDKs is designing the API in one language and "porting" it. Instead, I learned to design at the **concept level** first:

- What is the developer trying to do?
- What is the idiomatic way to express that in each language?
- Where must we stay consistent (naming, behavior) vs. where must we diverge (syntax, patterns)?

For example, the observability tracing API uses `IDisposable` scopes in C#, context managers in Python, and `try/finally` patterns in TypeScript — but the **trace hierarchy and semantics are identical** across all three.

### 2. CI/CD Must Be Unified But Not Identical

Each repo has its own GitHub Actions workflows, but we standardized on common patterns:

- **Security**: Pre-commit hooks, gitleaks, CodeQL scanning — identical across all repos
- **Testing**: Each uses its native framework but follows the same test taxonomy (unit → integration → E2E)
- **Versioning**: Semantic versioning with synchronized release cadences
- **Dependency review**: Automated dependency scanning in every PR

I authored the security workflow suite ([PR #219](https://github.com/microsoft/Agent365-Samples/pull/219)) and propagated it across all five repositories.

### 3. Documentation Is The Real Product

With 31 contributors across the Samples repo alone, documentation becomes the single source of truth. I established:

- **CONTRIBUTING.md** in every repo with language-specific setup guides
- **DEPENDENCIES.md** with auto-generated dependency diagrams
- **HOW_TO_BUILD.md** with step-by-step build instructions
- **CLAUDE.md** for AI-assisted development context

The Samples repo serves as the primary onboarding resource — with E2E test status badges for every platform:

| Sample | Status |
|--------|--------|
| Python OpenAI | ✅ Passing |
| Python Agent Framework | ✅ Passing |
| Node.js LangChain | ✅ Passing |
| .NET Semantic Kernel | ✅ Passing |

## The Numbers

Across all Agent365 repos in a single month:

- **12 commits** across 5 repositories
- **13 PRs opened** (merged across dotnet, python, nodejs, devTools, Samples)
- **24 PRs reviewed** across all 5 repos
- **Security workflows** deployed to every repository
- Coordinated releases across **3 package managers** (NuGet, PyPI, npm)

## What I'd Tell My Past Self

If you're about to maintain an SDK across multiple languages:

1. **Invest in code generation** early. Even partial generation (API stubs, test scaffolds) saves weeks.
2. **Make your CI the contract**. If it passes in all three languages, ship it.
3. **Don't fight the idioms**. A "consistent" API that feels foreign in every language is worse than one that feels native in each.
4. **Security is cross-cutting**. Build it once, deploy everywhere.
5. **Contributors are your users**. If a new contributor can't build and test in 5 minutes, your docs have failed.

---

*The Agent365 SDKs are open source — contributions welcome across all platforms:*
- 🔵 [.NET](https://github.com/microsoft/Agent365-dotnet) · 💚 [Node.js](https://github.com/microsoft/Agent365-nodejs) · 🐍 [Python](https://github.com/microsoft/Agent365-python) · 🎯 [Samples](https://github.com/microsoft/Agent365-Samples) · 🔧 [DevTools](https://github.com/microsoft/Agent365-devTools)
