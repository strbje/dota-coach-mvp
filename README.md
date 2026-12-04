# Dota Coach MVP

A Dota 2 coaching tool for carry players who want to decide what to practise after a match. The product connects a coaching priority to observable match evidence and makes incomplete data visible.

**Product owner: Viktor Rendov.** I define the supported player scenarios, decide which observations justify advice and review how the interface explains uncertainty. I use AI-assisted development to iterate on the product and its rules.

## What a player can do

| Scenario | Implemented experience | Boundary |
| --- | --- | --- |
| Prepare for a lane | Enter the allied and opposing lane pairings to get a pre-game plan. | The supported scenario is Lifestealer carry. An unknown matchup may have no difficulty assessment. |
| Review a match | Select the player and inspect coaching priorities, farm intervals, purchases and available combat evidence. | Post-match rules support a confirmed position-one carry. Lifestealer has additional handling. Signals depend on provider coverage. |
| Practise a goal | Accept a supported challenge and track eligible subsequent matches. | Missing observations stay pending or unavailable. The same match cannot count twice toward the same goal. |
| Compare historical win rates | Inspect participant records over 7- and 30-day windows, compare sides and review a series of matches. | Coverage is shown alongside each window. Missing histories do not count as zero. |

## From a match to a recommendation

1. **Identify the player and supported role.** OpenDota provides match and roster records. STRATZ supplies supported role or event evidence when available. The post-match flow explains when the role cannot be established.
2. **Check the available observations.** Purchases can support item timing. A time series can support a farm interval. Missing samples cannot establish what happened during that interval.
3. **Apply a defined rule.** Carry rules and supported hero overrides select priorities. The interface distinguishes an observed value from a reference threshold and makes available evidence inspectable.
4. **Give the player a next action.** The player can review a specific interval or accept a supported goal. A nearby death or team event alone cannot establish the cause of a slowdown.

The win-rate view uses an equal-weight average of participants with available rates, shows how many are covered and excludes the selected match from its own historical comparison. It is descriptive context, with no validated prediction of the next game's outcome.

## Interface

The following images are real browser captures of the application with synthetic fixtures from November 2026. The player interface shown here is in Russian.

![Pre-game lane plan for a Lifestealer carry fixture](docs/evidence/player-experience/pre-game-desktop.webp)

![Post-match carry review with a timeline and accessible evidence](docs/evidence/player-experience/post-match-desktop.webp)

[Mobile win-rate view](docs/evidence/player-experience/winrates-mobile.webp) · [Capture notes](docs/evidence/player-experience/README.md)

## Product and research scope

The lane planner, post-match carry review, challenge tracking and win-rate views are implemented. The repository also contains research on map coordinates and lane-matchup cohorts. Those studies do not establish player-facing map accuracy or calibrated matchup predictions. Broader role coverage and measured effects on player improvement remain outside the demonstrated scope.

[Post-match design](docs/POST_MATCH_V2.md) · [Farm intervals](docs/FARM_INTERVALS.md) · [Win-rate methodology](docs/WINRATES.md) · [Provider fields](docs/OPENDOTA_FIELDS.md) · [Benchmarks](docs/BENCHMARKS.md)

## Run locally

Use Node.js 20.9 or later. Copy the tracked environment template to a local environment file and configure any provider access you use. Keep credentials server-side. Some analyses require STRATZ role evidence and can report an unavailable state without it.

```bash
cp .env.example .env.local
npm ci
npm run dev
```

Open the local application and choose the pre-game, post-match or win-rate view. For development, the project scripts include type checking, unit tests, benchmark tests and design checks. See [the design system](docs/DESIGN_SYSTEM.md) and [the data-source notes](docs/DATA_SOURCES.md) for additional context.
