# 03 · Lab technical security

> **PIVA-RE 1.0 · v1.1.0 · Bilingual Edition (EN / ES) · December 2026** · License [CC BY-SA 4.0](../../LICENSE) · 🌐 English | [Español](../es/03-seguridad-tecnica-laboratorio.md)

Hardening of the network, accounts, cameras, kits and software, and physical safety of AI-controlled robots.

This document is a thematic view of the [full protocol](00-full-protocol.md). It keeps the original clause numbering so that cross-references match in both views.

## 4.2 Phase 2: Hardening the lab and the kits

#### 4.2.1 Network segregation and web filtering (ISO/IEC 27002, controls 8.22 and 8.23)

Classroom workstations and kits operate on `[ISOLATED-LAB-NETWORK]`, a VLAN/SSID dedicated to the lab and addressed within `[CLASSROOM-SUBNET]`, fully isolated from the administrative, financial and CCTV networks of `[INSTITUTION]` (control 8.22). Segregation is complemented by DNS filtering that blocks non-educational sites and unauthorized destinations (control 8.23).

#### 4.2.2 Anonymized institutional identities and compensating control (ISO/IEC 27002, controls 5.16 and 8.15)

Students are prohibited from signing in to the programming environment (for example, mBlock 5) with personal email addresses or with their own Google or social media accounts. Each workstation uses a generic, rotating institutional account `[CLASSROOM-STATION-ACCOUNT]` under `[INSTITUTIONAL-DOMAIN]`, with least privilege.

As a **compensating traceability control** for shared accounts, the instructor records the station-to-student assignment for each time block in an internal local log. This makes it possible to reconstruct incidents without exposing children's identities to the cloud.

#### 4.2.3 Physical webcam protection

Every lab computer has a sliding physical cover (*privacy shutter*). The camera stays physically covered for the whole class, except during the exact computer vision activity window authorized by the instructor.

#### 4.2.4 Wireless security and kit inventory (ISO/IEC 27002, control 5.9)

- For programming and uploading code, a USB cable or a dedicated 2.4 GHz wireless dongle (paired 1:1) is preferred over open Bluetooth, reducing the risk of cross-pairing or robot hijacking (*Bluejacking*) between tables.
- Every controller board (for example, the mBot's mCore, micro:bit, Arduino or ESP32) is inventoried with a visible ID on the chassis linked to its workstation, to prevent device mix-ups and ensure maintenance traceability.

#### 4.2.5 Software integrity control (ISO/IEC 27002, control 8.19)

Only the verified official version of the programming environment is installed, from the manufacturer's official source (for example, mBlock 5 from Makeblock's official website). At operating system level, workstations use standard accounts without administrator rights, so that installing software or extensions outside the course's approved allowlist is blocked.

## 4.3 Phase 3 (excerpt): AI threats and physical robot safety

#### 4.3.3 AI threat mitigation (ISO/IEC 27090:2026)

**Validation against bias and poisoning.** The instructor teaches and verifies that test datasets are balanced (different lighting, angles and a Background/Neutral class) to show how a biased or manipulated model fails.

#### 4.3.4 Physical operational safety limits (*Fail-Safe* — physical risk treatment, ISO/IEC 42001 / 23894)

Every routine in which a visual inference controls the robot's motors MUST include in its program:

- a maximum power or speed limit;
- an emergency stop condition using the built-in push button or a distance sensor (reference: the mBot's ultrasonic sensor, stopping automatically when an obstacle is closer than 15 cm);
- testing on a bounded surface (floor track or table with a barrier).

#### 4.3.5 Continuous human oversight (*Human-in-the-Loop* — ISO/IEC 42001:2023)

No computer vision system operates autonomously without the instructor's direct visual supervision.

## Annex A (informative). Reference implementations by platform

This annex shows how the controls apply to platforms commonly found in school labs. It adds no requirements and does not endorse any product. The capabilities listed are typical for each product family; the institution MUST verify them against the manufacturer's documentation for the model it uses.

| Reference platform | Typical connectivity and sensors | Main risks | Most relevant PIVA-RE controls |
|---|---|---|---|
| mBot (mCore board) with mBlock 5 | USB, Bluetooth, 2.4 GHz dongle; AI and vision extensions using the workstation camera (Teachable Machine, Video Sensing, Cognitive Services, AI Service) | Images of children in the cloud or in `.mblock` files; cross-pairing; erratic motion from false positives | 4.1.1, 4.1.2, 4.2.4, 4.3.1, 4.3.4, 4.4.3 |
| Bee-Bot | Button programming on the robot itself; no camera or wireless connection (Bluetooth variants, such as Blue-Bot, are treated as wireless kits) | Minimal data risk; device traceability and physical safety for young children | 4.2.4 (inventory), 4.3.4 (bounded area), 4.4.4 |
| micro:bit | USB; radio and Bluetooth Low Energy (BLE) | Radio messages between tables that share a channel or group; uncontrolled pairing | 4.2.4 (assign a different radio group per station and prefer USB), 4.2.5, 4.4.4 |
| Arduino (USB boards) | USB serial; optional external modules (Bluetooth, camera) | Unverified third-party libraries or firmware; wireless modules added without inventory | 4.2.4, 4.2.5 (official IDE and library allowlist), 4.4.4 |
| ESP32 (including camera variants) | Built-in Wi-Fi and Bluetooth/BLE; camera on some variants | Open access point or unauthenticated video streaming; network credentials hard-coded in sketches; over-the-air (OTA) updates without a password | 4.2.1 (only on `[ISOLATED-LAB-NETWORK]`), 4.2.2, 4.3.2, 4.4.2 (no network credentials left in exported projects) |
| Camera or AI extensions and sensors (generic) | Workstation webcam or camera with built-in AI; local or cloud processing | Biometric capture; transfer to third parties; persistence of samples | 4.1.1 (classify as Tier 1 / Tier 2), 4.1.3, 4.3.1–4.3.3, 4.4.2 |

---

<!-- nav -->
[← Previous: Child privacy and AI](02-child-privacy-and-ai.md) | [Index](../../README.md) | [Next: Operations, Teardown and incidents →](04-operations-teardown-and-incidents.md)
