# mcdm26-ai-native-powerplatform-dev

Demo companion repository for [**AI-Native Power Platform Development: Building from the IDE**, prepared for **Microsoft Community Days Montreal 2026**](https://www.communitydays.org/event/2026-08-21/microsoft-community-days-montreal#sessions?id=1236475).

This repository is the working space for presentation-aligned demonstrations that show how Power Platform work can move from a browser-first experience to an **AI-native, IDE-centered workflow**. The goal is not to prove that one tool replaces every other tool. The goal is to show where AI-assisted development fits, where review gates still matter, and how to structure the work so the results stay reliable.

## What's being built

The demo product is **Poutine League** — an internal, gamified experience for discovering and rating Montreal poutines, built exclusively on Power Platform (Dataverse, Power Automate, Power Apps code apps, Copilot Studio agents). Start here, in order:

- [`PRODUCT.md`](PRODUCT.md) — functional vision: what the product does and for whom.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — technical design: data model, agents, flows, ALM.
- [`code-apps/DESIGN.md`](code-apps/DESIGN.md) — shared visual design system for the code apps.

These three documents are human-owned; see [`AGENTS.md`](AGENTS.md#foundational-documents) for how agents should treat them.

## Presentation companion

The [companion deck](https://github.com/rpothin/presentations-backstage/tree/main/completed/ai-native-power-platform-ide) uses this repository as a retained, exploratory journey across one Power Platform solution. It is not a transcript of one magic prompt or a claim of fully autonomous delivery; it is evidence of what an AI-assisted developer loop can produce when the surrounding harness, execution surfaces, and human gates are explicit.

The central message is: **the interface is moving; responsibility is not.** Skills and plugins guide and route work to existing MCP, SDK, CLI, connector, API, and service surfaces. People still own architecture, security, review, release, and operational accountability.

### Walkthrough path

| Step | Repository evidence |
|---|---|
| **Data model** | [`solutions/poutineleaguecore/`](solutions/poutineleaguecore/) contains the Dataverse tables, relationships, seed data, and solution artifacts. |
| **Application** | [`code-apps/employee-app/`](code-apps/employee-app/) contains the React/Vite/TypeScript Power Apps code app for submission, discovery, and leaderboard experiences. |
| **Automation** | The solution contains the supporting Power Automate cloud flows for submission review and nightly leaderboard updates. |
| **Agentic layer** | [`agents/fun-facts/`](agents/fun-facts/) contains the Copilot Studio source for the specialized Fun Facts backend agent. |
| **Reliability by default** | [`AGENTS.md`](AGENTS.md), [`PRODUCT.md`](PRODUCT.md), [`ARCHITECTURE.md`](ARCHITECTURE.md), [`code-apps/DESIGN.md`](code-apps/DESIGN.md), and the repository gates provide the harness and evidence trail around the work. |

## Implementation snapshot

The first end-to-end slice of Poutine League is taking shape across the Power Platform:

<p align="center">
  <img src="docs/images/dataverse-poutine-league-schema.png" width="800" alt="Dataverse tables and relationships for Poutine League">
</p>

**Dataverse foundation.** The schema includes the core Poutine League tables, relationships, and seeded Montreal restaurant data.

<p align="center">
  <img src="docs/images/poutine-league-employee-app.png" width="800" alt="Poutine League employee app browse screen">
</p>

**Employee experience.** The code app provides a browse view with search, tag filters, restaurant and price details, ratings, reviews, and try counts.

<p align="center">
  <img src="docs/images/nightly-leaderboard-flow.png" width="800" alt="Successful Power Automate nightly leaderboard snapshot run">
</p>

**Deterministic backend processing.** A nightly Power Automate flow aggregates leaderboard categories, replaces the previous snapshot entries, and writes the new results to Dataverse.

<p align="center">
  <img src="docs/images/fun-facts-agent.png" width="800" alt="Fun Facts Copilot Studio agent configuration">
</p>

**Agentic experiences.** The Fun Facts Copilot Studio agent is configured as a narrow, read-only backend agent with structured request/response handling, reusable skills, Dataverse access, and constrained web enrichment.

> [!NOTE]
> These screenshots capture the current Dev-environment implementation and sample data. The product UI, agent behavior, and automation details will continue to evolve during the demo build.

### Operating loop

The artifacts are produced through a repeatable loop rather than a single prompt:

1. **Inspect** live state, source, metadata, and dependencies.
2. **Plan** the smallest coherent change with dependencies visible.
3. **Act** through the execution surface appropriate to the task.
4. **Verify** live state and repository evidence independently.
5. **Gate and commit**, then inspect again because live state remains the source of truth.

The current demo focuses on this development loop. Deterministic CI/CD promotion and AI-powered operations remain future reliability work, not claims of production readiness.

## Session framing

Most attendees already know the traditional Power Platform maker experience in the browser. This repo supports a session that explores:

- why teams may want an IDE-centered workflow
- what tradeoffs come with that shift
- where AI agents help across the delivery lifecycle
- which review, approval, and ALM gates should remain human-controlled

## Technology areas being explored

The current working stack includes:

- [**GitHub Copilot App**](https://github.com/features/ai/github-app) and [**GitHub Copilot**](https://github.com/features/copilot)
- [**microsoft/power-platform-skills**](https://github.com/microsoft/power-platform-skills)
- [**microsoft/Dataverse-skills**](https://github.com/microsoft/Dataverse-skills)
- [**microsoft/skills-for-copilot-studio**](https://github.com/microsoft/skills-for-copilot-studio) and [**microsoft/copilot-studio-plugin**](https://github.com/microsoft/copilot-studio-plugin)
- [**Entire**](https://entire.io/)
- [**GitHub stacked PRs**](https://github.blog/changelog/2026-07-30-stacked-pull-requests-are-now-in-public-preview/)

> [!NOTE]
> If you want to reproduce the demo setup quickly, use:
> - Documentation: [`docs/tech-stack-readiness.md`](docs/tech-stack-readiness.md)
> - Script (Windows/PowerShell): [`scripts/tech-stack-readiness.ps1`](scripts/tech-stack-readiness.ps1)
