# Task 3: AI-Assisted SMS Localisation

**Name:** Ritesh Kumar Singh\
**Course:** B.Tech CSE (Data Science), Technocrats Institute of Technology, Bhopal\
**Internship:** Generative AI — Torodo by Workora\
**Language:** Hindi (`hi`)\
**Dataset:** `source/sms_templates_en.csv` & `source/style_guide.md` (Jalrekha River Ferries SMS alerts)

---

## Overview

This project localises **15 Jalrekha River Ferries SMS alerts** from English into plain, commuter-friendly **Hindi** using an AI-assisted translation and human post-editing workflow. It compares raw AI translations against human-corrected versions, classifies the types of errors made by the model, checks SMS length/parts limits, and documents how to improve the reusable prompt.

---

## What's Inside

* `Task3_SMS_Localisation_Hindi-v2.xlsx` — Main spreadsheet containing:
  * **Sheet 1 (`Translations`):** 15 SMS templates (`DLY-01`, `DLY-03`, `DLY-04`, `SUS-01`, `SUS-02`, `SUS-05`, `RST-01`, `HLD-02`, `HLD-03`, `HLD-04`, `PAS-01`, `PAS-02`, `TMT-02`, `SAF-01`, `LST-02`) with original English, raw AI draft, human-corrected Hindi version, mistake type, notes, live character length (`=LEN(...)`), and SMS parts (`=IF(...)`).
  * **Sheet 2 (`Prompt and summary`):** The full reusable translation prompt and an 8-sentence summary of findings.
* `source/` *(optional reference)* — Original English templates (`sms_templates_en.csv`) and style guide (`style_guide.md`).

---

## Summary of Error Types (15 Messages)

| Mistake Type | Count |
| --- | --- |
| `too formal` | 9 |
| `wrong word` | 2 |
| `too long` | 2 |
| `wrong meaning` | 1 |
| `no mistake` | 1 |

---

## Localisation Rules Followed

* **Brand prefix:** Every message starts with `Jalrekha:` in Latin letters.
* **Placeholders:** All curly-bracket placeholders (e.g., `{ghat}`, `{time}`, `{amount}`, `{vessel}`) are kept unchanged.
* **Digits & Money:** Only `0–9` digits are used; `₹` is placed directly before `{amount}`.
* **No emoji:** Warning emojis (e.g., `⚠️` in `SAF-01`) are removed to avoid unnecessary Unicode bloat on basic phones.
* **SMS budget:** Character lengths and SMS parts are tracked with live formulas so every message fits within the 2-part UCS-2 limit.

---

## Key Takeaway

The AI draft preserved placeholders and numbers well, but frequently defaulted to overly formal Hindi phrasing, occasional literal word choices, and slightly verbose sentences that increase SMS length. Tightening the prompt with explicit everyday commuter phrasing, concise length targets, and a glossary of preferred ferry terms significantly reduces the need for manual post-editing.