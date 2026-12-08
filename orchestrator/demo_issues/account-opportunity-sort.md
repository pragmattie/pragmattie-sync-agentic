# Account page: the Opportunities table can be sorted by amount and close date

## Goal

On an account's page, the Opportunities table can't be sorted, so a rep looking for the biggest deal or the next one to close has to scan every row. Let them sort by amount and by close date.

## Spec

In apps/crm-web/src/views/AccountDetailView.vue, the Opportunities table:

- The Amount and Close date columns become sortable by clicking their headers (ascending, then descending, then back to the original order), as Vuetify's table does.
- Amount sorts by its numeric value, not as text: the API sends amounts as strings such as "125000.00", so give the column a sort function that compares them as numbers (for example "9000.00" comes before "125000.00").
- Close date sorts by date ("2026-03-01" before "2026-11-15").
- Before any header is clicked, the rows keep today's order.
- Name, Stage and Owner stay unsortable. Nothing else on the page changes.

## Acceptance criteria

- Sorting by Amount ascending puts an opportunity of "9000.00" before one of "125000.00".
- Sorting by Close date ascending puts "2026-03-01" before "2026-11-15".
- With no sort chosen, the rows are in the order the API returned them.
- src/tests/AccountDetailView.spec.js covers the three cases.
- npm test and npm run build pass in apps/crm-web.

## Not in scope

The Pipeline page, the API's order, and the other cards on the account page.

## Part

PragMattie Sync CRM
