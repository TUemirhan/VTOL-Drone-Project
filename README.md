# VTOL-Drone-Project


# 🦅 Project Autonomous Fixed-Wing VTOL

Welcome to the master repository for our DIY Fixed-Wing Vertical Take-Off and Landing (VTOL) drone. This project combines the hover capabilities of a multirotor with the long-range cruise efficiency of a fixed-wing aircraft.

---

## 📐 Project Goals & Baseline Specs

Our primary objective is to design, build, and program a functional scale VTOL drone capable of autonomous transition from vertical hover to forward flight.

*   **Target Weight:** < 1.5 kg (Keep it light!)
*   **Airframe Material:** Foam board / 3D-printed structural components
*   **Flight Controller Board:** (e.g., Pixhawk / Matek / Teensy)
*   **Flight Firmware:** (e.g., ArduPilot ArduPlane / PX4 Autopilot)

---

## 🛸 Airframe Architecture Choice
*We need to finalize which fixed-wing VTOL approach we are taking:*

- [ ] **Option A: QuadPlane / Hybrid VTOL** — Uses 4 dedicated vertical motors mounted on booms for hover, plus 1 rear/front motor for forward cruise. (Heavier, but highly stable transition).
- [ ] **Option B: Tailsitter** — The entire airplane points vertically up for takeoff and pitches down 90 degrees for wing-borne flight. (Mechanically simple, very challenging code transition).
- [ ] **Option C: Tiltrotor** — Motors rotate physically via servo mechanisms. (Highly efficient, highly complex mechanics).

---

## 🎖️ Defense Industry Mission Specifications

*   **Mission Profile:** ISR (Intelligence, Surveillance, and Reconnaissance)
*   **Launch Capability:** Zero-footprint vertical launch (no runway or catapult required for tactical deployment).
*   **Payload Requirements:** Mimic a gyro-stabilized electro-optical/infrared (EO/IR) camera gimbal for daytime and thermal imaging. 
*   **Data Link System:** Secure telemetry transmission to a Ground Control Station (GCS).
*   **Fail-Safe Protocols:** Autonomous Return-To-Home (RTH) on signal loss or low battery to prevent asset capture.

---

*   **Dual-Launch Versatility:** Optimized for both expeditionary VTOL (Zero-Footprint Vertical Launch) and high-efficiency CTOL (Conventional Take-Off and Landing) runway operations to extend mission range.


## 📊 Quick Links & Resources
*   **Component & Weight Tracker:** [Link to our Hardware Google Sheet]
*   **Target Reference Firmware Documentation:** [ArduPilot VTOL Setup](https://ardupilot.org/plane/docs/vtol-overview.html)
