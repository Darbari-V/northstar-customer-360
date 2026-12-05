# Artefact 020 · Customer-Match Exceptions and Enquiry Ownership

Two quotes arrived under Maya Shah’s name and email. Sales needed to follow up on each quote while it established which customer record belonged to it. In our Salesforce Developer Edition exercise, that raised a second question. How could a representative follow up if she could see her name on the assignment only when the administrator opened the record for her?

## Why one legacy reference became two enquiries

The migration worksheet carried one original reference for two requests. Maya wanted a separate quote for two desks and another for ten desks. Combining them would have given Sales one status and one representative for two conversations at different stages. I kept a separate enquiry number for each quote so the team could make and verify decisions independently.

| Enquiry | Sales position at closeout | Customer-match decision |
| --- | --- | --- |
| ENQ-0014 · Two desks | New. Priya owned the task “Confirm the customer for Maya’s two-desk quote.” | Customer blank. Priya needed to obtain evidence tied to the two-desk request. |
| ENQ-0015 · Ten desks | Contacted. Priya had called about this quote and Meera confirmed Asha would handle the follow-up. | Customer blank. Asha needed to establish which Contact belonged to the ten-desk request. |

“Contacted” answered a narrow question about the ten-desk quote: had Sales spoken to the customer? The Customer field answered a different question: which Salesforce Contact should carry this enquiry in its history? Two candidate Contacts matched the name and email. Selecting either one on those details alone could put a quote in the wrong customer history.

## What evidence would let Sales close a match?

I worked through the follow-up with the rep responsible for each quote. If Priya called and received no answer, she would record the date and outcome and schedule a callback. That would give Meera a next action to review while preserving the enquiry’s New status. A company name could help narrow the search. If both candidates shared it, Sales would still need a distinguishing detail, such as a customer reference that could be checked against the original request.

For closure, Meera would review the evidence for that specific quote. The rep could then select the uniquely identified Contact, save the enquiry, reopen it and verify the Contact ID. The register would capture the evidence source, verification date and ID. Both exceptions remained open at closeout. The exercise established how Sales would resolve them.

## Why Asha saw “Page not found”

ENQ-0015 named Asha as Assigned Sales Representative, but Varun still owned the record. Asha received “Page not found” when she opened it through her own login. Sharing that enquiry with her let her open it and check the fields. This echoed an earlier finding: Priya had retained access to an enquiry after her assignment was cleared, until the manual share was removed. Across the two checks, changing the representative and changing who could open the record were independent actions.

[Read the original representative-access tests in Artefact 017](17-sales-enquiry-access.md)

## Designing the manager’s handover

A manual share solved Asha’s immediate problem. Using one for every routine handover would leave the manager or administrator with a second action to remember after choosing a rep. I treated intake access and the handover as two requirements. Meera needed access while an enquiry was waiting for assignment. The selected rep needed access as soon as Meera saved the assignment.

For intake, an owner-based sharing rule gave the Sales Manager role read/write access to enquiries owned by the intake group’s users. For the handover, a before-save flow copied the selected representative’s user ID into the enquiry’s Owner field. The sales reps sat below Meera in the role hierarchy. I checked the result from both users’ accounts because an administrator could already open the record at either stage.

## Acceptance evidence from the four-chair enquiry

| Expected behaviour | What I checked | Observed result |
| --- | --- | --- |
| Meera can pick up an unassigned enquiry. | Opened ENQ-0013, the four-chair enquiry, as Meera. | Meera could open it and select Asha. |
| Saving the assignment gives Asha ownership and access. | Saved as Meera, then opened ENQ-0013 as Asha and checked both fields. | Owner and Assigned Sales Representative both showed Asha. She could open the enquiry without a new manual share. |
| The manager can still supervise the enquiry after handover. | Checked ENQ-0013 again as Meera. | Meera retained access. |

This test established the initial handover on ENQ-0013. Transferring an already assigned enquiry to another rep, and checking the former rep’s access afterwards, fell outside this test. The customer links on the two desk enquiries remained separate follow-up decisions.

[Download the exception register](20-exception-register.csv)
