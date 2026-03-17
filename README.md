# Aviator Scanner Documentation

![Aviator Scanner Screenshot](Screenshots/aviator-scanner-ss-1.png)

See the legacy README for previous version: [legacy-README.md](legacy-README.md)

## Table of Contents

- [Overview](#overview)
- [Code Analysis: Aviator Signal Pro V3](#code-analysis-aviator-signal-pro-v3)
- [Anomaly Analysis: PING_RESPONSE Packet](#anomaly-analysis-ping_response-packet)
- [License](#license)
- [Acknowledgments](#acknowledgments)
- [Contact](#contact)

## Overview
This repository contains the Aviator Signal Pro V3 userscript for analyzing the Spribe Aviator game. The script provides real-time network traffic interception, risk assessment, and a dashboard for monitoring game states, multipliers, and potential server interventions.

## Code Analysis: Aviator Signal Pro V3
This is a userscript (JavaScript code designed to run in a browser, typically with an extension like Tampermonkey) titled "Aviator Signal Pro V3 — Red Team Dashboard." It's specifically engineered for the Spribe Aviator game, a multiplayer crash-style gambling game where players bet on a multiplier that increases until it "crashes" (resets to 1.00x), determining payouts.

### Core Functionality
The script acts as a real-time network traffic interceptor and analyzer, providing players with live insights, risk assessments, and betting signals to inform gameplay decisions. It aims to detect potential server-side manipulations or "house interventions" (e.g., rigged outcomes) by monitoring and decoding game data.

#### Key Features and Operations:
1. **WebSocket Interception and Packet Decoding**:
   - Hooks into the browser's `WebSocket` API to intercept messages between the client and the Spribe game server.
   - Handles binary data in SmartFoxServer (SFS) format: decompresses zlib-compressed buffers, parses custom binary types (e.g., integers, floats, strings, arrays, objects), and converts them to JSON for analysis.
   - Focuses on extracting game events like multiplier updates, state changes (betting/flight/crash), player counts, and anomalies.

2. **Game State Tracking and Event Handling**:
   - Monitors multiplier progression, crash history (stores last 25 crashes), streaks (consecutive low/high multipliers), and player activity (bets placed, drops during flight).
   - Detects specific events:
     - **Panic Creators**: Forced 1.00x crashes triggered by server commands (e.g., "panic," "forceCrash").
     - **Mass Exoduses**: Sudden player drops (e.g., 30+ players or 10% of lobby) that may signal impending crashes.
     - **Tick Anomalies**: Irregular packet timing (deltas <20ms or >200ms) indicating server-side interference.
   - Tracks latency and jitter in pre-crash ticks to identify patterns.

3. **Risk Assessment Engine**:
    - Calculates an "Intervention Risk" score (0-100%) based on heuristics:

      | Heuristic | Example/Threshold |
      |-----------|------------------|
      | Streaks of low multipliers | 2+ under 1.5x suggest a bounce |
      | Consecutive instant crashes | <1.15x as "house harvesting" |
      | Recent panic triggers or high multipliers after drops | Indicates potential manipulation |
      | Player drops or extended flights | Increasing exposure and risk |
   - Provides betting advice: "BET" (green light), "SKIP" (red alert), "CAUTION," or "OBSERVE."

4. **User Interface (Dashboard)**:
   - Injects a draggable, resizable overlay on the game page with:
     - **Live Zone**: Current multiplier (colored for growing/crashed/waiting) and signal box (e.g., "SECURE TO BET" or "HOUSE ALERT").
     - **Metrics Zone**: Intervention risk bar, lobby size, active drops, tick deltas, house exposure (potential losses).
     - **History Track**: Visual crash log (color-coded: panic/red for bad, orange for ok, green for good).
     - **Latency Tracker**: Logs packet gaps and sizes, highlighting jitter (<30ms = critical, >200ms = warning).
     - **Anomaly Logs**: Filtered console for errors, anomalies, and decoded strings (e.g., server commands).
   - Includes minimize/close buttons and styled with a dark, technical theme.

5. **Logging and Diagnostics**:
   - Logs events to the dashboard (e.g., state changes, alerts) with timestamps.
   - Suppresses routine noise (e.g., chat, player updates) but highlights anomalies.
   - Tracks "round events" and packet deltas for deeper analysis.

### Purpose and Context
- **Intended Use**: Enhances gameplay by providing data-driven insights, helping players make informed bets or avoid suspected rigged rounds. It's framed as a "Red Team" tool for diagnosing server behavior in a gambling context.
- **Technical Approach**: Uses MITM (Man-in-the-Middle) techniques on WebSockets, binary parsing, and heuristic analysis. No direct game manipulation—it's read-only analysis.
- **Limitations/Risks**: Relies on observable traffic; not foolproof against advanced obfuscation. Gambling inherently involves risk, and tools like this may violate platform terms (e.g., Melbet/Spribe rules). Use at your own discretion.

## Anomaly Analysis: PING_RESPONSE Packet

### Technical Analysis of the "PING_RESPONSE" Anomaly in Aviator

Based on the userscript's logging and standard iGaming protocols (e.g., WebSocket-based real-time games like those powered by SmartFoxServer or similar backends), the packet:

```json
{"p":{},"c":"PING_RESPONSE","a":13}
```

appearing as an "[ANOMALY]" log before a crash can be dissected technically. I'll break it down step-by-step, drawing from common practices in online multiplayer gambling games (e.g., crash games like Aviator from Spribe). Note: This is observational analysis—correlation doesn't imply causation, and iGaming systems are proprietary, so definitive internals are unknown.

#### 1. **Packet Structure and Purpose**

| Component | Value | Purpose |
|-----------|-------|---------|
| Command ("c") | "PING_RESPONSE" | Standard heartbeat/acknowledgment message in real-time protocols. The client sends a "PING" to the server to check connectivity and measure latency. The server responds with "PING_RESPONSE" to confirm it's alive and functioning. |
| Parameters ("p") | `{}` | Empty object, suggesting no additional data is being passed (e.g., no custom fields like timestamps or metrics). This is typical for a basic acknowledgment. |
| Argument ("a") | `13` | Likely a sequence number, action code, or acknowledgment ID. In protocols like SFS, this could be:<br>- A round-trip time (RTT) code or echo value (e.g., the client sent "PING" with ID 13, and the server echoes it back).<br>- An internal state flag (e.g., 13 might represent a specific game phase or error code).<br>- A binary-encoded value (e.g., 13 in decimal might map to a hex flag like 0x0D for "disconnect imminent" or similar, but this is speculative without server docs). |

   In iGaming, pings ensure low-latency connections for fair, real-time play. Aviator's multiplayer nature (players betting live) relies on these to synchronize states across clients.

#### 2. **Why It's Logged as an "Anomaly" in the Script**
   - The userscript filters out "routine" messages (e.g., "onlinePlayers", "chat", "b", "myB") to reduce noise but logs everything else as anomalies.
   - "PING_RESPONSE" isn't explicitly suppressed, so it's flagged. However, pings are inherently routine— this suggests the script's filter might be incomplete, or the packet's timing/context makes it stand out.
   - If "a":13 appears frequently or at specific times, it could indicate a pattern the script interprets as unusual.

#### 3. **Possible Technical Reasons for Correlation with Crashes**
   Crashes in Aviator are pseudo-random (based on a multiplier curve until a random "crash point"), but server-side logic controls execution. Here's why a "PING_RESPONSE" might precede crashes, from an iGaming technical standpoint:

   - **Timing in Game State Transitions**:
     - Crash games operate in phases: Betting → Flight (multiplier rising) → Crash (reset).
     - A ping response might be sent just before or during a state change (e.g., server confirms connection before triggering a crash). In real-time systems, servers often send health-check acks before critical events to ensure clients are synced. If the crash is imminent, the response could be the last "normal" message before the state flip.
     - Example: The server might batch messages—ping ack + crash signal in the same WebSocket frame, but the script parses them separately.

   - **Server-Side Load or Intervention Detection**:
     - High player counts or network congestion can delay pings. A sudden "PING_RESPONSE" with a specific "a" value (e.g., 13) might indicate the server is under stress or performing "rebalancing" (a common iGaming term for adjusting outcomes to maintain RTP—Return to Player).
     - The script detects "house interventions" (e.g., forced low multipliers for profit). If 13 is a flag for "intervention mode," it could precede manipulated crashes (e.g., to cap payouts).
     - In crash mechanics, the server calculates the multiplier curve in real-time. A ping response might confirm client readiness before executing a "panic creator" (forced 1.00x crash), aligning with the script's logic.

   - **Network and Latency Anomalies**:
     - Pings measure RTT. If "a":13 indicates abnormal latency (e.g., >200ms, as the script flags), it could correlate with crashes due to server overload or DDoS mitigation (iGaming platforms often face attacks).
     - Pre-crash, servers might prioritize pings to drop lagging players (e.g., "mass exodus" detection in the script), ensuring only active clients see the crash.

   - **Protocol-Specific Behavior**:
     - In SFS-like systems, certain "a" values might signal internal events. For instance, 13 could be a hex code (0x0D = carriage return, sometimes used in binary protocols for "end of sequence").
     - If the game uses seeded randomness, a ping might synchronize seeds. A response with "a":13 could indicate a reseed or crash trigger.

   - **Potential for False Positives**:
     - Not every "PING_RESPONSE" precedes a crash—pings are frequent (every few seconds). The correlation might be coincidental, especially if the script logs it during high-activity rounds.
     - The script's binary parser might misinterpret compressed data, leading to spurious logs.

#### 4. **Broader iGaming Context and Recommendations**
   - **How Crash Games Work Technically**: Aviator uses a multiplier that follows a curve (e.g., exponential growth) until a random crash point (house edge ~1-2%). Servers handle physics simulation, player bets, and payouts via WebSockets. Manipulations (if any) could involve backend RNG tweaks or state injections.
   - **Detection Tools**: Scripts like this use heuristics (e.g., streak analysis, tick deltas) to spot irregularities, but they're not infallible—true fairness relies on audits (e.g., by eCOGRA).
   - **For Developers/Researchers**: To test, log timestamps with packets and correlate against crash times. Use tools like Wireshark for deeper packet inspection. If building a similar tool, refine filters to suppress pings unless "a" values change unexpectedly.
    - **Ethical Note**: iGaming emphasizes fair play. Using such analysis for "advantage" can violate terms and laws. Focus on education (e.g., protocol reverse-engineering) rather than exploitation.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Thanks to the developers of `scikit-learn`, `statsmodels`, `xgboost`, `lightgbm`, `catboost`, `keras`, and `tensorflow` for providing powerful tools for machine learning and data analysis.
- Inspiration from various machine learning models and statistical techniques used in data science.

## Contact

For questions or suggestions, feel free to reach out:

- Dineth Pramodya - [hello@dineth.lk](mailto:hello@dineth.lk)
- GitHub: [dinethlive](https://github.com/dinethlive)