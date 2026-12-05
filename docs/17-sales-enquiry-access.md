# Artefact 017 — Who Can Open and Assign a Sales Enquiry?

Sales needed a manager to assign new enquiries and each representative to see the enquiries allocated to them. I tested both actions with separate non-admin logins in Salesforce Developer Edition.

## Test setup

I used fictional records and three test users. With Public Read/Write internal sharing, Priya could open ENQ-0012 and two unassigned enquiries. After I set the Sales Enquiry default to Private, all three were inaccessible to her, including ENQ-0012. Varun owned that record and Priya was its assigned representative.

## Representative access

A read-only share let Priya open ENQ-0012. ENQ-0011 and ENQ-0001 remained inaccessible. Clearing the Assigned Sales Representative field still left ENQ-0012 readable. Once I removed Priya’s manual share, her access ended.

## Independent check with Asha

Asha could not open ENQ-0012 before assignment or immediately after I assigned it to her. Sharing that record with her as Read Only let her open it. ENQ-0011 remained inaccessible. Priya subsequently tried both record URLs and could open neither.

## Manager assignment

Meera initially saw “Page not found” for ENQ-0011. I gave her the Northstar Sales Manager permission set with object Read and Edit and edit access to Assigned Sales Representative. Varun shared ENQ-0011 with her as Read/Write. Signed in as Meera, I opened the unassigned enquiry, selected Priya, saved and reloaded. Priya remained the assigned representative.

## Acceptance decision

Manual sharing and removal passed for the tested records. Automatic access on assignment and automatic revocation on unassignment failed. Meera’s result establishes that she could assign one explicitly shared enquiry. Manager access to every unassigned enquiry still needs verification.

## Interview takeaway

I compared the same record across separate user logins and changed one thing at a time. That showed why checking the saved representative’s name alone would miss an access defect: the old rep could still read the enquiry after their assignment ended.

[Artefact 020 follows this finding through a later test in which Meera assigned an intake-owned enquiry to Asha and both users could open it afterwards.](20-customer-match-exceptions.md)
