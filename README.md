# LiRod SolarPro – Development Build 0.1.0

A first functional PWA foundation for the LiRod SolarPro project.

## Included
- Responsive dashboard with 12 module entry points
- Working preliminary calculators: solar production, PV panel count, battery sizing, inverter estimate, roof fit, basic DC voltage drop, quotation estimate and ROI
- Local project, customer and equipment records using browser localStorage
- JSON backup export
- PWA manifest and service worker for offline app shell caching
- Installer checklist and PV learning topics

## Important limitations
This is an early development build, not a certified engineering tool or production release.
- Calculations are preliminary estimates and need engineering validation.
- Cable calculator is a simplified DC resistive voltage-drop estimate only; it does not size conductor ampacity or protective devices.
- Roof layout is a simple geometric fit estimate, not a structural or code-compliant roof design.
- Equipment compatibility checks, string design, full electrical diagrams, cloud sync, user authentication, robust database, PDF quotation export and advanced project workflows are not yet implemented.
- LocalStorage data can be lost if browser/site data is cleared. Export backups regularly.
- Formal Phase 5 QA and deployment have not been authorized or completed.

## Run locally
Serve this folder over localhost or HTTPS. Service workers generally do not work from file:// URLs.

## Install on iPhone
1. Deploy the folder to an HTTPS host.
2. Open the site in Safari on iPhone.
3. Tap Share > Add to Home Screen.
4. Tap Add.

## Project status
Phase 4 development authorized. Do not treat this build as tested or deployed.
