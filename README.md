# Send It Dashboard

A purpose-built SimHub dashboard for **Le Mans Ultimate**: strategy, race information and practice feedback in one clear display.

[Stable release](https://github.com/SendItRacing/SendItDashboard/releases/latest) · [1.2.4 beta](https://github.com/SendItRacing/SendItDashboard/releases/tag/v1.2.4) · [Quick guide](docs/Quick-Guide.pdf) · [All releases](https://github.com/SendItRacing/SendItDashboard/releases)

![Race display](docs/images/v124-01-race.png)

## Start here

1. Download the signed Setup EXE from the release you want. Install outside an active race.
2. Open Send It Dashboard inside SimHub.
3. Set up Modules and assign your wheel controls in Settings > Bindings.
4. Include Beta releases in Settings > Updates only if you want beta updates.

## New SimHub interface

Modules opens by default, with Data / Lap Time. Training has its own page, and Settings contains General / Bindings / Updates. Verified update availability stays visible in the header across tabs.

![Modules](docs/images/v124-simhub-modules.png)

![Training](docs/images/v124-simhub-training.png)

![Bindings](docs/images/v124-simhub-bindings.png)

## Dashboard pages

### Race

Fuel / VE strategy, lap timing, class position, brake bias and four-wheel tyre monitoring.

![Race](docs/images/v124-01-race.png)

### Hypercar & battery

Magenta SoC at high charge, red at low charge; fuel/energy and electronics depend on class.

![Hypercar & battery](docs/images/v124-02-hypercar.png)

### Low SoC & tyre wear

Red small wear badges highlight rapid loss for 10 seconds; temperature colours follow native targets.

![Low SoC & tyre wear](docs/images/v124-15-low-soc.png)

### Controls

Changes from the current outing, brake bias percentages and supported electronics.

![Controls](docs/images/v124-04-hypercar-controls.png)

### Strategy

Fuel Save targets, calculated Fuel Ratio and refill. Ratio is an estimate, not the native internal recommendation.

![Strategy](docs/images/v124-05-strategy.png)

### Relative

Class badges, ahead/behind gap and Catch ETA. Hide the page when alone.

![Relative](docs/images/v124-06-relative.png)

### Damage

Damage percentages, detachable parts and repair estimate when data is available.

![Damage](docs/images/v124-07-damage.png)

### Pit Strategy

Request holds the page until manual input or context reset. Selected tyres, refill, repairs and estimated stationary stop time; page navigation stays visible below the limiter warning.

![Pit Strategy](docs/images/v124-08-pit-strategy.png)

### Practice lap summary

Compare completed lap and sectors to recorded personal best. Configurable practice-only popup.

![Practice lap summary](docs/images/v124-09-lap-summary.png)

### Stint Analysis

Best and ideal times, best/average slip shares, sector gains and tyre wear.

![Stint Analysis](docs/images/v124-10-stint-analysis.png)

### Setup Memory

Changed on-track target values, signed garage adjustments and a green match mark.

![Setup Memory](docs/images/v124-11-setup-memory.png)

### Update notice

Build and verified update notice share one line on ignition-off and idle screens.

![Update notice](docs/images/v124-12-update-available.png)

## Flags & alerts

High-visibility flags, pit limiter, engine-off, nearby car and faster-class warnings. Warning visibility depends on the available telemetry and selected settings.

## Bindings

| Control | Action |
| --- | --- |
| Auto Refuel | Apply the calculated refill to the MFD |
| Data Module | Cycle enabled pages, dismiss automatic page / toggle setup memory in garage |
| Toggle Lap-Time Module | Toggle lap-time group |
| Change Lap-Time Mode | Cycle enabled modes |
| Toggle Delta | Toggle delta |

## Important notes

- LMU only; availability varies by vehicle, class and telemetry.
- Pit stop estimate is stationary service duration, not a total pit-lane loss.
- Adaptive slip references are empirical driving comparisons, not a physical tyre optimum.
- PC Stats needs MSI Afterburner integration and RivaTuner for FPS.
- Overlay opacity affects the black background only; enable transparency in the dashboard window.

## Release notes

[1.2.4 beta changes](docs/CHANGELOG-1.2.4.md) · [Release history](https://github.com/SendItRacing/SendItDashboard/releases)

## Support

Report your build, car, session and lap with a screenshot if possible.

*Illustrative renders and design previews with example telemetry, not live recordings.*
