# TechLabo

**A field app for lab equipment technicians, built by a technician with Grok.**

> The source code is private and proprietary. This repository is a public showcase of the project.

## About

I repair and maintain laboratory equipment for a living. I'm a field technician, not a professional developer. TechLabo is the desktop app I built to replace the paperwork of my daily job.

## Features

### Field work
- Intervention reports (bons d'intervention)
- French regulatory refrigerant forms (Cerfa 15497)
- JSON-driven maintenance checklists exported to PDF

### Metrology
- Calibration reports following the French standard FD X 15-140 (GUM uncertainty budgets)
- Four-eyes supervision step

### Refrigerant gas tracking
- Refrigerant stock per technician
- Waste tracking slips (BSFF / Trackdéchets)

## Screenshots

| Home | Machines |
| :---: | :---: |
| ![Home screen with pending sync summary](screenshots/01-home.png) | ![Machine registry](screenshots/02-machines.png) |
| Home screen with pending sync summary | Machine registry |

| Phone signatures | Metrology |
| :---: | :---: |
| ![On-site signatures by phone via QR code](screenshots/03-phone-signatures.png) | ![Metrology file (FD X 15-140), supervisor view](screenshots/04-metrology.png) |
| On-site signatures by phone via QR code | Metrology file (FD X 15-140), supervisor view |

| Generated report | Generated report: sensor positions |
| :---: | :---: |
| ![Generated report](screenshots/05-report.png) | ![Generated report: sensor positions](screenshots/06-report-sensors.png) |
| Generated report | Generated report: sensor positions |

## Tech stack

- **Python 3.12**
- **Toga 0.5 / Briefcase**: cross-platform desktop UI and packaging
- **SQLite** with push/pull sync to a shared master database
- **Flask**: small server for on-site QR-code signatures
- **Outlook integration**
- **PDF generation**: reportlab, pdfrw, fpdf2

## How it was built

**March 2026: Grok in chat.** I started with only Grok in a chat window. We discussed the code, I reviewed it and fixed it as we went. That's how the intervention reports and the Cerfa forms were built, in a fairly hands-on way.

**July 2026: VS Code with Grok.** I moved to Visual Studio Code with Grok, which sped things up a lot. My role shifted to tester and architect, guiding how the project was built.

**Now: Grok agents and bots.** I'm learning to work with Grok agents and bots, which recently cleaned up the project's configuration and repository on their own.

## Spin-off: suivi-gaz

[suivi-gaz](https://github.com/gregsmithgws-ygreg/suivi-gaz) is an open-source (MIT) refrigerant gas cylinder tracking app (Flask + SQLite) spun off from TechLabo.

## Roadmap

### PipDad (concept)

The current stack isn't the final destination. My next project, still at the concept stage with no prototype yet, is **PipDad**: an arm-mounted, all-in-one computer for field technicians.

- Built on a **Raspberry Pi**
- A **touchscreen**
- **As many ports as possible**, for maximum hardware compatibility

That's what sets it apart from an iPad or any consumer tablet: it should plug straight into the equipment we service. Once the hardware stack is running, TechLabo will be rewritten to run on it as PipDad's core software.

### TechLabo
- Add tests
- Package Windows releases
- Extend the metrology module

## Links

- GitHub profile: [github.com/gregsmithgws-ygreg](https://github.com/gregsmithgws-ygreg)
- suivi-gaz: [github.com/gregsmithgws-ygreg/suivi-gaz](https://github.com/gregsmithgws-ygreg/suivi-gaz)

---

© 2026 Ygreg. All rights reserved.
