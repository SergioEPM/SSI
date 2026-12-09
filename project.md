# Walk2Unlock — Project Guide (draft)


## The idea
A small wearable counts the steps of an older adult. When they reach a daily goal, the base station at home unlocks rewards (tablet games). Data also goes to the cloud so family or caregivers can follow their progress.

## Architecture (3 layers)

```
 WEARABLE              HOME BASE (edge)                  CLOUD
 XBee S2B     ZigBee   Arduino Uno + XBee shield  UART   LoPy4 --WiFi/MQTT--> Dashboard
 + tiny MCU  ───────►  (coordinator, goal)      ──────►  (gateway, BLE)
 + accel                                                  
```

### 1. Wearable (must be small)
- XBee S2B (end device, sleeps most of the time)
- Tiny MCU: **Arduino Pro Mini 3.3V / 8 MHz** (cheap, very low sleep current, same chip as the Uno)
- Accelerometer with a built-in step counter: BMA400 or LSM6DS3
- **Power: 2×AAA batteries (option A)** in a holder with an on/off switch
  - 3.0 V powers the XBee and Pro Mini directly (no regulator)
  - Family swaps them every few months; the older person does nothing
  - Battery voltage is sent with each message → "battery low" alert on the dashboard
  - **Why not LiPo:** can swell or catch fire if punctured, overcharged or a cheap unprotected cell. Not acceptable on the body of an older person in a DIY prototype. AAA alkaline is the safe choice.
- Counts steps **on the device** and sends the total about once a minute

**How steps are caught and kept:**
- The accelerometer detects the rhythm of walking (a peak on every heel strike) and counts the steps itself.
- Counting does not need the radio: steps keep being counted outside, far from home.
- The wearable keeps a **running total for the day** (e.g. "total = 1540").
- When back in range (~30–40 m indoors), it sends the total. The base only accepts a higher number, so nothing is lost or counted twice.
- Optional: the base sends an ACK; without one, the wearable retries later.

**Where the steps are saved (memory):**
- **Accelerometer chip:** has its own step counter register. It counts on its own, even while the MCU sleeps.
- **MCU (Pro Mini / XIAO):** wakes about once a minute, reads the chip's counter and keeps the **daily total** in RAM.
- **Backup:** the MCU saves the total to its flash/EEPROM every ~10 min, so steps survive if the battery dies.
- **Midnight reset:** the base sends the time with each ACK, so the wearable knows when a new day starts and resets to 0.

### 2. Home base
- **Arduino Uno + XBee shield** (XBee S2B coordinator, API mode)
  - Receives step counts
  - Keeps the daily total and goal (EEPROM)
- **LoPy4** (gateway, connected to the Arduino by UART)
  - **Uno ↔ LoPy4 wiring** (jumper wires to the Expansion Board headers):
    ```
    Uno D9 (TX) ──[1kΩ]──┬──► LoPy4 P21 (RX)
                        [2kΩ]
    Uno GND ─────────────┴──► LoPy4 GND
    Uno D8 (RX) ◄──────────── LoPy4 P20 (TX)
    ```
    - XBee shield stays on D0/D1, so the Uno uses **AltSoftSerial** on D8/D9
    - 1 kΩ/2 kΩ divider: Uno sends 5 V, LoPy4 pins are 3.3 V
    - GND ↔ GND is required
    - LoPy4: avoid P2/P12 (boot pins), P4/P8/P23 (SD card), P9/P10 (LED/button)
    - Message format: one text line, e.g. `STEPS,1540,2950` (steps, battery mV), 9600 baud
  - WiFi + MQTT to the cloud
  - BLE to the tablet (unlocks games)
  - Buffers data if the internet is down (offline-first)
- **Professional version:** merge the Arduino base and the LoPy4 into one device (the LoPy4 drives the XBee directly, or a custom PCB). For the prototype we keep both: easier to develop and test separately.

### 3. Cloud
- **ThingSpeak** (MQTT from the LoPy4): stores the data long-term, built-in charts, MATLAB analysis for the paper
- Dashboard for family: daily steps, goals, weekly trends
- Inactivity alert (e.g. no steps by 12:00)
- Change the goal remotely
- Low-battery alert ("please replace the sensor batteries")
- **Bonus: walk detection (out of range = out for a walk)**
  - The base logs when the wearable stops answering (left range) and when it comes back.
  - On return, the wearable sends its new total, so the base knows the steps from that trip.
  - Dashboard shows e.g. *"Went out for a walk 9:00–10:00 (1 h, 1540 steps)"*.
  - Weekly view: how many walks, how long, at what time of day.
  - Possible alert: "left 3 h ago and has not come back" to the family (safety).
  - Ignore short gaps (< 5 min) so a missed packet isn't counted as a walk.

## Rewards (example)
| Tier   | Steps | Reward              |
| ------ | ----- | ------------------- |
| Bronze | 200   | allow 30 mins gmaes |
| Silver | 500   | 1 game full time    |
| Gold   | 1000  | all games full time |

## Hardware
**Have:** LoPy4, XBee S2B (confirm we have 2), XBee shield, Arduino Uno

**Need to buy (wearable):**
| Item | Why | ~Cost |
|---|---|---|
| Arduino Pro Mini **3.3V / 8 MHz** | Wearable MCU | €3 |
| Accelerometer with step counter (BMA400 or LSM6DS3 board) | Counts steps | €5–8 |
| 2×AAA battery holder **with switch** + AAA batteries | Power | €2 |
| Pin headers, jumper wires, small perfboard | Assembly | €2 |
| Small case / belt clip (box or 3D print) | Wearable | €0–3 |

**Need to buy (base + tests):**
- [ ] 1 kΩ + 2 kΩ resistors + jumper wires (Uno → LoPy4 link)

## Energy & autonomy
**Goal:** measure how much energy the wearable uses, how long the batteries last and how much it costs, then compare with commercial fitness devices.

**What to measure:**
- Sleep current (µA): multimeter in series
- Transmit burst (mA + duration): INA219 read by the Uno, or shunt resistor + oscilloscope (lab)
- Average current for different scenarios:
  - Report every 1 min vs. every 5 min
  - In range vs. out of range (retries)
- Real test: leave it running for 1–2 weeks and plot the battery voltage in the cloud

**How to calculate:**
- Average current = (current × time) for each state, summed over 1 minute
- Autonomy = battery capacity (AAA ≈ 1000 mAh, use ~70–80% to be safe) ÷ average current
- First estimate: ~0.05–0.06 mA → ~1.5 mAh/day → months (to be confirmed by measurement)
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
3. Get 2 XBees talking (wearable → coordinator)
4. Accelerometer step counting on the wearable
5. Arduino: daily count, goal, EEPROM
6. LoPy4: UART from the Arduino → WiFi/MQTT → dashboard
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
- The Uno sends the TV remote code with an IR LED to unlock the TV when the goal is reached
- IR LED on Uno pin D3 (IRremote library)
- Parts: IR LED + IR receiver (KY-005 + KY-022) + transistor (2N2222) + resistor (~100 Ω)
- Rewards could then also include TV time (e.g. 15 min TV for Bronze, full evening for Gold)

**Engineering**
- **Encryption:** turn on XBee's built-in AES encryption
- **LoRaWAN backup:** the LoPy4 sends data over LoRaWAN when WiFi is down
- **Family app example (GitHub Pages website):** a simple website showing what the app used by the family (children/caregivers) could look like: steps, goal, walks and alerts. It reads the public ThingSpeak data with JavaScript (read-only, no keys in the page). It is only an example of the app, not a finished product.


## Open questions
- Do we have 2 XBee S2Bs?
- How do we program the LoPy4?
- Where is it worn: belt clip, pocket or ankle?
- Privacy: encryption (TLS) + anonymised IDs (GDPR)
