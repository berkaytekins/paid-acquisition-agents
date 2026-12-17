<!-- Layer: Acquire -->
# Paid Acquisition Agents

> **TL;DR:** An agent team that runs the full paid acquisition loop: creative briefs, video, image and voiceover production in 6 languages, publishing after human approval, weekly performance, a power-curve LTV forecast, and budget proposals that are applied only after a human says yes.

`13 agents` · `6 voiceover languages` · `3 aspect ratios` · `2 human gates` · part of the [AI Growth Stack](https://github.com/berkaytekins/ai-growth-stack)

```mermaid
flowchart LR
  subgraph CREATE[Creative loop]
    BR[Brief from the<br/>market x angle x persona matrix] --> SB[Storyboard]
    SB --> AS[Images, UI cards,<br/>voiceover in 6 languages]
    AS --> RE[Render every<br/>ratio x language]
    RE --> QA[Creative QA]
  end
  QA --> G1{Human approves<br/>the creatives}
  G1 --> PUB[Publish via MCP,<br/>paused or at planned budget]
  subgraph LEARN[Performance loop]
    PUB --> WP[Weekly performance]
    WP --> LTV[LTV forecast<br/>power curve]
    LTV --> BM[Budget proposal]
  end
  BM --> G2{Human approves<br/>the budget change}
  G2 --> AP[Apply via ads MCP]
  WP -. winning angles .-> BR
```

## Why I built it

Paid acquisition for a software product runs on two slow loops. Making a localized video ad takes days of briefing, design, voiceover and editing, so teams test few ideas. Deciding where the money goes depends on what a customer is worth, and that number arrives months after the click. I wanted to make producing a tested idea cheap, and to make budget decisions on a forecast of value instead of on last week's cost per signup.

## The approach

**The product is the source of truth for every ad, and money never moves without a person.** A capability map, read from the website and the product's own interface, decides what an ad may claim. Creatives are produced as code: a storyboard drives image generation, UI cards, voiceover and a programmatic render, so one approved idea becomes every language and aspect ratio. On the other side, a power-curve LTV forecast turns early revenue into a maximum allowed acquisition cost per channel and market, and the budget manager proposes changes against it. Two gates stop everything that matters: creatives before they publish, and budgets before they change.

## Architecture

Two loops that feed each other:

- **Creative loop.** The strategist picks an angle from performance data, the storyboard writer turns it into scenes, the asset agents produce images, product UI cards and voiceover, the renderer composes every variant, and creative QA checks brand, claims and platform specs. A human approves the batch, then the publisher uploads it.
- **Performance loop.** Weekly performance reads results by market, angle, persona and creative. The LTV forecaster updates cohort value from billing and CRM data. The budget manager proposes reallocations, a human approves them, and they are applied through the ads MCP server.

Details in [docs/architecture.md](docs/architecture.md). The video format is in [docs/creative-template.md](docs/creative-template.md), the forecast method in [docs/ltv-forecast.md](docs/ltv-forecast.md).

## The agents

| Agent | Role | Tier | Engine |
|---|---|---|---|
| [creative-strategist](docs/agents/creative.md#creative-strategist) | Writes briefs from the market x angle x persona matrix, picks hooks from performance data | T0 | Claude Opus |
| [capability-mapper](docs/agents/creative.md#capability-mapper) | Reads the website and the product interface, keeps the capability map current | T0, owns the map | Claude Sonnet |
| [storyboard-writer](docs/agents/creative.md#storyboard-writer) | Scene by scene script, on-screen text, voiceover text and timing per aspect ratio | T0 | Claude Opus |
| [image-generator](docs/agents/creative.md#image-generator) | Backgrounds, device mockups and scenes from the brand kit and reference images | Writes assets | Codex worker, orchestrated by Claude |
| [ui-card-builder](docs/agents/creative.md#ui-card-builder) | Product UI cards in the app's real component language, with neutral sample data | Writes assets | Claude Sonnet |
| [voiceover](docs/agents/creative.md#voiceover) | Voiceover in 6 languages, timed to the storyboard | Writes assets | ElevenLabs API |
| [localizer](docs/agents/creative.md#localizer) | On-screen text, end cards and market-specific trust messages | Writes assets | Claude Sonnet |
| [renderer](docs/agents/creative.md#renderer) | Composes scenes as React components and exports every ratio x language | Writes renders | Remotion |
| [creative-qa](docs/agents/creative.md#creative-qa) | Brand kit, claims against the capability map, safe zones and platform specs | T0 | Claude Opus |
| [publisher](docs/agents/performance.md#publisher) | Uploads approved creatives, paused or at the planned budget | After gate 1 | Claude Sonnet + ads MCP |
| [weekly-performance](docs/agents/performance.md#weekly-performance) | Weekly report by channel and creative, fatigue and winning angles | T0 | Scripts + Claude Sonnet |
| [ltv-forecaster](docs/agents/performance.md#ltv-forecaster) | Cohort LTV from billing and CRM data with a power curve | T0 | Scripts + Claude Sonnet |
| [budget-manager](docs/agents/performance.md#budget-manager) | Reallocation proposals by marginal efficiency and LTV to CAC | After gate 2 | Claude Opus + ads MCP |

## Guardrails

- **No claim without a capability.** Every on-screen line and voiceover sentence is checked against the capability map. If the product does not do it, the ad cannot say it.
- **Gate 1: creatives.** Nothing is uploaded until a human approves the rendered batch. The publisher uploads ads paused or at the planned budget, never above it.
- **Gate 2: budgets.** The budget manager only proposes. A human approves each change before it is applied.
- **Dry run first.** The ads MCP server validates every change without applying it unless the call is explicitly live. A kill switch can freeze all writes, accounts are pinned, and new campaigns are always created paused.
- **Scripts compute, models explain.** Performance numbers, cohort revenue and the curve fit come from scripts. The model explains them and drafts the proposal.
- **The forecast knows its limits.** No extrapolation beyond about four times the observed period, and every forecast is shown with a confidence band.
- **No real people.** Scenes, names and faces in generated images are invented. Product screens use neutral sample data.

## Walkthrough

A fake example.

1. **Brief.** Weekly performance shows that the "save time on quotes" angle beats the others for one persona in one market. The strategist writes a brief for two new hooks on that angle and extends it to two more markets.
2. **Storyboard.** The writer produces a four-scene script (hook, two product steps, outcome, end card) with on-screen text, a voiceover line per scene and timings, in 9:16, 1:1 and 16:9.
3. **Assets.** Claude briefs a Codex worker to generate the scene backgrounds and device mockups from the brand kit and two reference images. The UI card builder renders the two product steps as cards in the app's real component style. ElevenLabs produces the voiceover in six languages, and the localizer writes the on-screen text and end cards per market.
4. **Render.** Remotion composes the scenes, syncs motion to the voiceover and exports every ratio and language from one composition.
5. **QA.** Creative QA flags one line that promises a feature the capability map marks as "coming soon". The storyboard writer rewrites it, and the affected variants are re-rendered.
6. **Gate 1.** The human reviews the batch and approves it. The publisher uploads the ads paused, named by the convention so every result can be traced back to market, angle and persona.
7. **Learn.** A few weeks later, the LTV forecaster updates the cohort curves. The budget manager proposes moving budget toward the market where the forecast value supports a higher acquisition cost.
8. **Gate 2.** The human approves one of two proposed changes. It is applied through the ads MCP server and logged.

## Stack

Claude Code (orchestrator, subagents) · Claude Opus and Sonnet · Codex workers for image generation · ElevenLabs API · Remotion (React) · Meta Ads, Google Ads and LinkedIn Ads (MCP, with a custom write server) · Stripe · HubSpot · Python for cohort analysis and curve fitting

---
*Tool showcase. The code is private; this repo explains what the tool does and how it works.*
