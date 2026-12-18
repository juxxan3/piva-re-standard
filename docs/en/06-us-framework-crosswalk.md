# 06 · U.S. framework crosswalk

> **PIVA-RE 1.0 · v1.1.0 · Bilingual Edition (EN / ES) · December 2026** · License [CC BY-SA 4.0](../../LICENSE) · 🌐 English | [Español](../es/06-mapeo-marcos-eeuu.md)

Informative mapping of PIVA-RE 1.0 controls to NIST AI RMF 1.0, NIST CSF 2.0, COPPA and FERPA.

This document is a thematic view of the [full protocol](00-full-protocol.md). It keeps the original clause numbering so that cross-references match in both views.

## Annex D (informative). U.S. framework crosswalk: NIST AI RMF 1.0, NIST CSF 2.0, COPPA and FERPA

> **Informative Crosswalk — Not Legal Advice.** This annex is a technical alignment guide. It shows where PIVA-RE 1.0 controls support outcomes described in U.S. frameworks and laws. It is not legal advice, does not determine whether an institution or vendor complies with COPPA or FERPA, and is not an official certification, attestation or endorsement by NIST, the Federal Trade Commission (FTC) or the U.S. Department of Education. Each institution MUST confirm its obligations with qualified counsel, including state laws that may be stricter.

### D.1 How to read this crosswalk

- **NIST AI RMF 1.0** (NIST AI 100-1, January 2023) organizes AI risk management into four functions: GOVERN, MAP, MEASURE and MANAGE. The table cites the function and category (for example, GOVERN 6, third-party risks).
- **NIST CSF 2.0** (February 2024) organizes cybersecurity outcomes into six functions: Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS) and Recover (RC). The table cites the category (for example, PR.AA, identity management, authentication and access control).
- **COPPA** (15 U.S.C. §§ 6501–6506; FTC rule at 16 CFR Part 312) applies to *operators* of online services directed to children under 13, or that knowingly collect their personal information. It does not apply to the school itself, but it governs the vendors whose extensions and cloud services the lab uses. The FTC's amended rule, published on April 22, 2025 (compliance date April 22, 2026), adds biometric identifiers to the definition of personal information; photos, videos and audio files that contain a child's image or voice were already covered. In the school context, FTC guidance allows a school to authorize collection on the parents' behalf only for the educational purpose and not for any commercial use.
- **FERPA** (20 U.S.C. § 1232g; 34 CFR Part 99) applies to educational agencies and institutions that receive funds from the U.S. Department of Education. It protects *education records*, meaning records directly related to a student and maintained by the institution or by a party acting for it. Disclosure needs written parental consent unless an exception applies, such as the *school official* exception for vendors under the institution's direct control.
- A dash (—) means the framework has no direct counterpart for that control.

### D.2 Crosswalk table

| PIVA-RE 1.0 control | NIST AI RMF 1.0 | NIST CSF 2.0 | COPPA (16 CFR Part 312) | FERPA (34 CFR Part 99) |
|---|---|---|---|---|
| §3 Governance, RACI and competence | GOVERN 1 (policies), GOVERN 2 (accountability, roles and training) | GV.RR (roles and responsibilities), GV.PO (policy), PR.AT (awareness and training) | — (operator obligation; supports the school's oversight of vendors) | Staff access limited to *school officials* with a legitimate educational interest (§ 99.31(a)(1)) |
| 4.1.1 Tier 1 / Tier 2 extension classification | MAP 4 (third-party components), GOVERN 6 (third-party policies) | ID.AM (asset management), GV.SC (supply chain risk management) | Tier 1 local processing keeps children's images away from the operator; Tier 2 services are COPPA operators when they collect personal information | Tier 2 vendors that receive student data MUST qualify under an exception, such as the school official exception |
| 4.1.2 Vendor governance, PII Controller and Processor roles, Zero-Retention Policy | GOVERN 6, MANAGE 3 (third-party risks managed) | GV.SC, GV.OC (organizational context, legal requirements) | Operator notice, data retention limited to what is reasonably necessary, and a written data retention policy (§ 312.10); school authorization limited to the educational purpose | School official exception: vendor under direct control, using data only for the authorized purpose (§ 99.31(a)(1)(i)(B), § 99.33(a)) |
| 4.1.3 AI Impact Assessment (AIIA) | MAP 1 (context), MAP 3 (benefits and costs), MAP 5 (impacts on individuals and groups) | ID.RA (risk assessment), GV.OC | Documents which COPPA-covered data each service would collect | Documents whether any education record is created or disclosed |
| 4.1.4 Verifiable parental consent and equivalent alternative | GOVERN 5 (engagement with affected parties), MAP 5 | GV.OC | Verifiable parental consent before collecting personal information (§ 312.5), or school authorization for the educational purpose only | Prior written consent for disclosures not covered by an exception (§ 99.30) |
| 4.2.1 Network segregation and DNS filtering | MANAGE 2 (risk treatment) | PR.IR (technology infrastructure resilience), PR.PS (platform security), DE.CM (continuous monitoring) | Supports reasonable security for children's data (§ 312.8) | Supports *reasonable methods* to protect education records (§ 99.31(a)(1)(ii)) |
| 4.2.2 Generic station accounts and local station-to-student log | MANAGE 2 | PR.AA (identity management, authentication and access control), DE.AE (adverse event analysis) | Generic accounts avoid sending a child's email address or other online contact information to the operator | Classroom account segregation keeps student identities out of vendor systems; the local log is an education record and MUST be access-restricted |
| 4.2.3 Physical webcam shutters | MANAGE 2 | PR.PS, PR.DS (data security) | Limits collection of photos and videos of children | Limits the creation of recordings that could become education records |
| 4.2.4 Wireless security and kit inventory | — | ID.AM, PR.PS | — | — |
| 4.2.5 Software integrity and allowlist | GOVERN 6 | PR.PS, GV.SC | — | — |
| 4.3.1 No biometrics by default (Data Minimization) | MEASURE 2 (privacy, safety and fairness evaluated), MANAGE 2 | PR.DS | Avoids collecting images, voice and biometric identifiers; stricter than COPPA, which permits collection with verifiable parental consent | Avoids creating education records that contain student images |
| 4.3.2 Exceptional gestures or faces (Biometric Template Protection) | MEASURE 2, MANAGE 2 | PR.DS | Biometric identifiers are personal information under the amended rule; processing stays ephemeral and local | If a recording is kept and is directly related to a student, it is an education record |
| 4.3.3 Bias and data poisoning validation | MEASURE 2 (fairness, security and resilience) | ID.RA | — | — |
| 4.3.4 Fail-Safe physical limits | MEASURE 2 (safety), MANAGE 1 (high-priority risks treated) | PR.PS | — | — |
| 4.3.5 Human-in-the-Loop oversight | MAP 3 (human oversight), MANAGE 2 | GV.RR | — | — |
| 4.4 Classroom Teardown and sanitization | MANAGE 2 | PR.DS | Deletion of children's personal information once it is no longer needed (§ 312.10) | Reduces the student data that the institution and its vendors maintain |
| §5 Risk matrix R-01 to R-06 | MAP 5, MEASURE 1 (methods), MANAGE 1 | ID.RA, GV.RM (risk management strategy) | — | — |
| §6 Incident Response (five phases) | MANAGE 4 (response, recovery and communication) | DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO | Written information security program for children's personal information (§ 312.8) | Record of disclosures (§ 99.32); breach notification follows state law and the institution's policy |
| §7 KPIs and internal audit | MEASURE 3 (risk tracking), MEASURE 4 (feedback), GOVERN 1 | GV.OV (oversight), ID.IM (improvement) | — | — |
| §8 Formal adoption and approval | GOVERN 1, GOVERN 2 | GV.PO, GV.RR | — | Annual notification of FERPA rights remains the institution's own duty (§ 99.7) |

### D.3 Notes on scope

1. **COPPA and the 13-year threshold.** COPPA protects children under 13. PIVA-RE applies its child privacy controls to every K-12 student, so for students aged 13 to 17 it goes beyond COPPA.
2. **COPPA does not ban images or biometrics.** It requires notice, verifiable parental consent (or school authorization for the educational purpose) and limits on retention and use. The PIVA-RE rule of no biometrics by default (4.3.1) is a design choice that is stricter than COPPA.
3. **FERPA applies to the institution.** FERPA binds institutions that receive U.S. Department of Education funds. Private schools without such funds may fall outside FERPA but still be subject to state law.
4. **State laws.** Many states have student privacy laws and biometric privacy laws (for example, the Illinois Biometric Information Privacy Act) that can be stricter than federal law. They are outside the scope of this crosswalk.
5. **Not a compliance determination.** Implementing a PIVA-RE control does not by itself make an institution or vendor compliant with COPPA or FERPA. Use this table to locate evidence and gaps, not as a legal conclusion.

### D.4 Informative references (United States)

| Reference | Issuer | Subject |
|---|---|---|
| NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), 2023 | National Institute of Standards and Technology | AI risk management |
| NIST CSWP 29, The NIST Cybersecurity Framework (CSF) 2.0, 2024 | National Institute of Standards and Technology | Cybersecurity risk management |
| Children's Online Privacy Protection Act, 15 U.S.C. §§ 6501–6506; Children's Online Privacy Protection Rule, 16 CFR Part 312 (amended rule published April 22, 2025) | Federal Trade Commission | Online privacy of children under 13 |
| Family Educational Rights and Privacy Act, 20 U.S.C. § 1232g; 34 CFR Part 99 | U.S. Department of Education | Privacy of student education records |

---

<!-- nav -->
[← Previous: Governance, AIIA and KPIs](05-governance-aiia-and-kpis.md) | [Index](../../README.md) | [Next: Templates →](../../templates/en/aiia-assessment-template.md)
