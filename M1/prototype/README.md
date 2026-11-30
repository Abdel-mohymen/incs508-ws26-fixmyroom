# FixMyRoom — Interactive Prototype (`M1/prototype/`)

## Running the Prototype
1. Open `M1/prototype/index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari), **or**
2. Run a local static server from `M1/prototype/`:
   ```bash
   python3 -m http.server 8000
   ```
   and open `http://localhost:8000`.

> Note: Tailwind CSS and Lucide icons load via CDN for styling; all application logic and sample data run 100% locally in the browser using `localStorage` (click the reset icon in the top-right bar to restore initial sample data at any time).

## Demo Walkthrough (F1–F5 & R01–R15)

1. **Resident Portal (`F1`, `F3`, `F5` — `R01`, `R02`, `R03`, `R11`, `R15`):**
   - Toggle between **Resident's Room (`R02.1`)** and **Shared Facility (`R02.2`)** to see the required fields adapt.
   - Submit a new request to generate a unique ID (`R01`) and see it appear under **My Maintenance Requests** with its 3-step lifecycle stepper (`R11`) and live elapsed time (`R15`).
2. **Caretaker & Head of Caretaker (`F2`, `F4`, `F5` — `R05`–`R10`, `R12`–`R15`):**
   - Click **Set Priority (F2)** on `FMR-1003` (pending evaluation). Toggle **Poses a Safety Hazard (`R08`)** to see priority lock to **4 (Very High)** with the **1–4h SLA (`R09`)**, and watch the queue auto-sort `4 → 1` (`R07`).
   - Click **Assign Team (F4)** on an **Electrical** request and intentionally choose an unapproved member (e.g., Hans Weber) to trigger the **R12 Approval Block**, which displays the filtered list of approved members (Elena Rossi). Assign to Elena Rossi to trigger status `Awaiting Fix Team Response` (`R11.1`) and send the **R13 in-app notification** (check the **Alerts** bell).
   - Observe `FMR-1001` already flagged **Overdue** in red (`R14`), or click **`+4h`** in the top Clock Simulator to push any new Priority 4 request past 4 hours and trigger a live `R14` Head of Caretaker alert.
3. **Fix Team / Contractors (`F3`, `F4` — `R10`, `R11.2`, `R11.3`, `R13`):**
   - Switch between internal caretakers and external contractors to view their assigned requests (`R10`).
   - Click **Approve & Start Fix (`R11.2`)** (`Awaiting Fix Team Response` → `Undergoing Fix`) and **Confirm Completion (`R11.3`)** (`Undergoing Fix` → `Fixed`).
4. **Security Vault (`R04`):**
   - Switch between **Raw Database Storage** (simulated AES-256-GCM ciphertext), **Authorized Caretaker**, and **External Contractor** (masked PII) to demonstrate encryption at rest and least-privilege access.
5. **Traceability Matrix (`R01`–`R15`):**
   - Use the **Traceability Matrix** tab to inspect every requirement and click **Jump & Demo →** to navigate directly to its live UI control.
