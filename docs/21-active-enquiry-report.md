# Artefact 021 · Active Enquiries by Sales Representative

Six of Northstar’s thirteen active enquiries had no assigned sales representative. One of those six was already marked In Progress. I built a Salesforce report that let Meera, the sales manager, go from a team workload count to the enquiry she needed to review.

## What should count as active work?

Meera’s morning question was how much work each rep had and which enquiries still needed an assignment. I used one Sales Enquiry record as the unit of work. An enquiry could generate several calls, emails or tasks and still contribute exactly one to the report. Conversely, a customer asking for two separate quotes could have two active enquiries.

I included New, Contacted and In Progress and excluded Closed. ENQ-0015 illustrates the decision. Asha still needed to follow up on the ten-desk quote after Sales contacted Maya. Removing Contacted enquiries would understate Asha’s workload. Applying a recent creation-date window would also risk hiding older open work.

## Which field identifies the person responsible?

I grouped the rows by Assigned Sales Representative. An intake record can have Varun as its Salesforce owner while its representative field is blank. Counting by Owner would put that enquiry under Varun and hide a decision Meera still needed to make. Keeping the blank group visible gave her a count of outstanding assignments. Salesforce displayed that group as a dash.

I grouped the columns by Enquiry Status and used Record Count in each cell. This let Meera distinguish new requests waiting for allocation from enquiries already marked In Progress that still had no named rep. The enquiry number in the detail rows gave her a way to inspect either group.

## What the report builder showed

The following breakdown comes from the builder preview in the fictional Salesforce development org. The row totals and column totals both add up to 13. I then checked the grand total and the unassigned count in the saved report under two separate logins.

| Assigned sales representative | New | Contacted | In Progress | Total |
| --- | --- | --- | --- | --- |
| Unassigned (–) | 5 | 0 | 1 | 6 |
| Asha Northstar | 2 | 1 | 0 | 3 |
| Priya Northstar | 2 | 0 | 0 | 2 |
| Varun Darbari | 1 | 1 | 0 | 2 |
| Total | 10 | 2 | 1 | 13 |

## Could the sales manager use the saved report?

I saved and ran the report as Varun. The full report showed 13 active enquiries, including 6 unassigned. When Meera opened the same report link, Salesforce said the data was unavailable. At that point I had verified the figures only as the administrator. The manager still had no usable morning report.

I traced the issue to the report’s location in Private Reports. I moved the saved report to the Northstar Sales Management folder and shared the folder with Meera as a viewer. From her own login, Meera opened the report and confirmed the same figures: 13 active and 6 unassigned. Subtracting the 6 awaiting assignment left 7 assigned enquiries. This verified access to this report and agreement on those two counts for the records present during the test.

## From a count to a management decision

Meera selected the cell where the unassigned row met In Progress. Its count was one. The detail showed ENQ-0004. That gave her a precise question for Sales: who is handling this enquiry, and should the assignment or the status be corrected? The report identified the record for review. Establishing who had actually worked on it would require follow-up with the team.
