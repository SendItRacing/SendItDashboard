# Send It Dashboard 1.1.0

A stable milestone for the Le Mans Ultimate dashboard, based on the validated 1.0.38 build.

## Highlights
- Standalone native LMU fuel and Virtual Energy strategy, Fuel Save targets and one-button Auto Refuel.
- Data pages, class-coloured Relative badges, physical gaps, last laps and Catch ETA; faster-class warning independent of lap validity.
- Four lap-time modes, class-best purple delta and predicted class position.
- Garage Setup Memory for on-track electronics changes and calculated Fuel Ratio for VE cars.
- Tyre remaining with one decimal and running wear-per-equivalent-lap estimate with two decimals, visible after 10% of a lap. Immediate rapid-wear alert holds for ten seconds.
- Per-wheel carcass temperature colours relative to the native tyre optimum (fallback target 80 C).
- Previous full-canvas yellow warning restored; no experimental local-sector approach blink.
- Streamlined SimHub plugin controls: four bind thumbnails, update controls at the top right and shared bindings across dashboard/overlay instances.
- Native scoring and reusable snapshots, deduplicated property publishing, reduced repeated calculations and lightweight diagnostics.
- Version-matched illustrated user guide, signed installer, automatic update check and dashboard revision management.

## Notes
- Fuel Ratio is the ratio of summed measured Fuel/VE consumption across up to five matched clean completed laps. It is an estimate, not the game's exact internal recommendation. Full-stint comparison will continue in later builds.
- Existing dashboard revision 1.0.24 and all runtime strategy behaviour from 1.0.38 retained.
- LMU only; availability varies by class, vehicle and telemetry. Damage estimates and Pit Stop ETA are not included.
- Install outside an active race. No extra plugins are required beyond SimHub and LMU's enabled telemetry.

