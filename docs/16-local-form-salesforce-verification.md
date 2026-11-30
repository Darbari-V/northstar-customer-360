# Artefact 016 — Verifying a Quote Request from Form to Salesforce

Maya Shah already had two enquiries, including a separate quote for reception desks. I tested whether Sales could identify her new two-desk request, whether a browser resend would create a second record, and what Maya would see if Salesforce rejected a submission.

## The acceptance decision

The local form sent the enquiry to a Python service on my Mac. The service mapped the fields and submitted the request to Salesforce Developer Edition. Maya could see a success message only after Salesforce confirmed the save. I used Postman independently to check what Sales could retrieve.

Before submission, a read-only query for maya@example.com returned ENQ-0007 and ENQ-0008. Neither description contained S16-WEB-01. Using a unique marker mattered because the word “desks” already appeared in an older enquiry.

## Successful submission

The form displayed “Enquiry submitted successfully” with a Salesforce record ID. The same query then returned three enquiries. Exactly one description contained S16-WEB-01. Its Salesforce ID matched the receipt, and its enquiry number was ENQ-0011.

I opened ENQ-0011 and checked all four values against the submission.

| Salesforce field | Verified value |
| --- | --- |
| `Enquirer_Name__c` | Maya Shah |
| `Enquiry_Email__c` | maya@example.com |
| `Enquiry_Description__c` | S16-WEB-01 \| I'd like a quote for two desks. |
| `Enquiry_Status__c` | New |

## Repeat submission

I refreshed the confirmation page while the service was running. The log showed two incoming POST requests to /enquiries and one Salesforce 201 Created. The browser displayed the same receipt. The query still returned three records with one S16-WEB-01 marker.

This demo kept the first receipt in the running service. The evidence covers a resend of the same form during that run. Duplicate prevention across restarts or multiple service instances needs separate design and verification.

## Rejected submission

In a separate test copy I deliberately mapped the name to Enquirer_Nam__c, omitting the final “e” in Enquirer_Name__c. Maya supplied a valid email and a fresh marker, S16-REJECT-01. Salesforce returned 400 and the form displayed “Your enquiry wasn’t saved. Salesforce rejected the request.”

The follow-up query succeeded. Maya still had three records, the rejected marker was absent, and ENQ-0011 retained its original marker. The failed submission and the successful verification query answered different questions.

## Scope of the result

I ran these checks with fictional data through a local browser form and a Salesforce development org. Public website deployment, separate-user permissions and recovery after a service restart remain open.
