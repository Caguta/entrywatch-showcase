# EntryWatch

**Offline-first confined space management for industrial professionals.**

[Product website](https://entrywatch.app) · [Developer profile](https://github.com/Caguta)

**Release status:** An early version is available on [Google Play](https://play.google.com/store/apps/details?id=com.brope.entrywatch); development continues.

## The problem

Confined space entry controllers (Topmen) need to maintain accurate personnel records, atmospheric monitoring logs and safety documentation, often in locations with little or no connectivity. Paper-based workflows can make record keeping and shift handovers cumbersome.

EntryWatch is designed to bring these workflows together in a mobile application that supports the entry controller in the field.

## Product capabilities

- Pre-entry safety checklists and permit-to-work capture
- Live personnel entry and exit tracking
- Atmospheric monitoring records and gas trend reporting
- Periodic safety reminders and escalation workflows
- Emergency lockdown workflow
- Breathing apparatus entry timing
- PDF shift reports and local backup and restore

## Engineering approach

| Area | Technology |
| --- | --- |
| Mobile | Flutter and Dart |
| State management | Riverpod |
| Local persistence | Drift and SQLite |
| Navigation | GoRouter |
| Reporting | PDF generation and sharing |
| Development | Automated testing and AI-assisted engineering workflows |

Core shift workflows are designed to operate offline. Network connectivity may be needed for optional services such as subscription validation and external sharing.

The application uses a feature-first architecture to separate operational workflows and support maintainability.

## Safety-conscious design

EntryWatch assists the entry controller; it does not replace competent personnel, approved procedures, risk assessments, permits, gas detection equipment or emergency arrangements.

UK confined space regulations, ACOP L101 and EH40 inform the product's design context. This does not constitute regulatory certification or a guarantee of safe entry.

## Product screenshots

Visit [entrywatch.app](https://entrywatch.app) for product information. Additional demonstration material will be added to this showcase when available.

## About the builder

Developed by Brope Access Solutions Ltd, combining mechanical engineering, rope access supervision and confined space experience with modern software development.

[brope.co.uk](https://brope.co.uk)

---

This repository is a public product and engineering showcase. The application source code is maintained privately.
