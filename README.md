# Task 3: AI-Assisted SMS Localisation

**Name:** Ritesh Kumar Singh  
**Course:** B.Tech CSE (Data Science), Technocrats Institute of Technology, Bhopal  
**Internship:** Generative AI — Torodo by Workora  
**Language:** Hindi (`hi`)  
**Dataset:** Jalrekha River Ferries SMS Alerts (`source/sms_templates_en.csv`)  

---

## Overview

This repository contains my submission for **Task 3: AI-Assisted SMS Localisation**. The goal was to translate 15 public-address river ferry SMS alerts from English into polite, everyday Hindi using a free AI model, then manually post-edit every translation against the Jalrekha SMS style guide.

All curly-bracket placeholders (such as `{ghat}`, `{time}`, `{route_code}`, `{date}`, `{vessel}`, `{hold_code}`, and `{pass_id}`), `Jalrekha:` prefixes, and `0–9` digits are preserved accurately, and all emojis are removed to keep SMS length within budget.

---

## Files Included

* **`Task3_SMS_Localisation_Hindi-v2.xlsx`** — Main deliverable with two sheets:
  1. **`Translations`**: 15 English SMS alerts, raw AI drafts (`Claude`), human post-edited Hindi versions, mistake types, comments, and live formulas for character length (`=LEN(...)`) and UCS-2 SMS parts (`=IF(H<=70,1,ROUNDUP(H/67,0))`).
  2. **`Prompt and summary`**: The full reusable translation prompt and the 8-sentence summary of findings.

---

## Mistake Type Breakdown (15 Messages)

| Mistake Type | Count |
| :--- | :---: |
| Too formal | 9 |
| Wrong word | 2 |
| Too long | 2 |
| Wrong meaning | 1 |
| No mistake | 1 |
| **Total** | **15** |

---

## Key Findings

* **Strengths:** The AI preserved all `{placeholder}` tags, `0–9` digits, and the `Jalrekha:` brand prefix across all 15 messages.
* **Most common issue:** Overly formal, textbook Hindi (`विलंबित`, `प्रस्थान करेगी`, `नवीनीकृत`) instead of everyday spoken words (`लेट`, `चलेगी`, `रिन्यू`).
* **Most serious issue:** `मासिक उत्तीर्ण` (meaning passing an exam) was used for *monthly pass* due to a faulty glossary entry in the prompt—corrected to `मासिक पास`.
* **Next step for prompt engineering:** Fix the glossary first, add spoken Hindi examples (like `लेट` and `बंद`), and explicitly target a 2-SMS-part limit.

---

## How to View

Open `Task3_SMS_Localisation_Hindi-v2.xlsx` in Excel or Google Sheets to inspect all translations, live SMS part formulas, the reusable prompt, and the summary.
