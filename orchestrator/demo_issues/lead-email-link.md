# Leads list: a lead's email can be clicked to write to them

## Goal

On the Leads page, each lead's email is plain grey text under the company name, so a rep has to copy it into their mail program to write to the lead. Make it a link that opens a new email, as the account page already does for contacts.

## Spec

In apps/crm-web/src/views/LeadsView.vue, the Company column:

- The email under the company name becomes a link whose address is "mailto:" followed by the email, with the email as its text, and data-test="lead-email".
- It keeps the same small grey style (text-caption, grey) as today, and is underlined only on hover.
- A lead without an email shows nothing there, as today.
- Nothing else on the page changes: the company name, the other columns, filters and actions stay as they are.

## Acceptance criteria

- A lead with email "dana.kim@northwind.example" shows a link with that text and address "mailto:dana.kim@northwind.example".
- A lead without an email shows no lead-email element.
- src/tests/LeadsView.spec.js covers both cases.
- npm test and npm run build pass in apps/crm-web.

## Not in scope

Other pages, the API, and how emails are stored or checked.

## Part

PragMattie Sync CRM
