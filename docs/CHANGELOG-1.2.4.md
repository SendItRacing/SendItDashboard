# Send It Dashboard 1.2.4 — Public Beta 11

## New in 1.2.4

- Reworked SimHub interface: Modules (Data / Lap Time), Training and Settings (General / Bindings / Updates). Modules opens first. Cards, module previews, switches, ordering controls and a persistent verified update notice.
- Existing native wheel bindings and saved settings are retained. The data and lap-time modules can be enabled and reordered independently.
- Adaptive per-axle slip feedback based on native wheel data, without extra telemetry requests. References are empirical, not a physical tyre optimum.
- Optional practice-only high-contrast lap summary with personal-best comparison, sector differences and slip feedback, configurable from 2–15 seconds. Critical driving alerts take priority.
- Training session history and ignition-off Stint Analysis: best / ideal times, best / average slip shares, sector gains and last-on-track tyre remaining / mean wear. Setup Memory has more separation.
- Current session delta and predicted time use the same validated personal best and selected delta, with a matched native distance/time reference and guarded fallback. All-time delta logic is unchanged.
- Setup Memory retains changed on-track target values, updates signed garage adjustments and displays a green match mark. Unsupported controls are hidden where confirmed; unverified garage inputs remain track-only.
- Relative may automatically hide when alone, without changing the configured page order.
- Pit Request holds Pit Strategy until manual page input or context reset. Entry-only automatic selection still restores on exit. Damage and critical warning priorities are retained.
- Brake bias is displayed as a percentage; page name and dots remain visible below the pit limiter warning.
- Compact ignition-off / idle build and update footer. Updated dashboard thumbnail, illustrated quick guide and GitHub documentation.

## Notes

- LMU only. Availability varies by class, vehicle and telemetry. Pit stop time estimates stationary service, not full pit-lane loss.
- Fuel Ratio is calculated from matched measured Fuel/VE consumption, not the game's exact internal recommendation.
- Setup Insights is deferred. Training is optional and disabled by default.
- This is a beta (signed internal channel qc); stable users need not enable beta updates.
- Build 1.2.4 — BETA 11; dashboard revision 1.0.39. Install outside a race. Please report any delta anomaly or interface issue with your car, session and lap information.
