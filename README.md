<div align="center">

# Aviator Scanner

**Real-time network traffic analysis & risk assessment for the Spribe Aviator game**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Tampermonkey-green.svg)](#installation)
[![Version](https://img.shields.io/badge/Version-3.0-orange.svg)](#overview)

<img src="Screenshots/aviator-scanner-ss-1.png" alt="Aviator Scanner Dashboard" width="700"/>

<br/>

[Overview](#overview) &bull; [Features](#-features) &bull; [How It Works](#-how-it-works) &bull; [Dashboard](#-dashboard) &bull; [Anomaly Analysis](#-anomaly-analysis-ping_response-packet) &bull; [Legacy Tool](#-legacy-crash-predictor) &bull; [License](#-license)

</div>

---

> **Disclaimer:** This tool is provided strictly for **educational and research purposes**. It performs read-only network traffic analysis and does not manipulate game outcomes. Usage may violate platform terms of service. The authors assume no liability for misuse. Gamble responsibly.

---

## Overview

Aviator Signal Pro V3 is a browser userscript that intercepts and analyzes WebSocket traffic between the client and Spribe game servers. By decoding binary SmartFoxServer (SFS) packets in real-time, it surfaces insights about game state transitions, server behavior patterns, and statistical anomalies — presented through an injected overlay dashboard.

**This is not a cheat tool.** It performs passive, read-only observation of publicly transmitted network data to study crash game mechanics and server-side patterns.

---

## Key Features

<table>
<tr>
<td width="50%" valign="top">

### WebSocket Interception
- Hooks into the browser's native `WebSocket` API
- Decompresses zlib-compressed SFS binary buffers
- Parses custom binary types (int, float, string, array, object)
- Converts raw packets to structured JSON for analysis

</td>
<td width="50%" valign="top">

### Game State Tracking
- Monitors multiplier progression in real-time
- Stores last 25 crash results with pattern analysis
- Tracks consecutive low/high multiplier streaks
- Logs player activity (bets placed, mid-flight drops)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Risk Assessment Engine
- Computes **Intervention Risk** score (0–100%)
- Heuristic-based analysis of server behavior
- Generates actionable signals: `BET` / `SKIP` / `CAUTION` / `OBSERVE`
- Detects panic creators and mass exodus events

</td>
<td width="50%" valign="top">

### Anomaly Detection
- Flags irregular packet timing (delta &lt;20ms or &gt;200ms)
- Identifies forced 1.00x crashes ("panic creators")
- Detects sudden player drops (30+ players or 10% of lobby)
- Tracks pre-crash latency and jitter patterns

</td>
</tr>
</table>

---

## How It Works

### Architecture

```
Browser WebSocket ──► Intercept Hook ──► SFS Binary Decoder ──► Event Parser
                                                                      │
                          Dashboard UI ◄── Risk Engine ◄── State Tracker
```

### Risk Assessment Heuristics

The intervention risk score is computed from multiple weighted signals:

| Heuristic | Trigger Condition | Interpretation |
|:----------|:------------------|:---------------|
| Low multiplier streaks | 2+ consecutive rounds under 1.5x | Suggests statistical bounce is likely |
| Instant crash detection | Multiplier &lt;1.15x | Flagged as potential "house harvesting" |
| Panic trigger detection | Server commands: `panic`, `forceCrash` | Direct server intervention detected |
| Post-drop high multipliers | High multiplier following mass player exit | Possible manipulation pattern |
| Player exodus monitoring | 30+ drops or 10% lobby loss mid-flight | May signal impending crash |
| Extended flight duration | Multiplier exceeding expected curve | Increasing house exposure risk |

### Event Detection Pipeline

```
Incoming Packet
  ├─ Is it a suppressed type? (chat, playerUpdate, onlinePlayers) ──► Discard
  ├─ State change? (betting → flight → crash) ──► Update state tracker
  ├─ Tick anomaly? (delta < 20ms or > 200ms) ──► Log + flag jitter
  ├─ Mass exodus? (30+ drops or 10% lobby) ──► Trigger alert
  ├─ Panic command? (panic / forceCrash) ──► Flag intervention
  └─ Unknown command? ──► Log as anomaly for review
```

---

## Dashboard

The script injects a draggable, resizable overlay directly onto the game page with the following zones:

| Zone | Contents |
|:-----|:---------|
| **Live Zone** | Current multiplier (color-coded: growing / crashed / waiting) and signal indicator (`SECURE TO BET` or `HOUSE ALERT`) |
| **Metrics Zone** | Intervention risk progress bar, lobby size, active drops, tick deltas, house exposure estimate |
| **History Track** | Visual crash log — color-coded: red (panic/bad), orange (caution), green (safe) |
| **Latency Tracker** | Packet gap and size monitor with jitter highlighting (&lt;30ms = critical, &gt;200ms = warning) |
| **Anomaly Logs** | Filtered console for errors, decoded server strings, and flagged anomalies with timestamps |

---

## Anomaly Analysis: PING_RESPONSE Packet

A recurring anomaly observed before crashes is the `PING_RESPONSE` packet:

```json
{
  "p": {},
  "c": "PING_RESPONSE",
  "a": 13
}
```

### Packet Breakdown

| Field | Value | Technical Purpose |
|:------|:------|:------------------|
| `c` (Command) | `PING_RESPONSE` | Standard heartbeat acknowledgment in real-time protocols. Server confirms it is alive and synchronized. |
| `p` (Parameters) | `{}` | Empty — no additional payload. Typical for basic health-check ACKs. |
| `a` (Argument) | `13` | Likely a sequence number, action code, or echo ID. Could map to game phase flags or RTT measurement values. |

### Why It Appears as an Anomaly

The userscript suppresses routine messages (`chat`, `onlinePlayers`, `b`, `myB`) to reduce noise. `PING_RESPONSE` is not in the suppression list, so it gets flagged. However, the **timing** of these packets — not their existence — is what makes them analytically interesting.

### Correlation with Crashes

Several technical hypotheses explain why `PING_RESPONSE` packets cluster before crash events:

<details>
<summary><b>1. Game State Transition Sync</b></summary>

Crash games operate in phases: **Betting** &rarr; **Flight** &rarr; **Crash**. Servers often send health-check ACKs before triggering critical state transitions to ensure all clients are synchronized. The ping response may be the last "normal" message before the crash signal, especially if batched in the same WebSocket frame.
</details>

<details>
<summary><b>2. Server Load & Rebalancing Signals</b></summary>

High player counts or network congestion can alter ping patterns. A specific `a` value (e.g., `13`) might indicate the server is performing RTP (Return to Player) rebalancing — a common iGaming mechanism for maintaining house edge targets. This could precede manipulated crash points.
</details>

<details>
<summary><b>3. Latency-Based Player Filtering</b></summary>

Pre-crash, servers may prioritize pings to identify and drop lagging players, ensuring only active clients witness the crash event. Abnormal RTT values (>200ms) could correlate with server-side decisions about crash timing.
</details>

<details>
<summary><b>4. Protocol-Level State Flags</b></summary>

In SFS-like systems, specific `a` values can signal internal events. The value `13` (0x0D in hex) might represent an end-of-sequence marker or reseed trigger for the crash RNG.
</details>

> **Note:** Correlation does not imply causation. Pings are frequent (every few seconds), and not every `PING_RESPONSE` precedes a crash. The script's binary parser may also misinterpret compressed data, producing spurious logs.

---

## Legacy Crash Predictor

The original version of this project was a Python GUI application using statistical and ML models for crash value prediction.

See the full legacy documentation: **[legacy-README.md](legacy-README.md)**

<details>
<summary><b>Legacy features (20 prediction models)</b></summary>

| Category | Models |
|:---------|:-------|
| **Classical Statistics** | Monte Carlo, Simple Moving Average, Exponential Moving Average, ARIMA |
| **Linear Models** | Linear Regression, Ridge, Lasso, Elastic Net, Bayesian Ridge |
| **Tree-Based** | Decision Tree, Random Forest, Gradient Boosting, XGBoost, LightGBM, CatBoost |
| **Other ML** | SVR, KNN, Polynomial Regression |
| **Deep Learning** | LSTM Neural Network |

</details>

<details>
<summary><b>Legacy screenshots</b></summary>

<img src="Screenshots/ss.png" alt="Legacy GUI" width="500"/>
<img src="Screenshots/ss-results.png" alt="Legacy Results" width="500"/>

</details>

---

## Installation

### Prerequisites

- A modern browser (Chrome, Firefox, Edge)
- [Tampermonkey](https://www.tampermonkey.net/) browser extension

### Setup

1. Install Tampermonkey from your browser's extension store
2. Create a new userscript in Tampermonkey
3. Paste the Aviator Signal Pro V3 script contents
4. Navigate to the Aviator game page — the dashboard will inject automatically

### Legacy Tool Setup

```bash
# Clone the repository
git clone https://github.com/dinethlive/crash-game-predictor.git
cd crash-game-predictor

# Install Python dependencies
pip install numpy pandas scikit-learn statsmodels xgboost lightgbm catboost keras tensorflow

# Run the GUI
python predict_crash_gui.py
```

---

## License

This project is licensed under the **MIT License** with an ethical use clause. See [LICENSE](LICENSE) for full details.

> This software is provided for educational purposes only. It should not be used for illegal, unethical, or manipulative activities, including interfering with online gambling platforms or violating their terms of service.

---

<div align="center">

**Built for research. Use responsibly.**

[Dineth Pramodya](mailto:hello@dineth.lk) &bull; [GitHub](https://github.com/dinethlive)

</div>
