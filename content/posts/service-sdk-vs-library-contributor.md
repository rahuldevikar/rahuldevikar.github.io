---
title: "Service-Side SDK Contributor vs. Library Contributor — Two Very Different Games"
date: 2026-02-27
description: "What I learned contributing to both enterprise SDKs at Microsoft and foundational Python libraries like tox and virtualenv"
tags: ["open-source", "sdk", "python", "microsoft", "engineering"]
showToc: true
---

I contribute to two very different kinds of open source: **service-side SDKs** (Agent 365 at Microsoft) and **community libraries** (tox, virtualenv, pip). On the surface they're both "open source." In practice, they require completely different mindsets.

<!--more-->

## The SDK Contributor

When I ship a new version of the Agent 365 Python SDK, I'm thinking about:

- **A service contract.** The SDK talks to a live backend. If the API changes, the SDK must change — and it must keep working for everyone already using the old version.
- **Multi-language parity.** Whatever I ship in Python, the .NET and Node.js SDKs need to match. Three languages, one behavior contract.
- **Enterprise constraints.** Auth flows, token lifetimes, retry policies, government cloud compliance — none of this is optional.
- **Versioning pressure.** Breaking changes aren't just inconvenient — they break production systems for paying customers.

The feedback loop is tight. If something is wrong, internal teams at Microsoft will tell you within hours. The blast radius of a bad release is enormous and very visible.

## The Library Contributor

When I submit a PR to tox or virtualenv, the world looks different:

- **No backend.** The tool runs entirely on the user's machine. There's no service to coordinate with.
- **Millions of implicit users.** Every CI pipeline that runs `tox` is depending on my code. But they'll never file a bug report — they'll just see a red build and blame something else.
- **Maintainer trust.** I don't own these repos. Every PR goes through a maintainer who has deep context I might not have. The review process is collaborative, rigorous, and sometimes long.
- **Backward compatibility is sacred.** These tools have been around for years. You can't just refactor something because it's cleaner — you have to prove it doesn't break existing workflows.

The feedback loop is slow. A PR might sit for days. A released bug might take weeks to surface. But the impact is massive — tox alone is used by thousands of Python projects.

## Where They Overlap

Despite the differences, both taught me the same core lessons:

**Test obsessively.** In Agent 365, I write E2E tests against live services. In tox, I write unit tests that simulate every platform quirk. Different targets, same discipline.

**Think about the consumer, not the code.** SDK users want a three-line integration. tox users want `tox -e py312` to just work. In both cases, the best code is the code nobody has to think about.

**Versioning is a communication tool.** A semver bump in an SDK tells enterprise teams "check the changelog." A semver bump in tox tells CI pipelines "this is safe to auto-upgrade." Same mechanism, different audiences.

**Write for reviewers, not compilers.** At Microsoft, my PRs are reviewed by teammates who know the codebase. In tox, my PRs are reviewed by maintainers who have years of context I lack. In both cases, clear commit messages and small diffs win.

## The Surprising Skill Transfer

Working on SDKs made me a better library contributor:

- I think about **API surface** before writing code — what will the public interface look like in two years?
- I instinctively write **migration paths** instead of breaking changes.
- I respect **CI as a first-class user** — because at Microsoft, broken CI means broken releases for thousands of developers.

Working on libraries made me a better SDK engineer:

- I learned to **write code that works without a safety net** — no service to fall back on, no telemetry to catch issues.
- I got comfortable with **async community review** — patience, clarity, and thorough PR descriptions.
- I developed an instinct for **minimal surface area** — every public API is a commitment.

## Which Should You Try?

If you're choosing where to start contributing:

**Start with libraries** if you want to learn how open source communities work — review culture, contribution guidelines, the rhythm of async collaboration.

**Start with SDKs** if you want to learn how production software ships — versioning, multi-platform testing, enterprise requirements, and the pressure of real users depending on your code.

**Do both** if you want to become the kind of engineer who can build anything and contribute anywhere. That's what I'm aiming for.

---

*The best engineers I know don't just build products or just contribute to libraries — they do both, and each makes the other better.*
