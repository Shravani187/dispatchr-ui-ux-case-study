# Dispatchr — scheduling & dispatch for small field-service teams

**Personal, AI-assisted UI/UX concept project · 2026**
Role: Designer — AI-assisted concept · Platforms: Web dashboard + iOS/Android app · Tools: Figma (Variables, Auto Layout, components, prototyping), AI assistants

> **Transparency:** Dispatchr is self-initiated, not a client project. No real users were interviewed and nothing was shipped or measured. Research is simulated — desk research and assumptions — and is labelled that way throughout.

---

## 1. Overview
Small HVAC, plumbing and electrical businesses (5–50 technicians) often coordinate work through phone calls, chat and whiteboards. Dispatchr explores a two-sided product:
- a **web dashboard** where a dispatcher plans and re-plans the day on a drag-and-drop timeline, and
- a **mobile app** where a technician receives the job, completes it on-site and captures the customer's sign-off.

**What I produced:** 6 high-fidelity screens (2 web, 4 mobile) · 9 components with variants and properties plus 20 icons · 66 variables (primitive, semantic colour, spacing, radius) · 2 clickable prototype flows · a case-study board with problem framing, proto-personas, journey and information architecture.

## 2. Problem framing (assumed)
- Dispatchers juggle several tools to assign and move jobs.
- Technicians arrive without job history or access notes.
- Paper sign-off delays invoicing.

**Design goals:** make re-planning a drag rather than a phone call; put everything a technician needs on one screen; close the job — checklist, photos, signature, invoice — on-site.

**How success could be measured (proposed, not measured):** time to schedule or move a job; share of jobs invoiced the same day; task success in a moderated usability test.

## 3. Simulated research — hypotheses, not findings
Methods: AI-assisted desk research on field-service workflows · competitor teardowns from public product pages · two assumption-based proto-personas · journey hypotheses across five stages.

| Hypothesis | Design response |
|---|---|
| Re-planning (sick calls, overruns) takes more dispatcher time than first-pass scheduling | Drag-to-reassign with a live drive-time / overlap hint; unassigned queue beside the timeline |
| Technicians use the app one-handed, outdoors, often wearing gloves | 48px+ tap targets, 52px primary buttons, bottom-anchored actions, high-contrast type |
| Poor signal in basements and attics causes lost photos and notes | Offline banner, visibly "Queued" photos, notes saved on device |

**Next step to validate:** 5–6 moderated interviews (3 dispatchers, 3 technicians) and a task-based usability test of the prototype.

## 4. Proto-personas (fictional, assumption-based)
- **Dana — Dispatcher.** Plans 30+ jobs a day. Wants to see every technician's day at a glance and re-assign in seconds. Frustrated by double bookings and chasing paperwork.
- **Jamal — Technician.** ~6 jobs a day, phone in one hand. Wants to know the job before arriving and finish paperwork on-site. Frustrated by calls to the office, lost uploads and tiny buttons.

## 5. Journey (hypothesis)
Get assigned → Travel → On site → Complete → Invoice. Each stage pairs an assumed pain (e.g. "photos stay on personal phone") with an opportunity (e.g. "photos attached to the job, queued offline").

## 6. Information architecture
Two roles share one **job** object.
- Dispatcher (web): Dashboard → Schedule (timeline, job drawer, create job) · Jobs · Team (technicians, live map) · Billing.
- Technician (mobile): Today → Jobs (detail, navigate, checklist, photos) · Complete (signature, invoice preview) · Schedule · Profile.

Core flow: dispatcher creates a job → drags it onto a technician → technician opens it → completes checklist and photos → customer signs on the device → invoice is generated.

## 7. Design system
- **Tokens:** primitives aliased into semantic colour roles (backgrounds, text, borders, five job statuses), spacing (2–48) and radius (6, 10, 16, full) as Figma Variables.
- **Type:** Inter, 10 text styles from Display 40/48 to Caption 12/16. Two elevation styles.
- **Components:** Button (4 styles × 2 sizes, label / icon toggle / icon swap), Status Badge (5 states), Avatar, Input (default / focus / error), Nav Item, Tab Bar Item, Checklist Item, Schedule Job Block, Job Card, and 20 icons.
- Every component fill, stroke, padding and radius is bound to a variable.

## 8. Screens
**Dispatcher — Schedule (D1).** Eight technicians on one day timeline, block width = duration, a "now" line, KPI cards, an unassigned queue, and a job mid-drag with a "Fits · 22 min drive · no overlap" hint.
**Dispatcher — Job drawer (D2).** Customer, access notes, assignment, technician photos and an activity log, opened over the schedule.
**Technician — Today (M1).** Progress for the day, a "Next up" card with one primary action, later jobs.
**Technician — Job detail (M2).** Map preview with ETA, customer with one-tap call, access notes callout, sticky Navigate / Start job.
**Technician — On-site checklist (M3).** Offline banner, 5-step checklist, photo tiles with a queued state, technician notes.
**Technician — Invoice & sign-off (M4).** Line items and total, signature pad, customer name, email-receipt option, Complete job.

(All amounts, names and KPI values in the screens are sample data.)

## 9. Interaction & accessibility details
1. Drag with a live answer — drive time and overlap shown before the drop.
2. Width = duration on the timeline; "now" line and time pill.
3. Status never relies on colour alone (colour + dot + label, WCAG 1.4.1).
4. Glove-friendly targets: ≥48px, primary buttons 52px, whole checklist rows tappable.
5. Offline is a state, not an error.
6. Inputs keep visible labels; error state adds text.
7. Sticky primary action in the thumb zone.
8. Tokens everywhere, ready for theming.

## 10. Prototype
- Technician flow: Today → Job detail → Checklist → Sign-off → Today, with back links on each screen.
- Dispatcher flow: tap the "Furnace check · Liu" job on the timeline to open the drawer; close or tap the scrim to return.

## 11. Reflection
**Validate:** interview dispatchers and technicians; usability-test both flows; replace hypotheses with findings.
**Extend:** week view, live map, create-job flow, dark mode, empty and error states.
**What I practised:** two-role information architecture, a variables-first design system, designing for field conditions and accessibility.

**How AI was used:** AI assistants helped with desk research, copy drafts and parts of the Figma build. I directed and reviewed the product decisions, structure and visual direction.
