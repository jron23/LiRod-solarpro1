# LiRod SolarPro – Development Build 0.5.0

Phase 4 development build containing Milestones 1–3. This is an incremental update of the existing HTML/CSS/JavaScript offline-first PWA.

## Included milestones

### Milestone 1 – Core business database
- IndexedDB database `LiRodSolarProDB` with customers, projects, quotations, equipment, suppliers, employees, settings and engineering design records.
- Customer-linked project records, supplier directory, employee/technician directory and equipment catalog.
- Local JSON backup export; localStorage fallback retained.
- Database schema upgraded to version 2 to add engineering design storage while preserving existing stores.

### Milestone 2 – Sales and quotation workflow
- Customer and optional project association.
- Multiple itemized lines: Equipment, Labor, Transportation, Service and Other.
- Editable equipment markup (default 20%) applied only to equipment lines.
- Discount, quotation date, validity, payment terms, scope and exclusions.
- Saved quotation history with generated reference numbers.
- Printable quotation preview; browser Print → Save as PDF.
- Tax is not calculated automatically.

### Milestone 3 – Engineering suite foundation
- PV string screen using module Voc/Vmp/Isc, series/parallel configuration, minimum design temperature, Voc temperature coefficient and inverter voltage/current limits.
- Cold-corrected Voc estimate using 25°C reference and supplied coefficient magnitude.
- Conceptual single-line block diagram showing PV strings, DC protection stage, inverter and AC distribution.
- Roof layout calculator with roof dimensions, setbacks, panel dimensions, spacing and portrait/landscape selection.
- 2D top-view panel grid and isometric-style visual preview.
- Roof design records saved locally in IndexedDB.

## Important engineering limitations
The PV checker is a preliminary screening tool only. It does not fully model module tolerance, bifacial gain, irradiance-dependent current, inverter-specific MPPT channel architecture, battery compatibility, cable ampacity, voltage-drop limits, short-circuit protection, breaker/fuse selection, SPD coordination, grounding/bonding, AC design or Philippine code compliance. The conceptual SLD is not a construction drawing. The roof tool is geometric only and is not a structural, wind-load, attachment or shading assessment. A qualified professional must review and approve all final designs.

## Existing build and data
Update the existing app by backing up records, extracting this folder, and replacing the previous app files on the same HTTPS host. The IndexedDB database name and existing object stores are retained; the schema version is upgraded to 2. Service-worker cache name is bumped to v4.

## Usage
1. Open `index.html` through your HTTPS-hosted PWA.
2. Add customer and project records before preparing a customer quotation.
3. Use Quotation Generator to save and print a preliminary quotation.
4. Use PV String & SLD Designer to screen string voltage/current values against the inverter data you enter.
5. Use Advanced Roof & Panel Designer for a geometric panel arrangement.
6. Export a JSON backup regularly. Records are local to the browser/device; cloud sync and multi-user access are not included.

## Authorization status
Phase 4 Milestones 1–3 development is included in this package. This package has **not** completed formal Phase 5 QA, and Phase 6 deployment is not performed or authorized.


## Build 0.5.0 — Engineering expansion (Milestone 3)
- Added preliminary battery autonomy / nominal capacity estimator.
- Added two-conductor DC cable voltage-drop screening with user-entered verified ampacity and project drop limit.
- Added protection-device datasheet/fault-current record review; it does not select devices.
- Expanded conceptual hybrid-system topology to show battery, DC protection, AC protection, grid input, distribution and grounding/bonding.
- These tools are preliminary screening aids only. They do not replace a complete design, code review, manufacturer instructions, or approval by a qualified electrical professional.
- No formal QA or deployment is included in this build.


## Build 0.6.0 – Phase 4 Milestone 4: Inventory & Procurement

Added an offline-first inventory and procurement module:
- Item catalogue with SKU/model, category, unit, supplier, purchase cost, opening stock, reorder threshold and storage location.
- Stock-in and stock-out movements, with optional project allocation and movement history.
- Purchase orders linked to suppliers and inventory items.
- Explicit receipt confirmation; stock is not increased until a purchase order is marked received.
- Low-stock threshold warnings.
- IndexedDB schema upgraded to version 3; existing database stores are retained and new stores are added.

Operational notes:
- Keep regular JSON backups.
- Verify physical stock and supplier documents before recording receipts.
- Serial/batch fields are notes only in this build; individual serialized asset tracking is not yet enforced.
- This is a development build and has not undergone formal Phase 5 QA.


## Build 0.7.0 – Phase 4 Milestone 5: Installation Operations

Added:
- Project-linked installation work orders with work order numbers, site address, schedule, scope and technician assignments.
- Installation safety checklist with ten pre-start / site safety confirmations.
- Progress updates with status, notes and up to five compressed site photos per update.
- Project status updates when work is marked in progress or completed.
- Commissioning records for inverter identification, PV readings, insulation resistance, grounding/bonding, battery/BMS, AC/protection and functional test notes.
- Customer handover acknowledgement field and outstanding defects / limitations.
- IndexedDB schema upgraded to version 4; new stores: workOrders, installationLogs and commissioningRecords.

Operational limitations:
- Photo attachments are compressed and stored locally; keep regular backups and avoid excessive photo uploads.
- Employee assignments are references to the existing employee directory; role/qualification verification is not automated.
- Customer acceptance is a typed acknowledgement field, not a legally verified electronic signature.
- Commissioning entries are manual records; no electrical test instrument integration or automatic code compliance is provided.
- This build has not undergone formal Phase 5 QA.


## Build 0.8.0 – Phase 4 Milestone 6: After-Sales & Monitoring

Added:
- Manual solar monitoring readings linked to projects: PV energy, total energy, SOC, grid import/export, load, inverter status and source.
- A summary of the latest saved PV energy readings; these are manual entries, not a live API feed.
- Equipment warranty register with project, serial/model, provider, start/end dates and terms.
- Preventive maintenance schedule with due date, assigned technician, frequency and completion notes.
- Customer service request register with category, priority, status, technician assignment and action history fields.
- IndexedDB schema upgraded to version 5; new stores: monitoringReadings, warranties, maintenanceTasks and serviceRequests.

Operational limitations:
- No manufacturer cloud API, inverter gateway, automatic telemetry or push notifications are connected.
- Monitoring readings must be entered from real inverter/meter sources; do not use estimates as actual readings.
- Warranty documents must be retained separately; this module stores descriptive records only.
- Maintenance scheduling is in-app only; no background reminder delivery is implemented.
- This build has not undergone formal Phase 5 QA.


## Build 0.9.0 – Phase 4 Milestone 7: Integration & Handover

Added a Project 360° integration view summarizing records already linked to a selected project:
- Customer, quotations and available quoted totals.
- Engineering design records, purchase orders and project-allocated stock movements.
- Installation work orders, commissioning, handover, monitoring, warranty, maintenance and service records.
- Recent activity timeline from linked records.

Added a customer handover register with project, date, customer / representative, documents delivered, operating and safety instruction notes, outstanding defects / limitations, and typed acknowledgement. Handover records are stored in a new `handovers` IndexedDB object store. Database schema upgraded to version 6 while retaining prior stores.

Limitations:
- Records are included only when their existing project ID matches; the dashboard does not guess or silently create links.
- Quotation amounts are not evidence of collected payments, supplier payments, actual project costs or profit. A cashbook / project cost ledger is not included.
- Engineering records without a project ID do not appear in a project's summary.
- Typed handover acknowledgement is not a verified electronic signature.
- Monitoring remains manual entry only; no manufacturer API, live telemetry, alarms or background notifications are included.
- This build has not undergone formal Phase 5 QA. Phase 6 deployment has not been performed or authorized.


## Build 0.9.1 – Inventory-linked quotation Bill of Materials

- Inventory records now support a brand / manufacturer field.
- Quotation generator includes a BOM selector populated from the inventory catalogue.
- Selecting a material adds it as an equipment quotation line with brand, name, model/SKU, unit, quantity and purchase cost.
- Quotation stores the linked inventory ID and a snapshot of brand, SKU, category, unit and stock at quotation time.
- Printable quotation includes a separate BOM schedule.
- Quantity greater than on-hand stock displays an insufficient-stock warning.
- Adding BOM lines does not reserve or deduct inventory; stock movements remain a separate, explicit action.
- BOM item costs are included in quotation totals and equipment markup.
- Existing inventory records without brand values remain supported.
- Phase 5 regression testing must be repeated for this scope change; Build 0.9.0 QA does not cover this feature.
