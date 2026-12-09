# 2027 roadmap

## FutureStack AI · November–December 2027

FutureStack already supports versioned architecture comparisons and deterministic workload replay. In the ticketing example, database replicas gain independent processing slots, increasing modeled write capacity. Calibrating the simulator against a small real service would make the resulting architecture comparison more informative. [Ticketing experiment and assumptions](https://github.com/IkhlasQass19/FutureStack-AI#reproduce-the-ticketing-experiment) · [Simulator semantics](https://github.com/IkhlasQass19/FutureStack-AI/blob/main/docs/simulation.md)

- **November.** Run a local containerized API and database behind a ticketing-style load generator. Collect throughput, p95, errors and queue behavior across three load levels. Model a shared write bottleneck and calibrate service times against a subset of the measurements.
- **December.** Compare observed and simulated behavior on a held-back workload. Expose parameter sources, topology assumptions and residuals in a downloadable report. Add a replay preset for the calibrated ticketing experiment and a test for saturated shared write capacity.
- **Release gate.** The same workload file drives the load test and the simulation. Publish observed versus predicted p95 and error rate, compute or infrastructure assumptions, and the main discrepancy for each topology.

[Full 2027 portfolio calendar](https://github.com/IkhlasQass19/IkhlasQass19/blob/main/ROADMAP.md)

After the release, review issues, CI failures, and dependency updates monthly. Re-run the demo or benchmark smoke test each quarter.
