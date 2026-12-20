# [Week 2] Root Cause & GAP Analysis — Cafe X
**Project:** Cafe X ERP Implementation (Odoo)  
**Phase:** Discovery & Analysis  
**Focus:** 15% Raw Material Cost Spike (Root Cause Analysis & Strategic Gap Matrix)

---

## 1. Problem Statement
During Q3, Cafe X experienced a **15% spike in raw material costs** relative to sales revenue, directly eroding operating margins. Initial discovery reveals major operational leaks across procurement, receiving, and counter operations, exacerbated by disconnected manual Excel tracking and lack of inventory controls.

---

## 2. Root Cause Analysis (4M Fishbone)

Below is the **4M (Ishikawa) Fishbone Diagram** mapping the systemic causes behind the 15% cost spike:

![4M Fishbone Analysis - Cafe X](4m_fishbone_analysis_cafe_x.png)

### Core Causal Factors Breakdown:

* **MAN (People):**
  * **Eyeball measurements in rushes:** Baristas estimating portions during peak hours instead of using standardized tools.
  * **Unclear RACI ownership:** Ambiguity between baristas, shift leads, and Manager Alex on inventory accountability.
  * **No manager variance sign-off:** Discrepancies between ordered and received goods accepted without management approval or audit trail.

* **MACHINE (Tools & Systems):**
  * **Manual Excel vs. POS gap:** Stock levels tracked on fragmented, lagging spreadsheets disjointed from real-time sales.
  * **No quick bar waste checklist:** Lack of a fast, standardized logging system for spilled, modified, or wasted ingredients.
  * **Missing pumps & jiggers:** Absence of portion-control equipment at workstations.

* **METHOD (Process & Controls):**
  * **No 3-Way Matching SOP:** Goods receipt, PO, and supplier invoice are not reconciled before AP approval.
  * **No fixed Reorder Point (ROP):** Reactive, ad-hoc ordering causing stockouts and emergency buying.
  * **Off-book buys & weak SoD:** Staff purchasing supplies directly with petty cash without manager authorization.
  * **No EOD reconciliation:** Daily sales data is not cross-checked against actual inventory depleted.

* **MATERIAL (Inputs & Data):**
  * **Unrecorded delivery shortages:** Accepting supplier deliveries without performing physical counts.
  * **Unlogged modifiers & waste:** Customer customizations (extra milk, syrups, espresso shots) served without POS logging.
  * **BOM & UoM mismatches:** Unit of Measure discrepancies (ordering cases/liters vs. consumption in grams/ml).
  * **Unlogged spoilage (FIFO):** Perishables expiring unnoticed due to lack of first-in, first-out stock rotation.

---

## 3. GAP Analysis Matrix

| Category | As-Is State (Current) | To-Be State (Target) | Identified Gap | Mitigation / Action Item | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Procurement & Receiving** | • Ad-hoc ordering without ROP<br>• Deliveries accepted without physical count<br>• Shortages unrecorded | • Systematic 3-Way Matching in Odoo<br>• Standardized reorder points (ROP)<br>• Mandatory blind counts upon receipt | • No receiving SOP<br>• No PO vs. Packing Slip verification<br>• Missing manager sign-off | • Standardize 3-Way Matching in Odoo<br>• Require Manager Alex sign-off on any quantity variance<br>• Implement ROP alert rules | **HIGH** |
| **Inventory Audits** | • Exhaustive manual Excel counts<br>• Staff overwhelmed; data unverified and delayed | • Risk-based sampling (Pareto 80/20)<br>• ABC-classified inventory cycle counts | • One-size-fits-all approach causing operational fatigue | • Categorize inventory (A: high-value coffee/milk daily; B/C: bulk/packaging weekly/monthly)<br>• Standardize cycle count schedules | **HIGH** |
| **Bar Operations & Waste** | • Eye-estimated dosing during peak hours<br>• Modifiers/waste unlogged<br>• Free customer comps unrecorded | • Standardized portion tools<br>• Real-time digital waste & modifier logging | • Missing portion control tools<br>• Baristas lack a quick, non-disruptive logging mechanism | • Procure calibrated pumps and jiggers<br>• Implement 1-click Reason Code checklists on Odoo POS for modifiers/waste | **HIGH** |
| **Financial & System Controls** | • Off-book petty cash purchases<br>• Disconnected sales & stock Excel sheets<br>• No SoD (Segregation of Duties) | • Strict procurement authorization workflow<br>• Fully integrated Odoo POS & Inventory<br>• Daily EOD reconciliation | • Weak purchasing approval workflow<br>• Lack of audit trail on cash spending | • Prohibit off-book purchases without manager PO authorization<br>• Enforce SoD (Barista requests → Manager Alex approves → Finance reconciles) | **MEDIUM** |

---

## 4. Key Takeaways & Next Steps

* **Immediate Priorities:** Enforce 3-Way Matching on receiving, deploy calibrated portion tools, and introduce 1-click waste checklists for baristas.
* **Transition to Week 3:** Proceed to **As-Is Workflow (Process Mapping)** to trace physical inventory movements, document handoffs, and pinpoint exact system-to-paper breakdowns in the current P2P (Procure-to-Pay) stream.
