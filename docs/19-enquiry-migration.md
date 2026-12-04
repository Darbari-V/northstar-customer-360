# Artefact 019 · Migrating and Reconciling Legacy Sales Enquiries

One legacy reference covered two separate quotes, and two Contacts matched the same name and email. I prepared three Sales Enquiry rows, imported them into Salesforce Developer Edition and checked the saved records against the worksheet.

## Preparing the batch

I kept the original enquiry reference and gave each prepared row a worksheet reference. The four-chair request used a documented assumption of New and unassigned. Sales confirmed that the two-desk and ten-desk requests needed separate quotes. Priya had called about the ten desks, and Meera confirmed Asha would follow up. That supported a Contacted status and an assignment to Asha.

## Importing the enquiries

I used Add new records for Sales Enquiries. I mapped the enquirer name, email, description, status and assigned representative. For the ten-desk row I used Asha’s Salesforce User ID to set the representative lookup. All three rows carried Maya Shah and maya@example.com. I left the Customer lookup blank pending a reliable match.

## Checking the saved records

The completed insert job processed three records with zero failures and zero retries. The result file returned three distinct IDs with Success and Created both true. I queried those IDs in Postman and checked the representative in Salesforce. The two desk quantities survived as separate enquiries with different statuses. The Customer lookup was blank on all three.

| Worksheet row | Salesforce enquiry | Request | Status | Representative |
| --- | --- | --- | --- | --- |
| LEG-019-01 | ENQ-0013 | Four visitor chairs | New | Unassigned |
| LEG-019-02-A | ENQ-0014 | Two desks | New | Unassigned |
| LEG-019-02-B | ENQ-0015 | Ten desks | Contacted | Asha Northstar |

## Handling exceptions

Sales still needs to resolve the Contact match before linking the enquiries. If a future insert partly succeeds, reconcile the successful IDs first, correct the rejected row and retry only that row. This batch succeeded on the first import, so the retry procedure was a worked scenario.

[Download the reconciliation results](19-enquiry-reconciliation.csv)
