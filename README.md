# RMIT Vietnam Global Mobility: interactive prototype

A concept website for international staff at RMIT University Vietnam. It explains work permit and TRC renewal and the exit visa / repatriation process, and gives each person a plan with their own dates.

**Open it:** `index.html` in any browser. No build step or server needed.

## What's in the prototype

- **Home:** full-width banner with key visuals, links to the Renewal and Departure guides, and the no-travel rule.
- **Personal plan:** a short set of questions builds a step-by-step timeline with dates, documents and the no-travel window.
- **My account hub:** My plan, Documents (a checklist staff tick when each document is ready), Updates (reminders), Settings.
- **Documents:** work permit and TRC documents are listed separately. Nothing is uploaded.
- **Calendar:** a one-hour reminder (08:30 Vietnam time) for three steps: the Global Mobility email, sending work permit documents and sending TRC documents. Dates are shown as "By", the latest day to finish each step.
- **Ask Global Mobility:** a chat panel that answers from the FAQ (no AI), with a link to email Global Mobility.

## Prototype notes

- All timings are **sample values** until Global Mobility confirms the real ones.
- Plans and ticks are kept **in the browser only**. Nothing is sent anywhere.
- Work permit and TRC document lists follow Global Mobility's clarification (Dec 2026). Still to fill in: the departure list (`LEAVE_DOCS`), the lead times (`LEAD`), the policy links (`POLICY_URL`, `FAQ_PDF_URL`) and the team email (`GM_EMAIL`), all in `index.html`.
- Document icons in `img/icons/` are by the team's 2D artist. Contact details, the RMIT logo and the Museo font are placeholders.
- There is no sign-in and no document upload, by Global Mobility's request.
