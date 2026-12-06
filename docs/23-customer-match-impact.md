# Artefact 023 · Change Impact Assessment for Mandatory Customer Matching

Northstar’s sales manager wanted reliable customer histories. She proposed requiring a Customer on every new enquiry. I assessed how that rule would affect intake and follow-up, then verified a different way for the manager to find enquiries awaiting a match.

## Why a required field could make the history less reliable

ENQ-0014 concerned Maya’s two-desk quote. Sales had enough information to record the request, but two Contacts matched her details. A required Customer lookup would force the intake user to wait for more evidence or select a candidate to complete the save. Waiting would keep a real quote request out of Meera’s workload report. Guessing could put it into the wrong Contact’s history. A populated field alone would give Meera little assurance about the quality of the match.

## Impact across the enquiry process

| Area | Evidence from the development org | Expected impact of requiring Customer at creation |
| --- | --- | --- |
| Website intake | The working form submits a name, email and quote request. Its payload has no Contact ID. | The same request would fail to create an enquiry if the requirement applied to API inserts. The customer would receive no successful receipt. |
| Legacy migration | All three Session 19 rows were inserted with the Customer lookup blank. | With the same data and mapping, zero of the three rows would meet the proposed requirement. This is a prediction from the original batch. |
| Sales follow-up | Asha’s ten-desk enquiry, ENQ-0015, was Contacted while its Customer field remained blank. | A rep could have spoken to a customer about a quote before establishing which Contact should hold it. The process needs to record both facts accurately. |
| Management reporting | Meera’s workload report showed 14 active enquiries. Its detail for Priya’s New enquiries displayed the enquiry number only. | Missing intake records would understate workload. The current report also gives Meera no direct way to identify blank Customer lookups. |

## Options and decision

Making Customer mandatory would guarantee a value on every successful insert, at the cost of blocking unresolved requests. Keeping the field optional on its own would preserve intake, but Meera would still have to open individual enquiries to discover missing links. I recommended a third option: keep Customer optional at capture and give the manager a filtered list of active enquiries awaiting a match.

Sales records each distinct request as it arrives. If the evidence identifies one Contact, the rep can link it. Otherwise the rep keeps the lookup blank, obtains a distinguishing detail tied to that quote and records the follow-up. A rep who has spoken to the customer can record Contacted while the match is open. Meera can review assigned exceptions and allocate those that still lack a representative.

## What Meera could see after the change

In the approved list view, Open Enquiries Awaiting Customer Match, the filters combined a blank Customer with an active status of New, Contacted or In Progress. The view displayed enquiry number, status, assigned representative and Customer. On 6 December 2026 it showed 11 enquiries in Meera’s session. Eight had a named representative. Three still needed assignment. Those 11 were a subset of the 14 active enquiries in the workload report.

ENQ-0014 appeared as New, with Priya assigned and Customer blank. ENQ-0015 appeared as Contacted, with Asha assigned and Customer blank. Meera could identify the next person to act in either case. ENQ-0004 showed why the unassigned records also mattered: it was already In Progress and had neither a representative nor a Customer link.

## Acceptance boundary

The inclusion check passed in Meera’s account. Once Sales verifies a Contact and links it, an otherwise active enquiry is expected to leave the matching list while remaining in the workload report. That removal was outside the executed check. The predicted website and import failures were assessed from existing evidence; the mandatory rule was never activated for this exercise.
