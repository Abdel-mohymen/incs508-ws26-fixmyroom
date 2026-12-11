# AI Usage Log — Milestones 1 & 2 (`FixMyRoom`)

> **Academic Integrity Statement:** In strict compliance with course policy, **no AI tools were used** to generate, draft, edit, rewrite, paraphrase, or decide change tags (`[new]`, `[modified]`, `[deleted]`) for any part of `M1/SRS.md` or `M2/SRS.md`. All SRS content and change tags were written and decided independently by the team members. AI was used exclusively for vibe-coding the prototypes (`M1/prototype/` and `M2/prototype/`) and scaffolding repository/prototype documentation.

## Permitted AI Interactions Log

### Milestone 1 (`Itr1`)

| Date | Tool | Team Member | Purpose & Output Produced | Verification, Testing & Modifications |
| :--- | :--- | :--- | :--- | :--- |
| 2026-11-30 | Gemini | Mohamed Abdelmohaymen (`16008868`, `Abdel-mohymen`) | Vibe-coded the interactive single-page web prototype (`M1/prototype/index.html`) implementing the team's handwritten features (`F1`–`F5`) and requirements (`R01`–`R15`) for FixMyRoom, including Resident Portal, Caretaker Priority Queue, Fix Team Workspace, Security Vault simulation, Notification Drawer, Clock Simulator, and Traceability Matrix. | Verified in browser against all 15 requirements: tested unique ID generation (`R01`), room vs. shared-facility validation (`R02.1`/`R02.2`), mandatory problem overview (`R03`), simulated PII encryption & role masking (`R04`), caretaker priority scale 1–4, hazard P4 override, and auto-sorting (`R05`–`R09`), repair-type approval blocking (`R12`), assignment notifications (`R13`), lifecycle transitions (`R11.1`–`R11.3`), 4-hour overdue red flagging & Head of Caretaker alert (`R14`), and live elapsed-time counters (`R15`). |
| 2026-11-30 | Gemini | Mohamed Abdelmohaymen (`16008868`, `Abdel-mohymen`) | Generated initial structure for `README.md`, `M1/prototype/README.md`, and `AI-USE.md` based on the official teams sheet and team-supplied GitHub usernames. | Reviewed all student IDs, names, and GitHub handles against the Final Teams Sheet and verified run instructions match `M1/prototype/index.html`. |

### Milestone 2 (`Itr2`)

| Date | Tool | Team Member | Purpose & Output Produced | Verification, Testing & Modifications |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-11 | Gemini | Mohamed Abdelmohaymen (`16008868`, `Abdel-mohymen`) | Updated the interactive prototype (`M2/prototype/index.html`) from the Milestone 1 version to reflect the team's Milestone 2 SRS changes: added the **Management Reports** tab for `F6` (`R16` average resolution time per priority, `R17` Priority 4 fixed-within-4h percentage, `R18` managerial-only role access control, `R19` total fixed count, `R20` unfixed count per priority), removed `F5` (`R14` overdue alerts/red highlight and `R15` live elapsed-time displays), updated `R09` (`≤ 4h`) and `R12` (reject unapproved assignments), and updated the interactive Traceability Matrix (`R01`–`R20`). | Verified in browser: confirmed non-managerial roles are blocked on Management Reports (`R18`), checked live math for `R16`/`R17`/`R19`/`R20` before and after completing `FMR-1006`, confirmed `R12` rejects unapproved assignments, and verified all `R14`/`R15` UI elements were removed. |
| 2026-12-11 | Gemini | Mohamed Abdelmohaymen (`16008868`, `Abdel-mohymen`) | Updated `M2/prototype/README.md` walkthrough and added Milestone 2 entries to `AI-USE.md`. | Checked demo steps against `M2/prototype/index.html` and confirmed all Milestone 1 log entries were preserved unchanged. |
