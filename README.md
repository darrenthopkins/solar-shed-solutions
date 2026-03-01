# Smart Solar Kit v1 — Shunt-Based Telemetry + Remote Control Architecture

## Overview

This document describes the **Smart Essentials v1 architecture** for a scalable solar shed / boathouse kit platform.

The system is designed to:

- Avoid dependence on undocumented battery BMS protocols
- Avoid vendor lock-in
- Work with low-cost PWM charge controllers
- Enable real telemetry and remote control
- Provide a foundation for SaaS-based fleet monitoring

The core principle:

> The battery shunt becomes the authoritative measurement layer.

# Smart Solar Kit v1 — TL;DR Architecture Diagram

## 1️⃣ Physical Power + Measurement Layer

                ☀️ Solar Panel
                       │
                       ▼
              Charge Controller
                       │
                       ▼
                  🔋 Battery (+)
                       │
                       │
                  🔋 Battery (-)
                       │
                       ▼
                   [ SHUNT ]
                       │
                       ▼
                System Negative Bus
                 │        │       │
                 ▼        ▼       ▼
              Inverter   Lights   Cooler


KEY:
- All current flows through the SHUNT.
- The shunt measures every amp in and out of the battery.
- This becomes the system’s “fuel gauge.”



## 2️⃣ Telemetry + Control Layer

                   [ SHUNT ]
                       │
                       ▼
                📡 Gateway (ESP32)
                       │
              ┌────────┴────────┐
              ▼                 ▼
        🔌 Relay Outputs     WiFi / LTE
       (Load Control)            │
                                  ▼
                               ☁️ Cloud



## 3️⃣ Mobile App (Customer View)

-------------------------------------------------
|   Shed Power Status                          |
|-----------------------------------------------|
|   Battery:      78%                          |
|   Current Load: 6.4A                         |
|   Net Power:    -82W                         |
|   Est. Runtime: 1.9 days                     |
|-----------------------------------------------|
|   Alerts:                                     
|   • Solar not detected today                 
|   • Deep discharge last night                
|-----------------------------------------------|
|   Controls:                                  
|   [ Toggle Inverter ]                        
|   [ Winter Mode ]                            
|   [ Reset Cooler Circuit ]                   
-------------------------------------------------



## What This Enables (At a Glance)

✔ Accurate battery SOC  
✔ Runtime estimation  
✔ Low-battery alerts  
✔ Detect charging vs not charging  
✔ Remote load control  
✔ Fleet monitoring across installs  

---

## What It Does NOT Require

✖ Documented battery BMS  
✖ Smart inverter  
✖ Smart loads  
✖ Proprietary vendor app  

The shunt is the truth source.
The gateway turns it into SaaS.

---

# System Architecture

## Core Components

### 1. Battery (LiFePO4)

- Contains internal BMS (safety only)
- BMS is **not** relied upon for telemetry
- Treated as a protected energy storage block

### 2. Battery Shunt (Required)

Installed in the battery negative path:

Battery (-) → Shunt → System Negative Bus → Controller / Inverter / Loads

The shunt measures all current in and out of the battery.

This enables:

- State of Charge (SOC %)
- Charge/discharge current (A)
- Net energy in/out (Wh / Ah)
- Depth of discharge tracking
- Usage patterns
- Battery degradation trend analysis

The shunt is the system’s **truth layer**.

### 3. Gateway (ESP32-Class Device)

Responsibilities:

- Read shunt data
- Send telemetry to cloud
- Maintain heartbeat
- Support OTA firmware updates
- Drive relay outputs for remote control

Connectivity options:

- WiFi (standard)
- LTE (optional tier for remote sites)

The gateway anchors the SaaS platform.

### 4. Optional Relay Control Block

Controlled by gateway GPIO.

Enables remote switching of:

- Inverter
- Non-critical load circuits
- Cooler circuit
- Lighting circuit

Adds real remote control capability.

---

# What the App Can Do (Shunt-Based System)

Even without smart batteries or smart charge controllers, the app provides meaningful value.

## Customer Dashboard

- SOC %
- Current draw (A)
- Charging rate (A)
- Net power (W)
- Estimated runtime remaining
- Estimated recharge time

## Smart Autonomy Estimation

Using SOC + consumption history:

- “2.1 days remaining at typical usage”
- “Battery will deplete overnight at current load”

## Alerts

The system can detect:

- Low SOC threshold
- Repeated deep discharge cycles
- No charging detected during daylight hours
- Abnormal standby draw (parasitic load)
- Voltage sag under heavy load
- Gateway offline

These reduce unnecessary service calls and protect battery life.

---

# Remote Circuit Control Capabilities

If relay hardware is installed, the app can:

## Load Shedding

If SOC drops below threshold:

- Disable inverter
- Disable non-critical loads
- Preserve battery health

## Winter Mode

- Disable high-draw circuits
- Maintain safe SOC band

## Remote Reset

- Power-cycle inverter
- Reset cooler or lighting circuits

## Scheduled Operation

- Exterior lighting schedule
- Disable loads overnight

This transforms the system from passive monitoring to active control.

---

# Fleet-Level Capabilities (Business Value)

The backend SaaS platform enables:

- Install health scoring
- Deep discharge tracking
- Battery degradation trend analysis
- “Solar not keeping up” detection
- Offline device alerts
- Service triage before dispatch

This shifts the business model from hardware-only to recurring service + telemetry.

---

# Limitations (v1)

Without upgrading the charge controller or battery:

The system does NOT directly provide:

- Exact solar panel watt production
- Daily PV harvest in precise Wh (must infer from net battery gain)
- Controller fault codes
- Per-cell battery voltage data
- Per-load energy breakdown

However:

Most customer-facing value is delivered via SOC + runtime + alerts.

---

# Why We Avoid Direct BMS Integration

Some batteries expose Modbus RS485 but lack:

- Public documentation
- Stable register maps
- Vendor guarantees

Depending on undocumented BMS integration introduces:

- Firmware break risk
- Vendor lock-in
- Maintenance burden

By measuring externally with a shunt, the system remains:

- Vendor-neutral
- Replaceable across battery brands
- Stable long-term
- Scalable across installs

---

# Upgrade Path

The architecture supports future enhancements.

## Tier 2 — Smart Controller Upgrade

Replace PWM with MPPT controller that supports documented telemetry (e.g., RS485/Modbus).

Adds:

- Real PV watt measurement
- Daily solar harvest
- Charge stage visibility
- Controller fault codes

## Tier 3 — Documented Battery Telemetry

Optional integration with batteries that provide supported APIs.

## Tier 4 — Advanced Load Monitoring

- Per-circuit current sensing
- Smart DC distribution
- Load analytics

The v1 architecture does not block these upgrades.

---

# Scalability Advantages

1. Shunt-based SOC works across battery brands.
2. Gateway firmware is controlled in-house.
3. Cloud analytics are centralized.
4. Hardware vendors can change without breaking platform.
5. Remote control enables premium service tier.
6. LTE variant enables true off-grid deployment.

---

# Summary

Smart Essentials v1 consists of:

- Existing solar + battery + inverter hardware
- Precision battery shunt
- Gateway device
- Optional relay control block
- Cloud backend + mobile app

Core Capabilities:

- Accurate SOC measurement
- Runtime estimation
- Automated alerts
- Remote circuit control
- Fleet-level monitoring

Known Limitations:

- No per-cell diagnostics
- No exact PV telemetry (without controller upgrade)
- No per-load breakdown (without additional sensors)

This provides a scalable, vendor-neutral foundation for a telemetry-driven solar microgrid SaaS platform.
