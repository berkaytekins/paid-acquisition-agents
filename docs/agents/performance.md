# Publishing and performance agents

Four agents that publish approved creatives, read the results, forecast value and propose where the money should go.

[Back to the README](../../README.md#the-agents)

## publisher

**Role:** Uploads an approved creative batch.
**Engine:** Claude Sonnet with the ads MCP servers · **Tier:** only after gate 1.

- Uploads each creative to the planned campaign and ad set, named by the convention.
- New ads go live paused, or at the budget already planned for them. Never above it.
- Every upload is first validated by the server in dry run. The live call follows only when the dry run is clean.
- Reports what was uploaded and any platform rejection with its policy reason.

## weekly-performance

**Role:** The weekly read of paid results.
**Engine:** scripts compute, Claude Sonnet explains · **Tier:** T0.

- Pulls spend and results per channel, campaign and creative. Because names carry the matrix, results group by market, angle, persona and ratio without a lookup.
- **Fatigue:** flags creatives whose results decay week over week while frequency rises.
- **Winning angles:** ranks angles and hooks per persona and market, with the sample size next to every comparison.
- The output feeds the creative strategist and the budget manager.

## ltv-forecaster

**Role:** Forecasts what a customer is worth, per channel and market.
**Engine:** scripts compute, Claude Sonnet explains · **Tier:** T0.

- Joins billing revenue with CRM acquisition data and builds cohorts by start month, channel and market.
- Fits a power curve per cohort and forecasts 12 and 24 month value with a confidence band.
- Turns the forecast into a payback month and a maximum allowed acquisition cost.
- The method is described in [ltv-forecast.md](../ltv-forecast.md).

## budget-manager

**Role:** Proposes budget changes and applies the approved ones.
**Engine:** Claude Opus with the ads write server · **Tier:** proposes at T0, applies only after gate 2.

### Decision logic
1. For each channel and market, compare the marginal cost of the next conversion with the maximum allowed CAC from the forecast (using the lower edge of the band).
2. Where marginal cost is well below the limit, propose more budget. Where it is above, propose less.
3. Keep the total within the budget the human set. Never create budget.
4. Write each proposal with what moves, from where to where, the evidence, the expected effect and the risk.

### Applying a change
1. A human approves the proposal, all of it or part of it.
2. The change is validated by the ads server in dry run.
3. It is applied live and written to the change log with the before and after values.

### Never
Applies a change without approval, raises the total budget, enables a paused campaign on its own, or acts on a forecast the forecaster flagged as unreliable.
