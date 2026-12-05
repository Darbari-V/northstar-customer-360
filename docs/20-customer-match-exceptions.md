# Artefact 020 · Customer-Match Exceptions and Enquiry Ownership

Two desk quotes arrived under the same name and email. In this Salesforce Developer Edition exercise, Sales kept each quote open, assigned a representative to follow up and tested how the manager could hand over an enquiry.

## Two quotes awaiting a customer match

ENQ-0014 covered two desks. Its enquiry status was New and Priya owned the follow-up task, “Confirm the customer for Maya’s two-desk quote.” ENQ-0015 covered ten desks. Its enquiry status was Contacted and Asha owned the follow-up. Both Customer lookups were blank. Reaching a customer about a quote and confirming which Contact to link are separate decisions.

## What would close each exception?

Each rep needs a reference or other detail tied to her quote that distinguishes the candidate Contacts. If a call goes unanswered, record the attempt and schedule the next contact. Meera reviews the evidence. Once there is a unique match, save the Contact on that enquiry, reopen the record, verify the Contact ID and record the date and source in the register. Both exceptions were open at closeout.

## Why assignment needed an ownership change

Asha initially received “Page not found” on an enquiry that named her as the representative. The lookup identified the person responsible, while the record owner was Varun. Manual sharing restored access to the individual record. For routine intake, an owner-based sharing rule gave the manager access to intake-owned enquiries. A before-save flow set the owner to the selected representative when a rep was assigned.

## What the live test proved

Meera opened ENQ-0013, the unassigned four-chair enquiry, and assigned it to Asha. Asha became its owner and opened it without a new manual share. Meera retained access after the handover. The live test covered initial assignment. Rep-to-rep reassignment and the former rep’s access after a transfer were outside its scope.

[Download the exception register](20-exception-register.csv)
