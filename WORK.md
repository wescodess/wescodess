# Frontend work in aviation, banking and lending

## CharterXE · From a flight request to a quote

A traveller wants to book a trip with several stops. The operations team needs to check aircraft availability, prepare an offer and send it back for review. Both people are looking at the same trip, but each needs different information to take the next step.

I led the team building the customer application and the operations console, and owned the Nuxt frontend from setup through production changes.

- **For travellers**, I worked on one-way, round-trip and multi-leg requests, aircraft selection, quote review, acceptance and payment.
- **For operators**, I worked on the tools for managing aircraft inventory, customer requests and offers.

One of the biggest opportunities was the handoff between the two applications. I redesigned the booking and quote-request workflows and automated parts of request handling to reduce the time it took to process a trip.

Requesting a flight, receiving a quote and accepting it are three distinct events. A traveller should always be able to tell which has happened and who needs to act next.

## Blackcopper · Reusing components across banking flows

Transfers, savings, loans and bill payments all ask a customer to enter financial information and review a decision. A familiar set of controls helps people move between those tasks, but the details of each transaction still matter.

I led frontend delivery for Blackcopper’s banking application and public site. Across Nuxt 2 and Nuxt 3, I built a library of reusable Vue components with TypeScript and introduced Storybook to document them for the team. I also worked on the authentication flow and integrated the banking interface with a separately maintained API.

For example, a shared field can control how a hint or error appears. The banking flow should decide which values are valid and when a transfer can proceed. That separation keeps the same field useful across products with different rules.

## WACS · Onboarding people with different responsibilities

A federal employee applying for credit, a lender reviewing a request and a payroll administrator checking a batch of deductions have different jobs. Each needs to see the information and actions relevant to their role.

I was a primary contributor to the Vue web application at Parkway. I reworked onboarding and data migration for banks and government employees. The wider product included loan requests, approvals, payroll-deduction checks and reporting. I also worked on automated testing with Jest and Vue Test Utils at Parkway.

For this kind of workflow, one useful test is to ask what happens when a person returns to a partially completed task. Can they tell what was saved, what needs correction and what another person must review?

## Related public code

For a separate example of these interface decisions, see how [Relay UI](https://github.com/wescodess/relay-ui) [distinguishes saving, saved and offline states](https://github.com/wescodess/relay-ui/blob/main/docs/design/system/build-check/client-save-state.png) and [tests moving focus to a field that needs correction](https://github.com/wescodess/relay-ui/blob/main/tests/components/relay/ErrorSummary.spec.ts#L57-L63).

[Project gallery](https://www.wesleyukadike.dev/projects) · [Back to my profile](https://github.com/wescodess)
