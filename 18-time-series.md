# Phase 18: Time Series
### Beaconing, seasonality and change, done properly

**Effort:** 8 to 12 hours
**Output:** A beaconing detector and a seasonality-aware anomaly baseline
**Spine contribution:** the temporal features in the capstone's detection layer

---

> **The problem.** A host is beaconing to a command and control server every 60 seconds with 30% jitter. Your threshold-based alerting cannot see it, because the volume is tiny and the destination looks like a CDN. The signal is in the timing, not the content, and nothing in the roadmap so far looks at timing properly.

## 1. What the roadmap did badly

Phase 2 detected DNS exfiltration with one entropy feature. That is a point-in-time test. **Most interesting security signal is temporal:** regularity, change, and deviation from a learned rhythm. One entropy lab was not enough.

---

## 2. The three questions

| Question | Method | Security use |
|---|---|---|
| Is this regular? | Periodicity detection | C2 beaconing |
| Has the pattern changed? | Change point detection | Compromise, new software, config drift |
| Is this value unusual given the time? | Seasonal decomposition plus residual anomaly | Volume anomalies that respect business hours |

---

## 3. Beaconing detection

Malware calling home on a timer produces regular intervals. Humans and normal software do not.

```python
import numpy as np, pandas as pd

def beacon_features(timestamps: np.ndarray) -> dict:
    """timestamps: sorted epoch seconds for one (src,dst) pair"""
    if len(timestamps) < 8:
        return None
    d = np.diff(timestamps)

    # 1. Low dispersion of intervals = regular
    mad = np.median(np.abs(d - np.median(d)))
    cv  = np.std(d) / (np.mean(d) + 1e-9)

    # 2. Interval histogram concentration
    hist, _ = np.histogram(d, bins=min(50, len(d)))
    p = hist / hist.sum()
    interval_entropy = -(p[p > 0] * np.log2(p[p > 0])).sum()

    # 3. Autocorrelation at the dominant lag
    s = pd.Series(d)
    acf1 = s.autocorr(lag=1) if len(s) > 2 else 0.0

    # 4. Jitter tolerance: fraction of intervals within 10% of the median
    jitter_ratio = np.mean(np.abs(d - np.median(d)) < 0.10 * np.median(d))

    # 5. Payload size consistency (pass sizes in if available)
    return {"median_interval": float(np.median(d)), "mad": float(mad), "cv": float(cv),
            "interval_entropy": float(interval_entropy), "acf1": float(acf1),
            "jitter_ratio": float(jitter_ratio), "n_connections": len(timestamps)}
```

**`jitter_ratio` is usually the strongest single feature.** Modern C2 adds random jitter precisely to defeat naive interval checks, so measure the proportion within a tolerance band rather than the variance alone.

### The evasion arms race, which you must mention

| Evasion | What breaks | What still works |
|---|---|---|
| Random jitter up to 50% | Variance-based detection | Jitter ratio, FFT on a long window |
| Long sleep, hours between calls | Short observation windows | Multi-day windows |
| Traffic shaping to mimic normal | Interval analysis | Payload size consistency, destination rarity |
| Domain fronting, legitimate CDN | Destination reputation | Volume and timing against that host's baseline |

**Lab 18.1:** generate synthetic beacons at 0%, 10%, 30% and 50% jitter. Measure detection rate for each feature at each jitter level. **Produce the table. It is a genuinely useful piece of detection engineering research** and the kind of thing you can show.

### FFT, for long windows

```python
from scipy.signal import periodogram
counts = series.resample("1min").count().values     # events per minute
freqs, power = periodogram(counts - counts.mean())
dominant_period_min = 1 / freqs[np.argmax(power)]
peak_ratio = power.max() / power.mean()             # how dominant the peak is
```

**`peak_ratio` above about 10 means a strong periodic component.** This survives jitter better than interval statistics because it integrates over the whole window.

---

## 4. Seasonality, and why fixed thresholds fail

```python
from statsmodels.tsa.seasonal import STL

stl = STL(series, period=24*60, robust=True).fit()    # daily cycle on minute data
resid = stl.resid
threshold = resid.std() * 3
anomalies = resid[np.abs(resid) > threshold]
```

**Why this matters:** 500 logins at 10am is normal, 500 logins at 3am is not. A fixed threshold either misses the second or fires constantly on the first. **Decompose into trend, seasonal and residual, then look for anomalies in the residual.**

Security data has multiple seasonalities: daily (business hours), weekly (weekends), monthly (patch Tuesday, month-end finance jobs), and annual (holidays). **MSTL handles more than one period.**

**Lab 18.2:** take a month of real log counts from Project 4. Compare a fixed threshold against STL residual detection. **Count the alerts each produces and inspect 20 from each.** The fixed threshold will fire on every weekday morning.

---

## 5. Change point detection

"When did this host's behaviour change?" is a better question than "is this host anomalous now".

```python
# pip install ruptures
import ruptures as rpt

algo = rpt.Pelt(model="rbf", min_size=30).fit(signal)
changepoints = algo.predict(pen=10)      # pen controls sensitivity
```

**Where this earns its place:**
- Incident scoping: when did the compromise start, which is the question an IR lead actually asks
- Detecting a new persistence mechanism as a step change in a process count
- Spotting a config change nobody recorded
- Finding when a detection rule silently stopped firing, which is a real and common failure

**That last one is underrated.** Run change point detection on your own detection volumes. A rule that goes quiet because a log source broke looks exactly like a quiet period, and nobody notices for months.

**Lab 18.3:** run change point detection over your own alert volume per rule. Investigate anything that drops to zero and stays there.

---

## 6. Forecasting, and when not to bother

Prophet and similar tools forecast expected volume so you can alert on deviation.

**Honest position:** forecasting is usually overkill for security. STL decomposition plus residual thresholds gets you most of the value at a fraction of the complexity. **Use forecasting when you need a predicted value with an interval**, for example capacity planning or alerting on "35% below expected", which catches a broken log source.

---

## 7. Features for the capstone

```python
TEMPORAL_FEATURES = {
    "hour_sin", "hour_cos",            # cyclic encoding, so 23:00 is near 00:00
    "dow", "is_weekend", "is_business_hours",
    "events_last_5m", "events_last_1h", "events_last_24h",
    "rate_change_1h_vs_24h",           # burst detection
    "time_since_last_event",
    "deviation_from_host_baseline",    # this host's own normal for this hour
    "deviation_from_peer_baseline",    # its peer group's normal
    "beacon_jitter_ratio", "beacon_peak_ratio",
    "days_since_first_seen",           # novelty
}
```

**Cyclic encoding matters.** Encoding hour as 0 to 23 tells the model that 23:00 and 00:00 are 23 apart. Sine and cosine encoding puts them adjacent, which is the truth.

---

## 8. Interview angle

**"How would you detect C2 beaconing?"**
Interval regularity with jitter tolerance, interval entropy, FFT peak ratio over a long window, payload size consistency, destination rarity. Then the evasion table, because the follow-up is always "what if they add jitter".

**"Why not just use a threshold on event volume?"**
Seasonality. Decompose first, alert on the residual. Then give the 10am versus 3am example.

**"How do you work out when a compromise started?"**
Change point detection on relevant signals, which is a better framing than point anomaly detection for incident scoping.

**"What is a detection failure nobody notices?"**
A rule that silently stops firing because a log source broke. Change point detection on your own alert volumes catches it.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Beacon detection falls apart above 20% jitter | Variance-based features | Use jitter ratio and FFT peak ratio over a longer window |
| Alerts fire every weekday at 9am | Fixed threshold on seasonal data | Decompose first, alert on the residual |
| Change point detection flags everything | Penalty too low | Tune the penalty against known changes before trusting it on unknown ones |
| A detection rule silently stopped firing months ago | Nobody monitored their own alert volumes | Run change point detection on your rule output. This finding alone justifies the phase |
| Hour-of-day feature behaves strangely at midnight | Encoded 0 to 23 as a number | Sine and cosine encoding |

## 9. Checkpoint

1. Name the three temporal questions and the method for each.
2. Why is jitter ratio stronger than interval variance for beacon detection?
3. Name three beacon evasions and what still detects each.
4. What does FFT peak ratio measure and why does it survive jitter?
5. Why do fixed volume thresholds fail on security data?
6. Name four seasonalities present in enterprise security data.
7. Give two incident response uses for change point detection.
8. Why encode hour of day as sine and cosine?
9. When is forecasting worth the complexity over STL residuals?

Next: `19-multimodal.md`
