# GMAD Portal: Data Layer Specification

**New York Life Group Membership (GMAD) · Version 1.0 · Draft for review on 2026-10-13**

This specification describes what the new GMAD association portal records about visits and
applications, so that the analytics reports keep working when the portal moves to the new design.
It is written for two readers:

- **Business owners and leadership**, who approve what is measured and why. Start with this page,
  then [How it works](how-it-works.md), [Privacy](privacy.md) and the
  [decisions we need from you](open-questions.md).
- **Developers**, who build it. Read [How it works](how-it-works.md), then the
  [eleven event pages](#the-eleven-events) and the [reference pages](#reference).

## In one minute

- **The new portal has no analytics yet.** It is one design, reskinned for each association.
- **The site will describe what happens in a small set of messages, called events.** For example:
  "a page was viewed", "a quote returned two products", "the application was submitted". The
  messages go into a shared list on the page called the **data layer** (`window.appEventData`).
- **Adobe Launch, the tag manager, reads those events** and sends them to Adobe Analytics. The site
  never talks to Adobe directly, so the tracking setup can change without changing the site.
- **Nine events cover the whole portal.** Each has its own page with examples.
- **Nothing a person types is ever recorded**: no names, dates of birth, ZIP codes, health answers
  or payment details. Only the names of fields that were completed, never what was entered. See
  [Privacy](privacy.md).

## What it covers

The scope is the data behind **two Adobe Analytics reports**: the **MOAA Monthly Workspace** and the
**Portal Analytics Executive Report | 2026**. Those two reports use **41 distinct components**
(metrics, dimensions and segments). [Reports](reference/reports.md) lists each one and what feeds it.

Two kinds of items appear in the pages that follow:
- **Needed for your reports**: an item that feeds one of the 41 components.
- **Recommended**: an item beyond the two reports that we suggest for a fuller picture. Each is
  labelled, and you decide whether it is built.

This scope covers the two reports, not every question the business may want to ask later.

## How it works, in one picture

```mermaid
flowchart LR
  A["Visitor uses<br/>the portal"] --> B["The site adds an event<br/>to the data layer"]
  B --> C["Adobe Launch reads it<br/>and applies the rules"]
  C --> D["Adobe Analytics<br/>stores it"]
  D --> E["Your reports"]
```

Every page view, including each step of the single-page application, follows the same sequence.
[How it works](how-it-works.md) shows it, along with which event fires where.

## The eleven events

| Event | What it records | Page |
|---|---|---|
| **Page Load Started** | A page view begins: which page, which association, which campaign | [events/page-load-started.md](events/page-load-started.md) |
| **User Detected** | Whether the visitor is a consumer or an advisor, and whether their identity was checked | [events/user-detected.md](events/user-detected.md) |
| **Page Load Completed** | The page view is complete and can be sent | [events/page-load-completed.md](events/page-load-completed.md) |
| **Click Interaction** | A click on a tracked link or button: contact, download, print, a window opening or closing, and the element clicked | [events/click-interaction.md](events/click-interaction.md) |
| **Form Viewed** | An engagement form your portal builds is shown | [events/form-viewed.md](events/form-viewed.md) |
| **Form Started** | The visitor's first input on an engagement form | [events/form-started.md](events/form-started.md) |
| **Form Completed** | An engagement form is sent and accepted, with whether the visitor changed anything | [events/form-completed.md](events/form-completed.md) |
| **Login Activity** | An identity check: the advisor login and the consumer's resume code. Started, succeeded, failed, logged out. Your login success count | [events/login-activity.md](events/login-activity.md) |
| **Application Started** | The application begins: the first input on the Membership form. Once per application | [events/application-started.md](events/application-started.md) |
| **Application Activity** | Progress through the quote and the application: quotes, products committed to the cart, each step, and blocked attempts | [events/application-activity.md](events/application-activity.md) |
| **Application Completed** | The application is submitted: the receipt, with the submitted products. Once per receipt number | [events/application-completed.md](events/application-completed.md) |

## Reference

| Page | What it holds |
|---|---|
| [How it works](how-it-works.md) | The data layer in plain words, the page view sequence, which event fires where |
| [The application journey](application-journey.md) | Every step of the application, and the knockout, resume and advisor paths |
| [Products](reference/products.md) | How the products a visitor sees and chooses are described |
| [Global context and metrics](reference/global-context.md) | The details attached to every hit, and the Adobe metric each event sets |
| [Page taxonomy](reference/page-taxonomy.md) | How every page is named, and the names you use today next to the recommended ones |
| [Click elements](reference/click-elements.md) | Which links and buttons are worth tracking, and how to name them |
| [Reports](reference/reports.md) | The 41 report components and what feeds each one |
| [Privacy](privacy.md) | What is never recorded, and how the design keeps it that way |
| [Checking a build](checking-a-build.md) | How to test the build before it goes live |
| [Decisions we need](open-questions.md) | Questions only New York Life can answer, with owners |

## Status and next steps

| Date | What |
|---|---|
| 2026-10-09 | Knowledge transfer session: the data layer and the tag manager |
| 2026-10-13 | First specification review |
| 2026-10-15 and 2026-10-23 | Developer office hours |
| October to December 2026 | Portal build |

**Nothing is built yet.** Items marked **Proposed** are our recommendation and need your approval.
Items that wait on an answer from New York Life link to [Decisions we need](open-questions.md).
They are written into the specification as proposed, so the build is not held up while you decide.

## How changes are made

- **Version 1.x** adds optional details and never breaks what is already built.
- **Version 2.0** would rename or remove an event or a property the reports depend on.
- Every change is dated in the [change log](#change-log) and reviewed before it ships.

## Change log

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-10-13 | First version, for review |
| 1.0 | 2026-11-19 | After the 2026-11-19 status meeting: the dividend notice is on Review only and not tracked in the first release (a future enhancement); Login Activity for advisors only when opening a saved application (decision 3); Advisor Confirmation timing (decision 7); reminder email question (decision 32); the advisor entry page is named `advisor\|advisor-entry`, not a login ([page taxonomy](reference/page-taxonomy.md)) |
| 1.0 | 2026-12-07 | Answers to the questions in the 2026-12-03 delivery note (proposed): Advisor Confirmation once per application, not on every view (decision 7); product `category` holds your category code (`LI`, `AD`, `DI`, `OO`, `HI`); `quickDecisionEligible` may be `null` when your catalog does not hold it, and then Adobe Launch leaves its products slot empty |
