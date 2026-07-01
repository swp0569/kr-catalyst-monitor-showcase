# Korean Small-Cap Event Research & Monitoring System

> A sanitized showcase of matched-control research and prospective event monitoring across
> Korean equities under the 2026 listing-rule changes. This is a discretionary research tool,
> not an automated trading system or investment advice.

## Research question

The project began by testing whether market-making designation could explain unusual selloffs and
subsequent rebounds in Korean small-cap equities. Rather than treating the initial narrative as a
trading rule, the research compared the designated group with a size- and market-matched control
and then tested competing event and flow explanations.

## Method and result

- Built a feature and event-study pipeline across **2,614 KOSPI and KOSDAQ stocks**.
- Compared **503 stocks with usable market-making data** against a **503-stock matched control**,
  stratified by market and capitalization.
- Tested return, volatility, flow, and event behavior instead of relying on the original causal
  story.
- **Rejected the proposed market-making mechanism**: designation alone did not explain the
  observed behavior.
- Event and catalyst variables provided the only useful within-pool discrimination, but subsequent
  execution tests did **not** establish a mechanical trading edge.

The negative result is part of the product: the system is designed to falsify weak narratives,
preserve the evidence, and move only defensible observations into prospective monitoring.

## Conceptual architecture

![Conceptual architecture](docs/architecture.svg)

The diagram shows research responsibilities only. It does not disclose screening thresholds,
trigger definitions, model parameters, polling schedules, or production topology.

## Research and engineering highlights

- **Universe-scale feature engineering** — preserves broad market coverage before applying
  research labels or matched-sample tests.
- **Matched-control design** — separates market and size effects from the mechanism under test.
- **Event-study workflow** — links public events with subsequent conditional outcomes while
  retaining null and adverse results.
- **Research/live separation** — offline analysis produces versioned research outputs; the monitor
  consumes only approved outputs and records prospective observations.
- **Operational safeguards** — halted-name handling, bounded alerting, scheduled rescreening, and
  structured logs support unattended monitoring without automated execution.

## Prospective intraday learning

Minute-bar sources retain only a short history, so trajectories are collected *prospectively*:
each monitored event registers its instrument for minute-bar capture, and a parsing stage turns
the trajectories into **capturability features** — how much of a move remains for a
realistically-delayed entry, how early momentum relates to the day's shape, and which event and
instrument profiles historically produced *tradeable* (gradual) moves rather than untradeable
instant spikes. The accumulated profile feeds back into alerts as a qualitative setup grade, and
an automated end-of-day AI brief summarizes each session's observations against the accumulated
statistics. Definitions, thresholds, and scoring parameters remain confidential.

## Status and limitations

The evidence is concentrated in the first half of 2026 and therefore reflects a limited market
regime. Prospective out-of-sample collection began in July 2026. Alerts provide historical
context for human review; they are not buy or sell signals.

## Scope and confidentiality

This showcase excludes exact selection rules, thresholds, event mappings, scoring logic,
instrument-level outputs, source code, credentials, and operational configuration. It documents
the research design, falsification process, and monitoring workflow only.
