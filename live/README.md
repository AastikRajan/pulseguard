# PulseGuard — Live FHIR Monitor (static demo)

Self-contained. Open `index.html` via any static host (GitHub Pages). No backend.

These cases were scored by connecting our deployed EWS to the VitalDB FHIR live simulator (https://api.vitaldb.net) and running it second-by-second, then packaged.

These are recorded cases. The deployed model was trained on all VitalDB cases, so this page shows
the integration with a live data feed. It is not a test of accuracy; for that, see `BENCHMARK_FINAL.md`.

Scope: the simulator REPLAYS VitalDB (the data the model was built on), so this is a
FHIR-integration proof + streaming eval, not a prospective cohort.
