# LiRod SolarPro – Development Build 0.3.0

Phase 4 / Milestone 2 development build. Built incrementally on the 0.2.0 PWA and IndexedDB foundation.

## Milestone 2 additions
- Customer directory search across name, phone, email, address and notes
- Customer lifecycle stages: Lead, Prospect, Quoted, Approved, Active and Completed
- Customer-linked quotation builder with optional related project
- Multiple quotation lines with Equipment, Labor, Transportation, Service and Other categories
- Equipment markup is applied only to equipment line totals; default remains editable (20%)
- Separate discount, quotation date, validity period, payment terms and scope / inclusion / exclusion notes
- Sequential quotation reference numbers and saved quotation history
- Quotation preview and browser Print → Save as PDF workflow
- Branded print layout using LiRod Solar Power identity, PHP totals and customer acceptance fields

## Preserved from Build 0.2.0
- iPhone-first PWA foundation, offline-first layout and service worker
- IndexedDB stores for customers, projects, quotations, equipment, suppliers, employees and settings
- Customer-linked projects, equipment/supplier/team records and preliminary solar calculators
- Local JSON backup export and localStorage compatibility fallback

## How to use the new quotation workflow
1. Open Customer Management and add a customer.
2. Optionally create a project and link it to that customer.
3. Open Quotation Generator.
4. Select the customer and optional project.
5. Add quotation lines. Choose Equipment for equipment subject to markup; choose Labor, Transportation or Service for non-equipment lines.
6. Review discount, validity, payment terms and scope notes.
7. Select Save quotation to keep it in local history, or Preview / Print to open a printable draft.
8. In the print window choose Print and select Save as PDF where supported.

## Important notes
- Tax is not automatically calculated or included. Confirm the applicable tax treatment before issuing a customer quotation.
- The quote is a business estimate and does not validate engineering compatibility or replace an approved system design.
- Customer and quotation records are stored locally on this device/browser. Export backups regularly. No cloud sync or multi-user access is included.
- This build has not undergone formal Phase 5 QA and is not a production release.

## Engineering limitations
Existing solar calculators remain preliminary. The simplified DC voltage-drop calculator does not size conductor ampacity or protective devices. Roof fit is geometric only, not a structural assessment. Final designs require manufacturer datasheet checks, applicable Philippine requirements and review by a qualified professional.

## Install / update
Deploy the extracted `lirod_solarpro` folder to an HTTPS host. For an existing installation, replace the old app files with this build and reload the app; the IndexedDB database name and stores are retained so existing records should remain available. Back up records before updating.

## Authorization
Phase 4 development remains authorized and active. Phase 5 formal QA/testing and Phase 6 deployment are not authorized or completed.
