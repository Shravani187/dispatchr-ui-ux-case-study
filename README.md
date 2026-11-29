# Dispatchr — Field Service Scheduling SaaS & Technician App

![Dispatchr cover](assets/cover-1280x640.png)

**A personal, AI-assisted UI/UX concept project** for small field-service teams (HVAC, plumbing, electrical): a drag-and-drop dispatcher dashboard plus a glove-friendly technician mobile app.

> **Transparency:** this repository documents a design concept, not production software. Research is simulated (desk research and assumptions). There are no real users, clients or performance metrics. All names, amounts and figures in the screens are sample data.

[**Figma file**](https://www.figma.com/design/Bk55f4Hhj2ksvFTMEBZevJ) · [**Prototype — technician**](https://www.figma.com/proto/Bk55f4Hhj2ksvFTMEBZevJ?node-id=14-242&starting-point-node-id=14%3A242) · [**Prototype — dispatcher**](https://www.figma.com/proto/Bk55f4Hhj2ksvFTMEBZevJ?node-id=6-2&starting-point-node-id=6%3A2) · [**Full case study**](CASE-STUDY.md)

---

## At a glance
| | |
|---|---|
| Role | Designer — AI-assisted concept |
| Platforms | Web dashboard · iOS/Android |
| Tools | Figma — Variables, Auto Layout, components, prototyping · AI assistants |
| Output | 6 high-fidelity screens · 9 components + 20 icons · 66 variables · 2 prototype flows |

## The problem (assumed)
Dispatchers re-plan the day across calls, chat and spreadsheets; technicians arrive without context and finish jobs on paper, which delays invoicing.

## The concept
**Dispatcher (web)** — a day timeline for 8 technicians where block width equals job duration. A live hint shows drive time and overlaps while a job is dragged. A detail drawer opens over the schedule.

![Dispatcher schedule](assets/02-dashboard-schedule.png)

**Technician (mobile)** — Today → Job detail → On-site checklist → Invoice & sign-off. It uses 48px+ targets, sticky primary actions, an offline banner and queued photos.

![Technician app](assets/04-mobile-flow.png)

## Design system
Primitive colours aliased into semantic roles; spacing and radius tokens; 10 Inter text styles; variant-based components with text, boolean and instance-swap properties. Every fill, stroke, padding and radius is bound to a variable.

![Design system](assets/05-design-system.png)

## Simulated research → design decisions
| Hypothesis | Design response |
|---|---|
| Re-planning takes more time than first-pass scheduling | Drag-to-reassign with a drive-time / overlap hint; unassigned queue |
| Technicians work one-handed, outdoors, gloved | 48px+ targets, 52px buttons, bottom-anchored actions |
| Signal drops in basements and attics | Offline banner, "Queued" photos, notes saved on device |

Next step: validate with 5–6 real users and a usability test of the prototype.

## Accessibility notes
- Status uses colour **and** a text label (WCAG 1.4.1)
- Mobile tap targets ≥ 48px; desktop icon targets ≥ 24px (WCAG 2.5.8)
- Inputs keep visible labels; error states include text

## Repository contents
```
README.md          ← this file
CASE-STUDY.md      ← long-form case study
assets/            ← cover, screens, mockups, design-system board
```

## How AI was used
AI assistants helped with desk research, copy drafts and parts of the Figma build. Product direction, decisions and final review are mine.

## License
Design and images © Shravani Kadam, shared for portfolio viewing. Ask before reuse.
