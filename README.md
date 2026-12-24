# PulseGuard

PulseGuard is a research prototype that reads a patient's vital signs during surgery and warns, about 4 minutes ahead, that the patient is likely to get worse.

**[Open the live demo](https://aastikrajan.github.io/pulseguard/)** (runs in the browser, nothing to install)

![The demo: the risk curve (orange) rises and the alarm (green line) comes before the patient's oxygen drops (red line)](docs/demo.png)

One recorded case. Its alarm came 8 minutes before the event, earlier than the median of 4.3 minutes.

## Main result

Tested on 1,030 recorded surgeries that were set aside for testing (see [BENCHMARK_FINAL.md](BENCHMARK_FINAL.md)):

- **67% of its alarms are right.** Alarms at random moments would be right 12% of the time.
- **The cost: it catches only 12% of the risky moments** at that setting (about one false alarm per hour).

| Question | Result | Compared with |
|---|---|---|
| Can it rank risky moments above safe ones? | AUROC 0.849 | 0.5 is guessing |
| How precise is it over all settings? | AUPRC 0.454 | 0.123 is guessing |
| How early is the warning? | 4.3 minutes (median) | it looks 5 minutes ahead |
| Does it work in a second hospital without retraining? (a smaller model, low oxygen only) | AUROC 0.782 | 0.843 in the first hospital |

It watches for nine problems, among them low oxygen, low blood pressure and a racing heart. Scores for each are in [BENCHMARK_FINAL.md](BENCHMARK_FINAL.md).

## Run the demo locally

```bash
git clone https://github.com/AastikRajan/pulseguard.git
cd pulseguard
python -m http.server 8000   # then open http://localhost:8000
```

## Limits

- This is a research prototype, not a medical device. It has only been tested on recorded surgeries.
- Low blood pressure is the weak spot. The model finds few of these events early, and seven different approaches did not fix that.
- The demo replays recorded cases. The ECG and pulse waveforms are drawn for display; the numbers come from the recordings.
- A second results file (`live/bench.json`) lists a sensitivity of 0.215 at one false alarm per hour. This page and the demos use the lower figure, 0.12, from the evaluation on all 1,030 test surgeries (`benchmark_final.json`).
- The cases under [/live/](https://aastikrajan.github.io/pulseguard/live/) were scored with a model trained on all surgeries, so that page shows the software running and is not a test of accuracy.
- This repository holds the demo and the results. The training code and the patient data are not here, so the scores cannot be reproduced from it alone.

## How it was built

The data is [VitalDB](https://vitaldb.net), a public set of recordings from Seoul National University Hospital: 5,151 surgeries, 35 signals, one reading per second. Each 30-second window becomes a set of features (level, trend, variability), and gradient-boosted trees score the risk for the next five minutes. One fifth of the surgeries was set aside for testing before the model was chosen. The second hospital is UC Irvine, from the MOVER dataset.

Built by [Aastik Rajan](https://github.com/AastikRajan).
