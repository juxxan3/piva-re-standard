# 04 · Operations, Teardown and incidents

> **PIVA-RE 1.0 · v1.1.0 · Bilingual Edition (EN / ES) · December 2026** · License [CC BY-SA 4.0](../../LICENSE) · 🌐 English | [Español](../es/04-operacion-cierre-e-incidentes.md)

What the instructor does at the end of every session and how the institution responds to an incident.

This document is a thematic view of the [full protocol](00-full-protocol.md). It keeps the original clause numbering so that cross-references match in both views.

## 4.4 Phase 4: Classroom Teardown and post-session sanitization (ISO/IEC 27002, control 8.10)

Because project files (for example, `.mblock`) and the browser cache can retain image samples used during training, at the end of every session the instructor MUST carry out the following sanitization procedure (see [`classroom-teardown-checklist.md`](../../templates/en/classroom-teardown-checklist.md)):

#### 4.4.1 Physical camera closure

Slide the physical privacy cover closed on 100% of workstations.

#### 4.4.2 Purging temporary artifacts and projects

Delete local test projects from temporary folders and sign out, clearing the cache and local data of the browser or application (for example, mBlock 5 web or desktop), using an automated teardown script or a guest or frozen profile (disk-freeze software or a resettable standard account).

#### 4.4.3 Technical verification of take-home files

If a student wants to take their project file home, the instructor applies a verifiable check before exporting it: confirm that no image blocks or image models are embedded in the project package (or export only the logical block template, without the dataset), confirming zero images of classmates' faces.

#### 4.4.4 Hardware restoration

Power off the kits, disconnect batteries and USB cables, and confirm the factory firmware has been restored at the end of each course cycle.

## 6. Security and privacy Incident Response (ISO/IEC 27035-1:2023)

In line with ISO/IEC 27001:2022 and the five-phase cycle of ISO/IEC 27035-1:2023, any anomalous event (unauthorized capture of a child, accidental upload of personal images to the cloud, improper access to a programming environment account, or irregular network behavior) triggers the following flow:

### 6.1 Planning and preparation

Before each cohort, keep the emergency contacts (`[ACADEMIC-LEADERSHIP]`, `[PRIVACY-LEAD]` and parents or guardians), the station-to-student assignment log and the rapid purge scripts up to date.

### 6.2 Detection and immediate reporting

The instructor or any staff member immediately reports to `[PRIVACY-LEAD]` any suspected improper capture, anomalous export or network failure, without hiding or downplaying the event.

### 6.3 Assessment and decision (*triage*)

Within 15 minutes, `[PRIVACY-LEAD]` classifies the severity of the event (operational, network security or child privacy breach) and decides whether to formally declare an incident.

### 6.4 Response (containment, eradication, recovery and notification)

- **Containment (first 15 minutes):** cover the camera, disconnect the affected device from the network, close active sessions in the programming environment and isolate the project file involved.
- **Recording and preservation:** record in the incident log the date, time, workstation, generic account, assigned student (internal reference), active extension and what happened, without copying or distributing sensitive images.
- **Eradication and verified recovery:** carry out or request permanent local or cloud deletion, rotate the credentials of the affected account and verify the integrity of the device before returning it to the lab.
- **Transparent notification:** if the incident involves personal data or images of a child, `[ACADEMIC-LEADERSHIP]` notifies the parents or guardians within 24 to 72 hours at most (adopted as good practice inspired by international standards, in addition to the applicable national law), describing what happened and the containment measures.

### 6.5 Lessons learned and corrective action (clause 10 of ISO/IEC 42001:2023)

Update the AIIA assessment, adjust network permissions or the lesson plan, and validate that the change is effective before the next session.

---

<!-- nav -->
[← Previous: Lab technical security](03-lab-technical-security.md) | [Index](../../README.md) | [Next: Governance, AIIA and KPIs →](05-governance-aiia-and-kpis.md)
