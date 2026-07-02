# PulseGuard — Live FHIR Monitor (static demo)

Self-contained. Open `index.html` via any static host (GitHub Pages). No backend.

These cases were scored by connecting our deployed EWS to the VitalDB FHIR live simulator (https://api.vitaldb.net) and running it second-by-second, then packaged.

## Publish on GitHub Pages
1. Copy this whole folder into your showcase repo (e.g. as `live/`).
2. Commit and push.
3. In the repo, Settings -> Pages -> deploy from branch. The page will be at
   `https://<user>.github.io/<repo>/live/`.

Honest scope: the sim REPLAYS VitalDB (the data the model was built on), so this is a
FHIR-integration proof + streaming eval, not a prospective cohort.
