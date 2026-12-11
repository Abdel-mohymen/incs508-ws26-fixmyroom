# FixMyRoom — Interactive Prototype (`M2/prototype/`)

## Running the Prototype
1. Open `M2/prototype/index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari), **or**
2. Run a local static server from `M2/prototype/`:
   ```bash
   python3 -m http.server 8000
   ```
   and open `http://localhost:8000`.

> Note: Tailwind CSS and Lucide icons load via CDN for styling; all application logic and sample data run 100% locally in the browser using `localStorage` (click the reset icon in the top-right bar to restore initial M2 sample data at any time).

## Summary of Milestone 2 (`Itr2`) Prototype Changes
- **Added Feature `F6` (`R16`–`R20`):** Added the **Management Reports** tab with managerial-only access control (`R18`), total `"Fixed"` requests count (`R19`), Priority 4 `"Fixed"` within 4 hours percentage (`R17`), average creation-to-`"Fixed"` time per priority level (`R16`), and current unfixed requests count per priority level (`R20`).
- **Removed Feature `F5` (`R14`, `R15`):** Removed the red `"Overdue"` flagging and Head of Caretaker overdue alerts (`R14`), as well as the live elapsed-time displays on the Caretaker and Resident views (`R15`).
- **Updated Modified Requirements:**
  - `R09`: Updated Priority 4 turnaround label from `1–4h` to `Within 4h` (`≤ 4h`).
  - `R12`: Assignment validation rejects unapproved fix team members for the request's repair type.
  - `R13`: Retained Fix Team in-app assignment notifications in the **Alerts** drawer.

## Demo Walkthrough (`F1`–`F4`, `F6` & `R01`–`R13`, `R16`–`R20`)

1. **Resident Portal (`F1`, `F3` — `R01`, `R02`, `R03`, `R11`):**
   - Toggle between **Resident's Room (`R02.1`)** and **Shared Facility (`R02.2`)** to verify dynamic required fields.
   - Submit a new request to auto-generate a unique ID (`R01`) and track its 3-step lifecycle (`R11`) under **My Maintenance Requests**.
2. **Caretaker & Head of Caretaker (`F2`, `F4` — `R05`–`R10`, `R12`, `R13`):**
   - Click **Set Priority (F2)** on `FMR-1003`. Toggle **Poses a Safety Hazard (`R08`)** to lock Priority `4` (Very High, `≤ 4h` per `R09`) and watch the queue auto-sort `4 → 1` (`R07`).
   - Click **Assign Team (F4)** on an **Electrical** request and choose an unapproved member (e.g., Hans Weber) to trigger the **`R12` Assignment Rejection**. Assign to an approved member (Elena Rossi) to transition status to `Awaiting Fix Team Response` (`R11.1`) and send an `R13` in-app notification.
3. **Fix Team / Contractors (`F3`, `F4` — `R10`, `R11.2`, `R11.3`, `R13`):**
   - Switch between caretakers and external contractors to view assigned requests (`R10`).
   - Use **Approve & Start Fix (`R11.2`)** and **Confirm Completion (`R11.3`)**—completing `FMR-1006` (Priority 4, created 90m ago) updates the **Management Reports** metrics live!
4. **Management Reports (`F6` — `R16`, `R17`, `R18`, `R19`, `R20`):**
   - Switch **Logged-in User Role** to Caretaker, Resident, or External Contractor to verify **`R18` Access Restricted** blocks non-managerial users.
   - Switch back to a Managerial User (Ms. Sabine Kraus or Management Board) to view:
     - **`R19`**: Total `"Fixed"` requests.
     - **`R17`**: Percentage of Priority 4 requests `"Fixed"` within 4 hours of creation.
     - **`R16`**: Average time from creation to `"Fixed"` for each priority level (`1`–`4`).
     - **`R20`**: Current unfixed requests count for each priority level (`1`–`4`).
5. **Security Vault (`R04`):**
   - Toggle between **Raw Database Storage** (simulated AES-256-GCM ciphertext), **Authorized Caretaker**, and **External Contractor** (masked PII).
6. **Traceability Matrix (`R01`–`R20`):**
   - Inspect all active, modified, new, and deleted requirements and click **Jump & Demo →** to navigate directly to each live UI control.
