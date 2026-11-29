# Artefact 015 — Verifying Customer Links in Salesforce

Sales recorded a phone enquiry before identifying the caller and kept separate quote requests together under a confirmed customer. These three checks exercised the customer-matching decisions from Artefact 014 in Salesforce Developer Edition.

## Configuration

On Sales Enquiry, Customer (`Customer__c`) is an optional lookup to Contact. The Enquirer Name field captures the submitted name. The Customer lookup identifies the Contact that Sales selected. On a Contact, the Sales Enquiries related list shows the linked requests by enquiry number.

## Development test results

| Scenario | Action | Observed result | Outcome |
| --- | --- | --- | --- |
| Returning customer | Link Maya Shah’s existing furniture enquiry, ENQ-0007, to her Contact. Start her separate desk quote from the Contact’s Sales Enquiries list. | Customer filled in as Maya Shah. After saving, her list showed ENQ-0007 and ENQ-0008. | Pass |
| Uncertain identity | Save a filing-cabinet enquiry from a caller known only as Maya. Leave Customer and email blank, then reopen Maya Shah’s history. | Salesforce saved ENQ-0009. Maya Shah’s list still contained only ENQ-0007 and ENQ-0008. | Pass |
| New customer | Open Asha Rao’s new Contact, check its empty list, then enter her chair enquiry. | Her list changed from zero to one and showed ENQ-0010. | Pass |

## Evidence and scope

Varun executed the checks with fictional records and reported the enquiry numbers shown in Salesforce. The phone enquiry tested an unconfirmed identity. Separate-user permissions, automated matching and live website submission remain outside these checks.

[See the matching decisions](14-customer-matching.md)
