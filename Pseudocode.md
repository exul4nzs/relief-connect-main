# QRelief System – Pseudocode (Numbered)

## 1. High-Level System Overview

The following numbered pseudocode represents the inter‑module data flow shown in the high‑level map.

1. **Onboarding & Verification**  
   → Outputs: `VerifiedProfiles`, `QRTokens`  
   → Send `VerifiedProfiles` to **Command Center**  
   → Send `QRTokens` to **Field Logistics**

2. **Mission Planning**  
   → Outputs: `EventAndStockData`, `InventoryThresholds`  
   → Send `EventAndStockData` to **Field Logistics**  
   → Send `InventoryThresholds` to **Command Center**

3. **Field Logistics**  
   → Outputs: `RealTimeLogs`  
   → Send `RealTimeLogs` to **Command Center**

4. **Command Center**  
   → Outputs: `TurnoutForecasts`, `LowStockAlerts`  
   → Send `TurnoutForecasts` to **Mission Planning**  
   → Send `LowStockAlerts` to **Mission Planning**

---

## 2. Detailed Module Pseudocode

### A. Onboarding & Verification (“The Trust Gate”)

Handles beneficiary registration, admin approval, and QR generation.

1. **Beneficiary**  
   1.1. `Start` – beneficiary signs up  
   1.2. Fill profile and upload documents  
   1.3. Submit for approval → data enters `PendingApprovalQueue`

2. **Admin Review** (loop over queue)  
   2.1. For each pending submission:  
       2.1.1. **IF** all data is verified **THEN**  
           - Approve request  
           - Auto‑generate unique QR token  
           - QR becomes visible in beneficiary’s app  
       2.1.2. **ELSE**  
           - Reject request  
           - Notify beneficiary with reason for rejection  
           - Beneficiary goes back to edit profile (go to step 1.2)

### B. Mission Planning (Resource Allocation)

Handles inventory, stock alerts, event creation, and staff assignment.

1. **Inventory Control**  
   1.1. Define items (name, category, unit)  
   1.2. Adjust stock levels (add / remove quantities)  
   1.3. Set low‑stock thresholds for each item

2. **Event Creation**  
   2.1. Create event with date and location  
   2.2. Assign items (from defined inventory) to the event  
   2.3. Assign field staff to the event

3. **Activation**  
   3.1. Event becomes active and visible to assigned staff

### C. Field Logistics (Distribution & Sync)

Core “scan‑to‑log” workflow, including offline support.

1. **Staff App**  
   1.1. Staff opens assigned event  
   1.2. Scan beneficiary QR code

2. **Verification Logic**  
   2.1. **IF** QR is valid **AND** beneficiary has not yet claimed for this event **THEN**  
       2.1.1. Display allocated items  
       2.1.2. Staff confirms handover  
       2.1.3. Proceed to sync engine (step 3)  
   2.2. **ELSE**  
       2.2.1. Show error message  
       2.2.2. Optionally perform manual search (fallback)

3. **Sync Engine**  
   3.1. **IF** network available **THEN**  
       3.1.1. Push distribution record to Supabase (cloud DB)  
   3.2. **ELSE** (offline)  
       3.2.1. Save record to local SQLite queue  
       3.2.2. When reconnection occurs, automatically push queued records to Supabase

4. **Post‑Sync**  
   4.1. Decrement stock quantities for distributed items  
   4.2. Write audit log entry (who, what, when, where)

### D. Command Center (Operational Intelligence)

Data aggregation, turnout forecasting, and dashboard reporting.

1. **Data Inputs** (collected periodically)  
   1.1. Historical attendance records  
   1.2. Approved beneficiary pool size  
   1.3. Event proximity data (distance beneficiaries travel)  
   1.4. Weather forecast from Open‑Meteo API

2. **Prediction Engine**  
   2.1. Call Turnout Forecasting RPC with inputs from 1.1 – 1.4  
   2.2. Obtain predicted turnout and confidence interval

3. **Dashboard & Alerts**  
   3.1. Display KPIs (e.g., predicted turnout, stock levels) on admin dashboard  
   3.2. Generate event summary reports from distribution logs  
   3.3. **IF** current stock < low‑stock threshold **THEN**  
       3.3.1. Trigger `LowStockAlert` to Mission Planning module  
   3.4. Send `TurnoutForecast` to Mission Planning for resource adjustment

---

## 3. Summary of Component Interactions (Pseudocode)

```pseudocode
// High-level orchestration
Onboarding → produces (Who, Security)
MissionPlanning → produces (What, Where, Resources)
FieldLogistics → executes (How)
CommandCenter → analyzes (Why, When) and sends feedback

// Cross-module triggers
CommandCenter.LowStockAlert → MissionPlanning.adjustStock()
CommandCenter.TurnoutForecast → MissionPlanning.planEventResources()
FieldLogistics.RealTimeLogs → CommandCenter.updateDashboard()
Onboarding.VerifiedProfiles → CommandCenter.updateBeneficiaryPool()