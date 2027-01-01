<p align="center"><img src="docs/images/v127-logo.png" width="370" alt="Send It Dashboard"></p>

# Built by racers. For racers.

A purpose-built SimHub dashboard for **Le Mans Ultimate**: strategy, race information and practice feedback.

[Stable release](https://github.com/SendItRacing/SendItDashboard/releases/latest) · [1.2.10 beta](https://github.com/SendItRacing/SendItDashboard/releases/tag/v1.2.10) · [Quick guide](docs/Quick-Guide.pdf) · [All releases](https://github.com/SendItRacing/SendItDashboard/releases)

![Race display](docs/images/v127-race.png)

## Start here

1. Download the Setup EXE from the desired release. Close LMU first.
2. Open **Send It Dashboard** in SimHub. Home shows the installed version, available verified update and most recent saved practice session.
3. In Modules arrange Data and Lap Time; Settings > Bindings assigns wheel or keyboard inputs.
4. Home > Updates: enable Include Beta releases if you want beta updates. Choose Download & Install and confirm. Compatible signed releases install without a separate installer window; Windows may request administrator permission. SimHub restarts. Older installed clients need one final conventional setup.

## What's new in 1.2.10 beta

- In-app updates: one confirmation, signed manifest and installer checksum verification, automatic restart and existing backup/rollback. No separate installer window with compatible releases. Windows UAC may still appear.
- Discover contains only six highlights: Auto Refuel, Dynamic Fuel Save, Damage & Repairs, Dynamic Pit Duration, Setup Memory and Pit Speed Warning. No search or categories.
- Dashboard layout and driving calculations are unchanged from 1.2.8.

### Included from 1.2.7

- New identity and Home; separate Sessions tab; Discover highlights with illustrative samples.
- Focused module thumbnails, grouped Training settings and Smart Bindings.
- Live slip indicator stays in Modules > Data > Appearance, independent of Training.
- Updates reachable from Home and the header; signed release-channel mechanism.
- New dashboard revision 1.0.46 with Si in Empty / Idle and ignition-off state; consistent Strategy refill font size.
- Existing driving calculations retained. Setup Insights remains under construction.

## Features
### Auto Refuel

One dedicated input applies the calculated fuel or VE refill to the selected pit menu.

![Auto Refuel](docs/images/v127-autorefuel.png)

### Dynamic Fuel Save

Live consumption, next-lap targets, refill and estimated Fuel Ratio.

![Dynamic Fuel Save](docs/images/v127-strategy.png)

### Damage and repairs

Damage percentages, detachable parts and native repair estimates when available.

![Damage and repairs](docs/images/v127-damage.png)

### Dynamic Pit Strategy

Stationary service estimate changes with selected tyres, refuel and repairs.

![Dynamic Pit Strategy](docs/images/v127-pit.png)

### Pit speed warning

Green when safe; red when speeding with limiter active.

![Pit speed warning](docs/images/v127-limiter.png)

### Setup Memory

Only changed supported settings, with garage adjustment and matching confirmation.

![Setup Memory](docs/images/v127-setup.png)

### Tyre wear

Remaining life and rolling wear per lap with temperature and rapid-wear alerts.

![Tyre wear](docs/images/v127-tyres.png)

### Slip angle

Adaptive comparison with learned cornering reference; not a physical optimum.

![Slip angle](docs/images/v127-slip.png)

### Hypercar SoC

Class-aware battery status.

![Hypercar SoC](docs/images/v127-soc.png)

### Electronics

Signed cumulative changes and brake bias percentage.

![Electronics](docs/images/v127-electronics.png)

### Relative

Class, ahead/behind gap and catch ETA where available.

![Relative](docs/images/v127-relative.png)

### Delta OFF

Small improvement indication even when the delta display is hidden.

![Delta OFF](docs/images/v127-delta.png)

### Practice lap summary

Compare valid lap and sector times with previous personal best.

![Practice lap summary](docs/images/v127-popup.png)

### Stint analysis

Best/ideal lap, consumption, wear and slip distribution; practice, ignition off.

![Stint analysis](docs/images/v127-stint.png)

### Modules

Arrange and enable data and lap modes. Damage and Pit Strategy use contextual controls.

![Modules](docs/images/v127-modules.png)

### Smart Bindings

One input, separate driving and garage actions. Optional native hold.

![Smart Bindings](docs/images/v127-bindings.png)

### Session History

Local archive with filters, stint/lap detail, CSV export and explicit clear.

![Session History](docs/images/v127-history.png)

> Illustrations use sample data. Availability depends on class, vehicle and LMU telemetry. The beta is for testing; install outside an active race. Setup Insights is under construction. No external telemetry plugins required. PC stats require MSI Afterburner / RTSS integration.
