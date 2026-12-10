# Build Factory Intelligence 360

**BESS Dispatch Lab** helps a factory energy manager see whether a battery schedule will keep the next shift below the peak already recorded this billing period. It also reveals what happens if an evening shift overruns after the schedule has been planned.

## Run

Extract the runnable release and open **index.html** in Edge, Chrome, or Firefox. No installation, server, account, or API key is needed. CSVs stay in browser memory. Changes to battery or billing inputs take effect when you select **Run simulation**.

Use the default two-shift profile for a quick demo. Then turn on **Production overrun → Replay** and download the hourly plan to audit the increase in billing demand. The demo profiles are synthetic. To supply your own data, use the format in **sample.csv** with 24 one-hour intervals, starting at hour 0.

## Reproducible demo

With the included two-shift profile, 600 kWh of capacity, a 200 kW inverter, and a prior 380 kW billing peak:

| Run | Peak without battery | Peak with battery | Incremental demand charge with battery |
|---|---:|---:|---:|
| Forecast | 488.0 kW | 379.6 kW | ₹0 |
| 20% evening overrun | 585.6 kW | 471.8 kW | ₹41,291 |

Forecast operating cost for the modeled day falls from ₹103,750 to ₹52,868, including wear and the incremental demand charge. These figures are simulation results. Full monthly bills, capital costs, payback, and real factory savings have not been measured.

## Engineering

- [Dispatch model and assumptions](docs/model.md)
- [Codex Evidence Pack](docs/evidence-pack.md)
- [Judge demo and one-month validation plan](docs/submission.md)
- [Contributor instructions](AGENTS.md)

Run `node --test` with Node.js 20 or later. GitHub Actions runs the same suite and packages the offline release when enabled.
