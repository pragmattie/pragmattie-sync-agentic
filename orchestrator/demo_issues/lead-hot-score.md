# Leads list: hot leads stand out by their score

## Goal

On the Leads page, every lead's score bar is the same color, so a rep scanning the list can't see at a glance which leads are hot. Make high scores stand out.

## Spec

In apps/crm-web/src/views/LeadsView.vue, the Score column:

- A lead whose score is 80 or more is "hot": its score bar uses the theme's "accent" color (the PragMattie gold, #E8B35A) instead of "secondary", and its number is bold.
- A lead below 80 looks exactly as today.
- The score cell gets data-test="lead-score", and a hot lead's cell also gets the class "lead-score--hot", so it can be tested.
- The threshold 80 is one named constant in the file (for example HOT_SCORE = 80).
- Nothing else on the page changes: sorting by score, filters and the other columns stay as they are.

## Acceptance criteria

- A lead with score 80 and a lead with score 95 are shown as hot.
- A lead with score 79 is shown as today, not hot.
- src/tests/LeadsView.spec.js covers the three cases.
- npm test and npm run build pass in apps/crm-web.

## Not in scope

How scores are calculated, other pages, and the API.

## Part

PragMattie Sync CRM
