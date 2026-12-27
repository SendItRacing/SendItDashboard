# Send It Dashboard

A purpose-built SimHub dashboard for **Le Mans Ultimate**. Fuel and Virtual Energy strategy, clear race information, and high-visibility warnings in one display.

[Download latest release](https://github.com/SendItRacing/SendItDashboard/releases/latest) · [Quick guide](docs/Quick-Guide.pdf) · [All releases](https://github.com/SendItRacing/SendItDashboard/releases)

![Send It Dashboard — Fuel Save](docs/images/04-fuel-save.png)

## Get started

1. Download the setup EXE from Releases.
2. Install outside an active race. Enable the plugin if SimHub asks.
3. Open Send It Dashboard in SimHub and assign your wheel controls.

## Features

### Main display

Fuel-only and Virtual Energy cars. Live fuel/energy estimates, delta, session data and tyre wear.

![Main display](docs/images/01-lmp2-overview.png)

### Hybrid & Virtual Energy

Energy strategy and SoC where supported. Magenta above 95%, red below 10%.

![Hybrid & Virtual Energy](docs/images/02-hypercar-overview.png)

### Tyres

Remaining wear is shown to one decimal; small values show average wear per lap to two decimals. A red badge highlights sudden heavy loss for 10 seconds. Tyre colours follow operating temperature.

![Tyres](docs/images/26-tyre-wear-alert.png)

### Low battery SoC

A red SoC badge highlights a battery below 10%.

![Low battery SoC](docs/images/25-soc-low.png)

### Electronics

See active settings and changes from the current outing.

![Electronics](docs/images/03-electronics.png)

### Fuel Save

Compare projected consumption with stint targets and required saving.

![Fuel Save](docs/images/04-fuel-save.png)

### Hypercar controls

ARB, power map and brake migration appear when supported.

![Hypercar controls](docs/images/05-hypercar-controls.png)

### Relative

Nearest eligible cars ahead and behind, with class badges, last lap and catch ETA when available.

![Relative](docs/images/06-relative.png)

### Setup Memory

Review changed settings in IGN OFF, plus calculated fuel ratio on supported cars.

![Setup Memory](docs/images/09-setup-memory-fuel-ratio.png)

### Lap timing

Lap-time modes, class-best purple delta and predicted class position.

![Lap timing](docs/images/20-predicted-class-position.png)

### Faster Class Warning

An early cyan alert when a higher-class car is estimated to be closing; independent of lap validity.

![Faster Class Warning](docs/images/12-faster-class-warning.png)

### Warnings

High-visibility alerts for rapid recognition.

<table>

<tr><td width="50%"><b>Pit limiter</b><br><img src="docs/images/10-pit-limiter.png" width="100%" alt="Pit limiter"></td><td width="50%"><b>Engine off</b><br><img src="docs/images/11-engine-off.png" width="100%" alt="Engine off"></td></tr>

<tr><td width="50%"><b>Faster class approaching</b><br><img src="docs/images/12-faster-class-warning.png" width="100%" alt="Faster class approaching"></td><td width="50%"><b>Yellow flag</b><br><img src="docs/images/13-yellow-flag.png" width="100%" alt="Yellow flag"></td></tr>

<tr><td width="50%"><b>Blue flag</b><br><img src="docs/images/14-blue-flag.png" width="100%" alt="Blue flag"></td><td width="50%"><b>Car alongside</b><br><img src="docs/images/15-side-by-side.png" width="100%" alt="Car alongside"></td></tr>

<tr><td width="50%"><b>Low-speed traffic warning</b><br><img src="docs/images/16-slow-car-warning.png" width="100%" alt="Low-speed traffic warning"></td><td width="50%"><b>Lift & coast</b><br><img src="docs/images/17-lift-and-coast.png" width="100%" alt="Lift & coast"></td></tr>

<tr><td width="50%"><b>Electronics change</b><br><img src="docs/images/19-electronics-change.png" width="100%" alt="Electronics change"></td><td width="50%"><b>Idle</b><br><img src="docs/images/18-idle.png" width="100%" alt="Idle"></td></tr>

</table>

## Controls

| Bind | Action |
| --- | --- |

| Auto Refuel | Apply calculated refill to the pit menu |

| Data Module | Cycle lower pages / toggle Setup Memory in garage |

| Toggle Lap-Time Module | Show or hide lap-time module |

| Change Lap-Time Mode | Cycle lap-time and prediction modes |

| Toggle Delta | Show or hide delta display |

## What changed in 1.1.0

See the [release notes](CHANGELOG.md) and [full release history](https://github.com/SendItRacing/SendItDashboard/releases).

## Support

Report issues through GitHub with your build number, car, session and a screenshot if possible.

*Images are illustrative renders of the 1.1.0 dashboard with example telemetry, not live recordings. Features depend on car and telemetry availability.*
