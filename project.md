# Walk2Unlock — Project Guide 


## The idea
A small wearable counts the steps of an older adult. When they reach a daily goal, the base station at home unlocks rewards (tablet games). Data also goes to the cloud so family or caregivers can follow their progress.

## Architecture (3 layers)

```
 WEARABLE                       HOME BASE (edge)                     CLOUD
 Arduino Uno + XBee shield      LoPy4 + XBee S2B (coordinator)       ThingSpeak
 (XBee S2B end device) ZigBee   goal, daily total, time   WiFi/MQTT  dashboard
 + accelerometer      ───────►  BLE to the tablet        ─────────►  + alerts
```
The wearable talks **only to the LoPy4**. No Arduino in the base: the coordinator XBee is wired straight to the LoPy4.

### 1. Wearable (prototype: Arduino Uno + XBee shield)
- **Arduino Uno + XBee shield** with the XBee S2B as **end device** (sleeps most of the time)
- Accelerometer with a built-in step counter: BMA400 or LSM6DS3, on I²C (A4/A5)
  - Use a breakout that accepts 5 V (has a regulator + level shifting), because the Uno is 5 V
- **Power (prototype):** USB power bank into the Uno's USB port
  - Battery level is sent with each message → "battery low" alert on the dashboard
  - The Uno uses ~45–50 mA, so the prototype lasts **days**, not months. The small low-power version (Pro Mini + 2×AAA) is in Future work.
- Counts steps **on the device** and sends the total about once a minute

**How steps are caught and kept:**
- The accelerometer detects the rhythm of walking (a peak on every heel strike) and counts the steps itself.
- Counting does not need the radio: steps keep being counted outside, far from home.
- The wearable keeps a **running total for the day** (e.g. "total = 1540").
- When back in range (~30–40 m indoors), it sends the total. The base only accepts a higher number, so nothing is lost or counted twice.
- Optional: the base sends an ACK; without one, the wearable retries later.

**Where the steps are saved (memory):**
- **Accelerometer chip:** has its own step counter register. It counts on its own, even while the MCU sleeps.
- **Arduino Uno:** wakes about once a minute, reads the chip's counter and keeps the **daily total** in RAM.
- **Backup:** the MCU saves the total to its flash/EEPROM every ~10 min, so steps survive if the power bank runs out.
- **Midnight reset:** the LoPy4 gets the real time from the internet (NTP) and sends it with each ACK, so the wearable knows when a new day starts and resets to 0.

### 2. Home base (LoPy4 only)
- **LoPy4** on its Expansion Board, with the **XBee S2B coordinator** (API mode) wired straight to it
  - **XBee ↔ LoPy4 wiring** (4 wires, both are 3.3 V, so no resistors needed):
    ```
    XBee pin 1 (VCC)  ◄── LoPy4 3V3
    XBee pin 10 (GND) ◄── LoPy4 GND
    XBee pin 2 (DOUT) ──► LoPy4 P21 (RX)
    XBee pin 3 (DIN)  ◄── LoPy4 P20 (TX)
    ```
    - The XBee has 2 mm pins: use a small XBee adapter board to plug it into jumper wires
    - LoPy4: avoid P2/P12 (boot pins), P4/P8/P23 (SD card), P9/P10 (LED/button)
  - Receives the step counts from the wearable
  - Keeps the daily total and goal (flash memory)
  - Gets the time from the internet (NTP) for the midnight reset
  - WiFi + MQTT to the cloud
  - BLE to the tablet (unlocks games)
  - Buffers data if the internet is down (offline-first, e.g. on the SD card)

### 3. Cloud
- **ThingSpeak** (MQTT from the LoPy4): stores the data long-term, built-in charts, MATLAB analysis for the paper
- Dashboard for family: daily steps, goals, weekly trends
- Inactivity alert (e.g. no steps by 12:00)
- Change the goal remotely
- Low-battery alert ("please replace the sensor batteries")
- **Bonus: walk detection (out of range = out for a walk)**
  - The LoPy4 logs when the wearable stops answering (left range) and when it comes back.
  - On return, the wearable sends its new total, so the base knows the steps from that trip.
  - Dashboard shows e.g. *"Went out for a walk 9:00–10:00 (1 h, 1540 steps)"*.
  - Weekly view: how many walks, how long, at what time of day.
  - Possible alert: "left 3 h ago and has not come back" to the family (safety).
  - Ignore short gaps (< 5 min) so a missed packet isn't counted as a walk.

## Rewards (example)
| Tier   | Steps | Reward              |
| ------ | ----- | ------------------- |
| Bronze | 200   | allow 30 mins game  |
| Silver | 500   | 1 game full time    |
| Gold   | 1000  | all games full time |

## Hardware
**Have:** LoPy4, XBee S2B (confirm we have 2), XBee shield, Arduino Uno

**Need to buy (wearable):**
| Item | Why | ~Cost |
|---|---|---|
| Accelerometer with step counter (BMA400 or LSM6DS3 board) | Counts steps | €5–8 |
| USB power bank (if we don't have one) | Power for the Uno | €0–10 |
| Jumper wires | Assembly | €2 |
| Box / pouch with a belt clip | To wear the Uno | €0–3 |

**Need to buy (base + tests):**
- [ ] XBee adapter board (2 mm → 2.54 mm pins) to wire the coordinator XBee to the LoPy4 (~€3–5)

## Energy & autonomy
**Goal:** measure how much energy the wearable uses, how long the batteries last and how much it costs, then compare with commercial fitness devices.

**What to measure:**
- Sleep current (µA): multimeter in series
- Transmit burst (mA + duration): INA219 read by the LoPy4, or shunt resistor + oscilloscope (lab)
- Average current for different scenarios:
  - Report every 1 min vs. every 5 min
  - In range vs. out of range (retries)
- Real test: leave it running for 1–2 weeks and plot the battery voltage in the cloud

**How to calculate:**
- Average current = (current × time) for each state, summed over 1 minute
- Autonomy = battery capacity (AAA ≈ 1000 mAh, use ~70–80% to be safe) ÷ average current
- First estimate: ~0.05–0.06 mA → ~1.5 mAh/day → months (to be confirmed by measurement)
- Note: these numbers are for the small version (Pro Mini + 2×AAA). The Uno prototype uses ~45–50 mA, so it lasts days on a power bank.
- Cost per year = number of battery swaps × price of 2×AAA (charging electricity is ~€0 for all devices, so battery cost and effort matter more)

**Comparison table (fill in with official specs + sources):**
| Device | Battery life | How it is powered | Screen/app needed | Price |
|---|---|---|---|---|
| Walk2Unlock | measure | 2×AAA, swapped by family | No | measure |
| Fitbit (e.g. Inspire) | ~days | USB charging | Yes (app) | |
| Xiaomi Smart Band | ~weeks | USB charging | Yes (app) | |
| Apple Watch | ~1 day | Daily charging | Yes (iPhone) | |
| Garmin Vivofit (coin cell) | ~1 year | Replaceable coin cell | Yes (app) | |

**Our elderly-friendly arguments:**
- No daily charging habit to remember
- No screen, no buttons, no app, no smartphone needed
- Batteries anyone can buy, changed by family when the dashboard says so
- Cheap and repairable
- Open source (see below)
- Be honest: Garmin Vivofit also lasts a long time; our difference is no app/phone + rewards + family dashboard

## Open source
- Code, schematics, case design and docs published openly (e.g. GitHub, MIT or GPL licence)
- Anyone can build it, repair it, adapt it or improve it (families, care homes, other students, makers)
- No vendor lock-in: works even if a company stops supporting a product
- Transparency: people can check what happens with health data
- Strong argument in the paper (low cost + reproducible + community can build on it)


## Paper (IEEE LaTeX on Prism)
- [ ] Everyone creates a Prism account (UFP Gmail)
- [ ] One person uploads the template and shares it with the group + teacher (rmoreira@ufp.edu.pt)
- [ ] **Week 7:** Abstract + Introduction
- [ ] Start collecting SOTA papers (gamification for seniors, wearable step counting, ZigBee WSN, IoT health + cloud)

## Plan (rough order)
1. Agree on the architecture + buy the missing parts
2. Paper: Abstract + Intro (week 7)
3. Get 2 XBees talking (Uno wearable → XBee on the LoPy4)
4. Accelerometer step counting on the Uno
5. LoPy4: read the XBee, daily count, goal, time (NTP)
6. LoPy4: WiFi/MQTT → ThingSpeak dashboard
7. BLE to the tablet (optional / if there is time)
8. Tests: step accuracy, energy & autonomy, range
9. Update the slides + finish the paper






## Future work / bonus (not part of the project)
> Ideas we can mention in the paper as future work, or add only if there is time left.

**Health and safety**
- **Fall detection:** accelerometer detects free fall → impact → no movement, sends an alert to the family (LSM6DS3 has a free-fall detector built in)
- **Walking-decline trend:** track cadence (steps/min) over weeks; slower walking is an early sign of frailty ("walking speed = sixth vital sign")

**Gamification and motivation**
- **Adaptive goals:** goal goes up ~5% after a successful week, down after a bad one
- **Family challenges:** "Grandma vs. grandson this week" on the dashboard
- **Weather-aware detection:** the LoPy4 checks the weather (online forecast API). If it is raining (or very hot/cold), it is not safe or fair to ask them to walk outside, so the games/rewards are **not locked** that day (or the goal is reduced to an easy indoor goal)

**Extra: TV unlock (if there is time)**
- The LoPy4 sends the TV remote code with an IR LED to unlock the TV when the goal is reached
- IR LED on a free LoPy4 pin (the ESP32's RMT peripheral generates the IR signal)
- Parts: IR LED + IR receiver (KY-005 + KY-022) + transistor (2N2222) + resistor (~100 Ω)
- Rewards could then also include TV time (e.g. 15 min TV for Bronze, full evening for Gold)

**Engineering**
- **Small low-power wearable:** replace the Uno with an Arduino Pro Mini 3.3 V / 8 MHz + XBee + 2×AAA batteries (no regulator, sleeps most of the time → months of battery, no charging). Same code, same chip as the Uno.
- **Encryption:** turn on XBee's built-in AES encryption
- **LoRaWAN backup:** the LoPy4 sends data over LoRaWAN when WiFi is down
- **Family app example (GitHub Pages website):** a simple website showing what the app used by the family (children/caregivers) could look like: steps, goal, walks and alerts. It reads the public ThingSpeak data with JavaScript (read-only, no keys in the page). It is only an example of the app, not a finished product.


## Open questions
- Do we have 2 XBee S2Bs?
- How do we program the LoPy4?
- Where is it worn: belt clip, pocket or ankle?
- Privacy: encryption (TLS) + anonymised IDs (GDPR)
