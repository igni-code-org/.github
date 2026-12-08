# IGNI Code 🔥
## Mobile Machine Control | CODESYS (ST) | CAN

We develop CODESYS-based control software for mobile machines.

[![Structured Text](assets/badges/structured-text.svg)](#)
[![CODESYS](assets/badges/codesys.svg)](#)
[![PLC](assets/badges/plc.svg)](#)
[![HMI](assets/badges/hmi.svg)](#)

## 🎯 What We Work On

- **Machine control logic**: control software for mobile machines such as
  truck-mounted aerial platforms, built on a layered architecture.
- **Operator displays**: on-vehicle screens that show levels, states and
  alarms, and let the crew set limits.
- **CAN communication**: reading field sensors over CAN and checking the
  data before it reaches the control logic.

## 🛠 How We Build

- A written naming and coding standard for every Structured Text object.
- Field signals are checked before use. Lost CAN data and invalid sensor
  ranges are handled in code, not left to the operator.
- Safety-related work follows the software principles of IEC 61508-3 and
  ISO 13849-1, with SIL 2 as the target level. SIL 2-Ready, no formal
  certification.

## 📂 Repositories

Our repositories are private and carry a proprietary license.

| Repository | What it is |
|---|---|
| `tap-control-platform` | Control software for a truck-mounted aerial platform: articulated-telescopic boom with turntable and levelled basket. Follows IEC 61508-3 and ISO 13849-1 software principles. SIL 2-Ready, no formal claim. In development. |
| `water-foam-level` | Water and foam tank level indication for a fire truck over CAN, with a configuration page for sensor limits. |

## 📫 Contact

| | |
|---|---|
| **Web** | [ignicode.com](https://ignicode.com) |
| **Email** | info@ignicode.com |
| **Location** | Türkiye |

---

> Find the real cause, then fix it.
