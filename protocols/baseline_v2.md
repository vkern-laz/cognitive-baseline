# Baseline Measurement Protocol — Revision 2
## Kern Research Group / Cognitive Baseline Programme
### Effective: January 2018

---

## 1. Purpose

This protocol defines the standard procedure for establishing a cognitive baseline measurement for each study participant prior to any phase-specific intervention. All measurements must be recorded using the KRG session format and submitted to the data custodian within 24 hours of completion.

---

## 2. Pre-session requirements

- Subject must have had no less than 7 hours of sleep in the preceding 24 hours
- No psychoactive substances (including caffeine) for 4 hours prior
- Written informed consent on file (Form KRG-C-01)
- Isolation room pre-cleared and calibrated

---

## 3. Measurement sequence

**3.1 — Verbal recall (15 min)**
Present the subject with a standardised word list (List A or List B, alternating per session). Record immediate recall, then delayed recall after a 10-minute distractor task.

**3.2 — Spatial orientation (10 min)**
Standard grid navigation task. Record completion time and deviation index.

**3.3 — Identity anchoring (20 min)**
Subject is asked to provide free-form responses to the following prompts:
- "Describe who you are in three sentences."
- "Name three things you would always remember, regardless of circumstances."
- "What would remain of you if you forgot everything?"

Responses are recorded verbatim and scored by the reviewing researcher.

> **Note (added 2018-11-02):** Identity anchoring responses for Subject ALPHA have shown consistent anomalous patterns since Phase 6. Results are not comparable to cohort norms. Flagged for separate analysis.

**3.4 — Deviation index calculation**
Aggregate score from 3.1–3.3. Values above threshold (see `thresholds.json`) trigger mandatory review before phase progression.

---

## 4. Data handling

All session data must be exported in .krg format using `parse_sessions.py`. Raw audio recordings are stored on the internal NAS only — do not commit to version control.

---

## 5. Revision history

| Version | Date       | Changes                                      |
|---------|------------|----------------------------------------------|
| 1.0     | 2015-03-10 | Initial protocol                             |
| 1.3     | 2016-08-22 | Added identity anchoring section             |
| 2.0     | 2018-01-15 | Revised deviation thresholds for phases 9–11 |
| 2.1     | 2018-11-02 | Note added re: Subject ALPHA anomaly         |
