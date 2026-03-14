# Vibration Analysis — AI Predictive Maintenance

ISO 10816-3 compliant vibration analysis pipeline with Bayesian health forecasting and automated fault diagnosis for rotating machinery.

---

## Overview

This project processes raw waveform data from industrial machinery vibration sensors, extracts time-domain and frequency-domain features, detects anomalies, and forecasts equipment health over an 18-month horizon using a Bayesian linear degradation model.

Machines analyzed:
- Motor Compressor (CH-06, 1490 RPM)
- Cooling Pump (OAH-02, 1480 RPM)
- Jockey Pump (M1A, 2925 RPM)

Measurement periods: June 2024, September 2024, October 2024

---

## File Structure

```
vibration_analysis_v3.py   Main analysis script
README.md                  This file

Input files (upload to /content in Colab):
  A_CH-06_A_NAA_1490__Jun24.txt
  A_CH-06_A_NAA_1490__Sep24.txt
  A_CH-06_A_NAA_1490__Oct24.txt
  A_Cooling_Pump_OAH_02_M1H_1480_Jun24.txt
  A_Cooling_Pump_OAH_02_M1H_1480_Sep24.txt
  A_Cooling_Pump_OAH_02_M1H_1480_Oct24.txt
  A_Jockey_pump_M1A_2925__Jun24.txt
  A_Jockey_pump_M1A_2925__Sep24.txt
  A_Jockey_pump_M1A_2925__Oct24.txt

Output files (saved to /content in Colab):
  01_feature_trends.png
  02_fft_spectrum.png
  03_anomaly_detection.png
  04_waveform_comparison.png
  05_feature_heatmap.png
  06_bayesian_forecast.png
  07_health_gauge.png
  08_radar_health.png
  09_fault_signatures.png
  10_maintenance_gantt.png
  vibration_features_v3.csv
```

---

## Requirements

```
numpy
pandas
scipy
scikit-learn
matplotlib
```

Install with:

```bash
pip install numpy pandas scipy scikit-learn matplotlib
```

---

## Usage

### Google Colab

1. Open a new Colab notebook
2. Upload all `.txt` waveform files via the Files panel (they land in `/content/`)
3. Upload `vibration_analysis_v3.py` or paste its contents into a cell
4. Run the cell — all 10 plots and the CSV will be saved to `/content/`

### Local

```bash
# Place .txt files in the same directory as the script, then:
python vibration_analysis_v3.py
```

If running locally, change the two path constants near the top of the script:

```python
_all_files = glob.glob("/content/*.txt")   # change to your data directory
OUTPUT_DIR = "/content"                    # change to your output directory
```

---

## Pipeline Description

### 1. File detection

The script auto-detects waveform files using keyword matching — no hardcoded filenames are required. It matches machine names (e.g. `CH-06`, `Cooling`, `Jockey`) and periods (`Jun24`, `Sep24`, `Oct24`) against whatever `.txt` files are present. This handles filenames with spaces or underscores interchangeably.

### 2. Sampling frequency detection

Each waveform file stores data as four interleaved time-amplitude column pairs per row. The true sampling frequency is detected per file by reading only the first time column, avoiding the interleaving artifact that would otherwise produce a false Fs estimate.

Detected values:
- Motor Compressor: 7,680 Hz
- Cooling Pump: 2,560 Hz
- Jockey Pump: 2,560 Hz

### 3. Spike removal

Impulse spikes (e.g. 525 G, 1296 G) caused by transient mechanical events or sensor saturation are identified using a percentile threshold at P99.5 of the absolute amplitude. Flagged samples are replaced by linear interpolation from their nearest non-spike neighbours. The raw peak value is retained separately for reporting purposes.

This step is critical: without it, a single spike inflates RMS by up to 50x and renders ISO zone classification meaningless.

### 4. Feature extraction

Time-domain features computed on the spike-cleaned signal:

| Feature | Description |
|---|---|
| RMS | Root mean square — overall vibration energy level |
| Peak | Maximum absolute amplitude (raw, pre-cleaning) |
| Peak-to-peak | Full amplitude range (raw) |
| Crest factor | Cleaned peak / cleaned RMS — impulsiveness indicator |
| Kurtosis | Statistical impulsiveness — elevated values indicate bearing faults |
| Skewness | Asymmetry of the amplitude distribution |
| Shape factor | RMS / mean absolute value |

Frequency-domain features computed via FFT on the cleaned signal using the correct per-machine Fs:

| Feature | Description |
|---|---|
| Dominant frequency | Frequency bin with highest FFT amplitude |
| Spectral energy | Total power in the spectrum |
| Low band energy | 0 Hz to 40% of Nyquist — imbalance and alignment |
| Mid band energy | 40% to 80% of Nyquist — structural resonance |
| High band energy | 80% to Nyquist — bearing wear and high-frequency faults |

### 5. Anomaly detection

An Isolation Forest (n_estimators=300, contamination=0.15) is trained on all 13 features across all 9 records. Records with an anomaly score below the decision boundary are flagged. PCA is used to project the 13-dimensional feature space to 2D for visualization.

Note: with only 9 records, the model has no train/test split. The Isolation Forest result should be interpreted as an outlier indicator relative to the current dataset only, not as a validated classifier.

### 6. Health score

A composite Health Score from 0 to 100 is calculated for each record using six dimensions:

| Dimension | Weight | Basis |
|---|---|---|
| RMS | 30% | ISO 10816-3 zone boundaries |
| Kurtosis | 25% | Bearing fault literature thresholds |
| Crest factor | 18% | Impulsiveness severity |
| Spectral health | 12% | High-frequency energy fraction |
| Peak amplitude | 10% | Cleaned peak level |
| Anomaly score | 5% | Isolation Forest output |

A score of 100 represents a machine in new condition. A score below 20 indicates imminent failure risk.

### 7. Fault diagnosis

Four fault types are assessed using rule-based confidence scoring against literature-derived thresholds:

- Bearing wear — elevated kurtosis, high crest factor, high-frequency spectral energy
- Imbalance — elevated RMS, dominant energy in low-frequency band
- Misalignment — asymmetric distribution (skewness), elevated peak-to-peak, mid-frequency energy
- Looseness — moderate kurtosis elevation, broad spectral standard deviation

Confidence values above 50% are considered significant. Above 80% warrants immediate inspection.

### 8. Bayesian health forecast

For each machine, a Bayesian linear regression is fit to the three health score observations. The posterior distribution over slope and intercept is sampled (n=2000) to produce:

- Median forecast trajectory
- 80% credible interval
- 95% credible interval

The time at which the median trajectory crosses health thresholds of 60 (warning), 40 (alert), and 20 (failure) is reported as the predicted event date. If the slope is non-negative, no failure is predicted within the 18-month forecast window.

Limitation: with only three data points, the credible intervals are wide and the forecast is sensitive to the direction of the most recent observation. The forecast should be treated as directional guidance rather than a precise date.

### 9. Maintenance prioritization

Each machine is assigned a maintenance priority based on a weighted scoring of its current ISO zone, health score level, degradation rate (slope), and top fault confidence:

| Priority | Criteria | Recommended action |
|---|---|---|
| CRITICAL | Score >= 70 | Immediate shutdown and overhaul within 7 days |
| HIGH | Score 50-69 | Urgent inspection within 14 days |
| MEDIUM | Score 30-49 | Schedule maintenance within 30 days |
| LOW | Score < 30 | Routine check at next scheduled interval |

---

## ISO 10816-3 Zone Reference

| Zone | RMS Range | Classification | Recommended action |
|---|---|---|---|
| A | 0.00 – 0.07 G | Excellent | Normal operation |
| B | 0.07 – 0.18 G | Acceptable | Continue monitoring |
| C | 0.18 – 0.45 G | Monitor | Schedule inspection |
| D | > 0.45 G | Dangerous | Risk of damage — inspect immediately |

RMS values in this pipeline are expressed in G (acceleration). The ISO 10816-3 standard uses velocity (mm/s); the G thresholds above are approximate equivalents calibrated for the sensor types and machine classes in this dataset.

---

## Results Summary (October 2024)

| Machine | RMS (G) | ISO Zone | Health Score | Priority | Top Fault |
|---|---|---|---|---|---|
| Motor Compressor | 0.246 | C — Monitor | 66/100 | MEDIUM | Misalignment 70% |
| Cooling Pump | 0.588 | D — Dangerous | 69/100 | HIGH | Imbalance 75% |
| Jockey Pump | 0.471 | D — Dangerous | 58/100 | HIGH | Misalignment 40% |

All three machines show an improving trend from June to October 2024. No failure is predicted within the 18-month forecast window under current trend conditions.

---

## Known Limitations

- The dataset contains 9 records total (3 machines x 3 periods). No train/test split is performed. Model outputs should not be treated as statistically validated.
- Fault diagnosis uses rule-based thresholds from literature, not learned classifiers. Confidence values are indicative, not probabilistic.
- The ISO zone thresholds are approximated from G values. For regulatory compliance, velocity-based measurements per ISO 10816-3 should be used.
- Bayesian forecast credible intervals widen significantly beyond the last observed data point. Forecasts beyond 6 months should be interpreted with caution.
- Spike removal at P99.5 may over-clip recordings with genuinely high sustained vibration. Verify removed spike counts per file in the console output.

---

## Adding New Data

To include additional measurement periods, add the new `.txt` files to the upload directory. The auto-detection logic will match files containing the relevant machine keywords (`CH-06`, `Cooling`, `Jockey`) and period keywords (`Nov24`, `Dec24`, etc.) if the `PERIOD_KEYWORDS` dictionary is extended accordingly:

```python
PERIOD_KEYWORDS = {
    "Jun24": ["Jun24", "jun24"],
    "Sep24": ["Sep24", "sep24"],
    "Oct24": ["Oct24", "oct24"],
    "Nov24": ["Nov24", "nov24"],   # add new periods here
}
```

Also add the corresponding month offset to `PERIOD_MONTHS`:

```python
PERIOD_MONTHS = {
    "Jun24": 0,
    "Sep24": 3,
    "Oct24": 4,
    "Nov24": 5,   # months from Jun24
}
```

As more data accumulates, the Bayesian forecast will become significantly more reliable and fault classification confidence will improve.
