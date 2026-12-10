# LiRod SolarPro – Development Build 0.2.0

Phase 4 development build expanding the original PWA foundation into a connected solar installer business platform.

## Included in this build
- Responsive iPhone-first dashboard and original 12 solar tool entry points
- Existing preliminary calculators: solar production, PV panel count, battery sizing, inverter estimate, geometric roof fit, basic DC voltage drop, quotation estimate and ROI
- IndexedDB local database with separate stores for customers, projects, quotes, equipment, suppliers, employees and settings
- Automatic migration of existing `lirodData` localStorage records into the IndexedDB-backed data model
- LocalStorage compatibility backup/fallback
- Customer profiles with type, phone, email, address, notes and lead status
- Projects linked to an existing customer, with site address, system size and project status
- Basic supplier contact directory
- Basic employee/technician directory with role and skills fields
- JSON backup export
- PWA manifest, icons and versioned service-worker cache foundation

## Current database model
- `customers`: customer identity, type, contact details, installation address, notes and status
- `projects`: customer relationship, project name, system size, site address and status
- `quotes`: existing preliminary quote records
- `equipment`: existing equipment records
- `suppliers`: supplier and contact records
- `employees`: employee/technician role and skill records
- `settings`: business defaults including 20% default equipment markup and PHP currency

Each business record receives an ID, creation timestamp and update timestamp. Current data remains on the device/browser; this build does not provide cloud synchronization or multi-user sharing.

## Still outstanding
- Full create/read/update/archive workflows and richer search/filtering across all records
- Quotation line items, branded PDF export, terms, signatures and revision control
- Automatic electrical single-line diagrams and detailed electrical compatibility validation
- 2D/3D roof design and panel placement
- Inventory movements, purchase orders and supplier price comparisons
- Installation work orders, technician assignments, commissioning records and photo attachments
- Financial dashboard with traceable collections, expenses and project profitability
- Live inverter monitoring integrations (must use real supported API/gateway data)
- Maintenance schedules, warranty records and service history
- Authentication, role-based authorization, secure cloud database and synchronization

## Engineering and safety limitations
This is an early development build, not certified engineering software and not a production release. Calculations remain preliminary. The cable calculator is a simplified DC resistive voltage-drop estimate only; it does not size conductor ampacity or protective devices. Roof fit is geometric only and is not a structural assessment. Final designs require verification against manufacturer datasheets, applicable Philippine requirements and review by a qualified professional.

## Run locally
Serve this folder over localhost or HTTPS. Service workers generally do not work from `file://` URLs.

## Install on iPhone
1. Deploy the folder to an HTTPS host.
2. Open the site in Safari on iPhone.
3. Tap Share → Add to Home Screen.
4. Tap Add.

## Project authorization status
Phase 4 development is authorized and active. Phase 5 formal QA/testing and Phase 6 deployment have not been authorized or completed.
