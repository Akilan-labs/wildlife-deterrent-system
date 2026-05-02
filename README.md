# 🐘 Non-Lethal Human-Wildlife Conflict Deterrent System

> A low-cost, microcontroller-free electronic deterrent system using IR sensors, PIR sensors, and logic gates to prevent elephants and panthers from entering human settlements — without harming wildlife.

---

## 📌 Overview

Human-wildlife conflicts near forest boundaries cause crop damage, property loss, and risk to both humans and animals. Existing methods like electric fencing are either ineffective or harmful. This project proposes a **non-lethal, sensor-based deterrent** that detects large animal intrusions and activates sound and light deterrents to drive them back into the forest.

The system uses **no microcontrollers** — it is built entirely from IR sensors, PIR sensors, basic logic gates (AND + NOT), and a transistor driver circuit, making it simple, affordable, and maintainable in rural areas.

---

## ⚙️ System Architecture

```
[IR Sensor]  ──┐
               ├──► [AND Gate] ──► [NPN Transistor Driver] ──► [Buzzer + Flashing LEDs]
[PIR Sensor] ──┘
                         │
                    [NOT Gate] (optional signal correction)
```

**Detection Logic:**
- IR Sensor detects boundary crossing → Output HIGH
- PIR Sensor detects motion/heat → Output HIGH
- AND Gate output = HIGH **only when both** sensors are triggered simultaneously
- Transistor activates deterrent devices — Buzzer + Flashing LEDs

---

## 🧰 Components

| Component | Function |
|---|---|
| IR Sensor (IR LED + Photodiode) | Detects animal crossing the defined boundary |
| PIR Sensor | Detects body heat and motion of large animals |
| AND Gate (e.g., 7408 IC) | Ensures dual-sensor confirmation before triggering |
| NOT Gate (e.g., 7404 IC) | Optional signal inversion/correction |
| NPN Transistor (e.g., BC547 / 2N2222) | Drives high-current deterrent devices |
| Buzzer | Emits loud sound (audible >30 m) to scare animals |
| Flashing LEDs | Bright intermittent light (visible >30 m) to disorient animals |
| 12V DC Power Supply | Powers the entire system (can use solar panel or battery) |

---

## 🔄 Working Principle

1. The IR sensor is mounted near ground level along the forest boundary. When an animal crosses the beam, it outputs Logic 1.
2. The PIR sensor (mounted at 1–1.5 m height) detects body heat and motion, outputting Logic 1.
3. The AND gate confirms detection only when **both** sensors trigger simultaneously, minimizing false alarms.
4. The AND gate output drives the base of an NPN transistor, switching ON the deterrent circuit.
5. The buzzer and flashing LEDs activate immediately, scaring the animal back into the forest.

---

## 📊 Results

### Simulation
| Test | Result |
|---|---|
| IR beam interrupted alone | AND gate output = LOW → No trigger |
| PIR motion detected alone | AND gate output = LOW → No trigger |
| Both sensors triggered | AND gate output = HIGH → Buzzer + LEDs activated |
| Response delay | Nearly instantaneous |

### Hardware Testing
| Parameter | Observation |
|---|---|
| Detection range | 8–10 meters (both sensors) |
| Buzzer audibility | Heard clearly beyond 30 meters |
| LED visibility | Bright flashing visible beyond 30 meters |
| Power consumption | Minimal; suitable for 12V solar/battery |
| False trigger rate | Low — dual-sensor AND logic filters small animals |

---

## ✅ Advantages

- **Non-lethal** — No harm to animals or humans
- **No microcontroller** — Simpler, cheaper, easier to maintain
- **Dual-sensor confirmation** — Reduces false positives
- **Low cost** — Uses basic, widely available components
- **Eco-friendly** — No chemical or electrical harm to wildlife

---

## 🔮 Future Scope

- Add adjustable sensitivity thresholds for sensors
- Integrate **solar panel** for off-grid power in remote areas
- Add **GSM/IoT module** for real-time remote alerts to villagers
- Use thermal imaging for improved night-time detection accuracy

## 📜 License

Submitted as an academic project. All rights reserved by the authors.
