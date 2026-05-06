# CareSync EHR — New User Essentials

A complete ADDIE instructional design project for a fictional Articulate Rise 360 eLearning course. The course targets newly onboarded clinical staff at a fictional hospital system and covers the four core EHR navigation tasks they need to perform independently in their first 30 days.

This project exists to demonstrate the full instructional design process — from needs analysis through evaluation planning — not just the ability to use an authoring tool.

---

## The scenario

**Organization (fictional):** Riverside Health System — three acute care facilities  
**EHR platform (fictional):** CareSync EHR, modeled on Epic/Cerner conventions  
**Problem:** 68% of new clinical hires submitted at least one CareSync navigation IT help desk ticket within their first 30 days. Only 41% rated the existing four-hour classroom orientation as adequate preparation for independent system use.  
**Solution:** A self-paced Rise 360 course replacing the classroom navigation session, delivered via HealthStream LMS on day 1 of employment.

All names, data, workflows, and system references are fictional but grounded in real EHR onboarding conventions.

---

## ADDIE deliverables

| Document | ADDIE phase | Description |
|---|---|---|
| `CareSync-Needs-Analysis.docx` | Analyze | Performance gap analysis, audience profile, task analysis, environmental constraints, recommended solution, and Kirkpatrick evaluation strategy |
| `CareSync-Course-Design-Document.docx` | Design | Learning objectives (terminal + enabling), objective-to-assessment alignment map, instructional strategy, screen-level course outline, media asset plan, and SAM iteration plan |
| `CareSync-Storyboard.docx` | Develop | Full text storyboard for all 17 screens across 4 modules — on-screen text, narration notes, interaction instructions, visual/media notes, and scenario feedback copy |
| `CareSync-Rise-Build-Guide.docx` | Develop | Step-by-step instructions for building the course in Articulate Rise 360 — block types, configuration settings, asset specs, accessibility checklist, and SCORM export instructions |
| `CareSync-Implementation-Evaluation-Plan.docx` | Implement + Evaluate | Pre-launch checklist, pilot plan, full launch plan, maintenance schedule, Kirkpatrick Level 1–4 evaluation instruments, reporting structure, and ROI narrative |

---

## Course structure

The Rise 360 course consists of four modules, each targeting one terminal learning objective:

| Module | Terminal objective | Runtime | Key interactions |
|---|---|---|---|
| 1 — Getting Started | Locate and open a patient chart without assistance | ~8 min | Labeled graphic (dashboard), scenario (patient ID), knowledge check |
| 2 — Documenting an Encounter | Document a complete encounter without errors | ~10 min | Process block, 3-decision branching scenario (medication discrepancy), knowledge check |
| 3 — Orders and Alerts | Place a medication order and respond to a critical alert | ~8 min | Flashcard set (alert types), 2-decision branching scenario, matching quiz question |
| 4 — Discharge and Handoff | Complete a discharge summary and transfer the patient record | ~8 min | Checklist block, 2-decision branching scenario, knowledge check |

**Total runtime:** 30–40 minutes  
**Assessment:** 4-question knowledge check per module (75% passing score)  
**Delivery:** Articulate Rise 360 → SCORM 1.2 → HealthStream LMS

---

## Instructional design approach

**Scenario-first instruction:** Every module opens with a clinical scenario anchored to a real task. The same character (Nurse Maria) runs through all four modules, maintaining narrative continuity and reducing cognitive load.

**Two-audience documentation:** The storyboard includes both on-screen text (for learners) and narration/audio notes, visual/media notes, and interaction instructions (for the developer/builder) — demonstrating the ability to write for multiple audiences from the same content base.

**SAM iteration built in:** The course design document includes a five-pass SAM review plan with specific focus areas per iteration (clinical accuracy, plain language, functional testing, pilot). This reflects real iterative ID practice, not a single linear pass.

**Output-grounded assessment:** Every quiz question and scenario decision point is tied to a specific learning objective in the alignment map. No orphaned assessment items, no untested objectives.

---

## Evaluation approach

Evaluation is structured around the Kirkpatrick Four-Level Model:

- **Level 1:** 5-question Likert survey embedded at course completion in HealthStream
- **Level 2:** 16 quiz questions across 4 modules + scenario completion rates via Rise analytics
- **Level 3:** 10-item preceptor observation checklist at 2 weeks + 30-day IT help desk ticket review
- **Level 4:** Quarterly IT ticket reduction vs. 50% target; preceptor time-on-navigation-support vs. baseline

Success criteria: 50% reduction in first-30-day CareSync navigation IT tickets within two quarters of launch.

---

## About this project

This project was built as an instructional design portfolio piece to demonstrate full ADDIE process documentation for a clinical eLearning course. The Rise 360 course itself is built separately in Articulate Rise 360 using the storyboard and build guide in this repo — a shareable link will be added here once the build is complete.

**Related portfolio projects:**
- [MedNotate CLI](https://github.com/bushmage/mednotate) — Node.js CLI tool for parsing clinical notes, with CLI reference and user guide
- [ShiftLog CLI](https://github.com/bushmage/shiftlog-cli) — Node.js CLI tool for manufacturing shift handoff reporting
- [Gear Changeover SOP Suite](https://github.com/bushmage/gear-changeover-sop) — Four-document controlled SOP suite for ring and pinion gear manufacturing

---

## Author

Kyle Bush — Technical Writer & Instructional Designer  
[github.com/bushmage](https://github.com/bushmage)
