# Sunrise Hospital: The 48-Hour AI Challenge

**Author:** Karan Chauhan  
**Program:** MBA Healthcare, Chitkara Business School  
**Course:** Prompt Engineering, AI & ML (Assessment 1)  
**Case Context:** Sunrise Multispeciality Hospital, Ludhiana (250-bed private hospital)

---

## Overview
This repository contains the complete deliverables for **The 48-Hour AI Challenge**, an evidence-based audit evaluating where Generative AI adds operational value in hospital management and where unchecked hallucinations or reasoning gaps create clinical and financial risk.

## Repository Contents
1. **`Sunrise_48_Hour_AI_Challenge_Karan_Chauhan.docx`**  
   - **Executive Brief to CEO Dr. Kavita Bedi:** Summary of AI wins, caught hallucinations, and the final dialysis unit recommendation.
   - **Mission 1–4 Portfolio:** Detailed breakdown of cross-tool citation audits, bilingual patient communication, patient complaint triage, and dialysis unit unit-economics.
2. **`Sunrise_48_Hour_AI_Challenge_Karan_Chauhan.xlsx`**  
   - **Tab 1 (`Master AI Diary`):** Complete prompt-by-prompt log across Missions 1–4 (`Mission`, `Tool`, `My prompt`, `What the AI said`, `What was wrong`, `My better prompt`, and `Score 1-5`).
   - **Tab 2 (`Mission 3 - Complaints`):** Item-by-item classification audit of all 10 Data Pack complaints comparing Zero-Shot (`8/10`) vs. Few-Shot (`10/10`) accuracy.
   - **Tab 3 (`Mission 4 - Dialysis Model`):** Dynamic Excel financial model comparing the **70% Occupancy Base Case**, **55% Occupancy Twist**, and **Blended PM-JAY Tariff Scenario** with sensitivity charts.

---

## Key Findings by Mission

| Mission | Prompt Engineering Skill | Key Result & AI Mistake Caught |
| :--- | :--- | :--- |
| **Mission 1: The Trust Test** | Cross-Tool Verification (ChatGPT, Gemini, Claude) | Caught ChatGPT fabricating two non-existent Indian dialysis studies (`2/5`); Claude was most honest (`4/5`) by declining to invent unverified citations. |
| **Mission 2: The Patient Letter** | Zero-Shot vs. **R-T-C-F-C** Framework | Upgraded a vague one-liner (`2/5`) into a structured English + Gurmukhi Punjabi pre-surgery fasting handout (`5/5`) separating 6-hr solid and 2-hr plain water rules. |
| **Mission 3: The Complaint Pile** | Zero-Shot vs. **Few-Shot** Classification | Improved triage accuracy from `8/10` to `10/10` by adding 3 boundary examples that fixed misrouting of TPA cashless delays (`Billing`) and medication counseling (`Clinical care`). |
| **Mission 4: The Dialysis Decision** | **Chain-of-Thought** + Gov Scheme Fact-Check | **Verdict: Go with Conditions.** At 70% occupancy, profit is `₹1,50,750/mo` (`8.29-yr` payback on `₹1.5 Cr` capex); at 55% occupancy, the unit loses `₹10,125/mo`. Corrected AI errors on PMNDP BPL-only eligibility and PM-JAY package rates. |

---

*Note: All hospital patient complaints and financial figures are based on the fictional Assessment 1 Data Pack. Grammar checked with AI assistance.*
