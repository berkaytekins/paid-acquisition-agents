# Architecture

## Creative pipeline

```mermaid
sequenceDiagram
  participant H as Human
  participant O as Orchestrator
  participant CS as creative-strategist
  participant CM as capability-mapper
  participant SW as storyboard-writer
  participant A as Asset agents
  participant R as renderer
  participant QA as creative-qa
  participant P as publisher

  O->>CM: refresh the capability map
  O->>CS: brief from the matrix and last week's results
  CS-->>O: brief (market, angle, persona, hook)
  O->>SW: storyboard
  SW-->>O: scenes, text, voiceover lines, timings
  par in parallel
    O->>A: images (Codex worker)
    O->>A: UI cards
    O->>A: voiceover x 6 languages
    O->>A: on-screen text and end cards
  end
  O->>R: compose and export every ratio x language
  R-->>O: renders
  O->>QA: check brand, claims, specs
  QA-->>O: pass, or fixes per variant
  O->>H: gate 1: the rendered batch
  H->>O: approve
  O->>P: upload paused or at planned budget
```

## The creative matrix

Every creative is one cell of a matrix:

| Dimension | Example values (fake) |
|---|---|
| Market | UK, DE, IT, FR, ES, TR |
| Angle | save time on quotes, win more deals, look professional |
| Persona | owner of a small team, sales lead, operations manager |
| Ratio | 9:16, 1:1, 16:9 |

### Naming convention

```
{market}{variant}_{date}_{angle}_{persona}_{ratio}
DE04_0114_QuoteSpeed_SalesLead_9x16
```

Because the name carries the matrix, the weekly report can group results by any dimension without a lookup table. A winning angle in one market becomes a brief for the next market.

## Budget loop

```mermaid
flowchart LR
  WP[Weekly performance<br/>spend, signups, cost per signup<br/>by channel x market x creative] --> LTV[LTV forecaster<br/>cohort value and<br/>max allowed CAC]
  LTV --> BM[Budget manager<br/>marginal efficiency<br/>and LTV to CAC]
  BM --> PR[Proposal: what to move,<br/>from where, to where, why]
  PR --> H{Human}
  H -->|approve| DRY[Ads MCP dry run]
  DRY --> LIVE[Live change]
  LIVE --> LOG[(Change log)]
  H -->|reject| BM
```

- The budget manager compares the marginal cost of the next conversion in each channel and market with the maximum allowed acquisition cost from the forecast.
- A proposal says what to move, from where to where, the evidence, and the expected effect. It never exceeds the total budget the human set.
- The approved change is first validated by the server in dry run, then applied live, then logged.

## Triggers

| When | What runs |
|---|---|
| On demand | A creative batch for a new angle or market |
| Weekly | Performance report, fatigue check, strategist briefs |
| Weekly, after the report | LTV forecast refresh, budget proposals |
| Before every creative batch | Capability map refresh |

## Failure handling

- **Claim mismatch:** creative QA sends the variant back to the storyboard writer with the line and the capability entry. Only the affected variants are re-rendered.
- **Asset failure:** a failed image or voiceover is regenerated for that scene only. The render waits until every asset exists.
- **Platform rejection:** the publisher reports the policy reason and the creative goes back through QA.
- **Forecast drift:** if a new cohort falls outside the confidence band of the previous forecast, the forecaster says so before the budget manager uses it.
