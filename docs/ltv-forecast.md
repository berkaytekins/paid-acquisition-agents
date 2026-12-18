# LTV forecast: the power curve

[Back to the README](../README.md)

A method from mobile user acquisition, adapted to subscription revenue. The numbers below are a worked example.

## The problem

Budget decisions need to know what a customer acquired today is worth. For a subscription product, that value builds up over months or years, long after the ad spend. Waiting for real lifetime value means deciding too late. Using the first month's revenue alone undervalues every channel that brings customers who stay.

## The idea

Revenue retention per cohort decays in a predictable shape. Many customers leave early, and those who stay leave more and more slowly. A power law describes that shape well:

```
r(t) = a · t^(-b)
```

- `t` is the month since acquisition.
- `r(t)` is the share of the cohort's first-month revenue still coming in at month `t`.
- `a` and `b` are fitted per cohort, channel and market. A small `b` means revenue that holds up.

Cumulative LTV is the first-month revenue multiplied by the sum of `r(t)` up to the horizon. Because `r(t)` flattens, the cumulative curve is concave: it keeps rising, more slowly each month.

```mermaid
xychart-beta
  title "Cumulative LTV per customer (example cohort)"
  x-axis "Month" [1, 2, 3, 4, 5, 6, 9, 12, 18, 24]
  y-axis "Value" 0 --> 1200
  line [100, 180, 250, 315, 370, 420, 545, 650, 810, 940]
```

## Data

| Source | What it gives |
|---|---|
| Billing (Stripe) | Monthly recurring revenue per customer, upgrades, downgrades, churn |
| CRM | The acquisition channel, campaign and market of each customer, from first-party attribution |

Customers are grouped into cohorts by the month they started and by channel and market. Each cohort's revenue over time becomes its retention curve.

## Fit and forecast

```mermaid
flowchart LR
  D[Cohort revenue by month] --> F[Fit a and b<br/>on the observed months]
  F --> CHK{Enough months?<br/>Fit quality OK?}
  CHK -->|no| POOL[Borrow from a pooled<br/>curve for the channel]
  CHK -->|yes| EX[Extrapolate to the horizon]
  POOL --> EX
  EX --> BAND[Confidence band]
  BAND --> OUT[LTV, payback,<br/>max allowed CAC]
```

- **Horizons.** 12-month LTV for budget decisions, because it matches the payback window. 24-month LTV as the headline number for strategy.
- **Limit.** No extrapolation beyond about four times the observed period. A cohort with three months of data can be forecast to twelve, not to twenty-four.
- **Uncertainty.** Every forecast has a band, wider for young or small cohorts. The budget manager uses the lower edge for decisions.
- **Small cohorts** borrow the shape of a pooled curve for their channel until they have enough data of their own.

## Output

Per channel and market:

| Field | Meaning |
|---|---|
| LTV 12 and LTV 24 | Forecast value per customer, with a band |
| Payback month | When cumulative value passes the acquisition cost |
| Max allowed CAC | The highest acquisition cost that still meets the target LTV to CAC ratio |
| Max allowed cost per signup | The same limit, translated through the signup to paying conversion rate |

These limits are the input to the [budget manager](agents/performance.md#budget-manager).

## Division of labor

The cohort build, the curve fit and the band are computed by scripts. The model explains the result: which cohorts moved, why the band is wide, and what that means for the budget. It never adjusts a fitted number.
