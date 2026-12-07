# Artefact 026 · Case Study Closeout: What Northstar Verified

Northstar’s sales team could miss a request when it arrived in one channel and the next person worked in another. This independent case study followed one request from the website into a rep’s hands, then tested how a manager could find work still waiting for an owner.

## From business need to evidence

### Capture the original request

Maya asked for three blue visitor chairs. The local form returned a Salesforce receipt. Meera assigned the resulting enquiry, ENQ-0016, to Priya. From Priya’s own login I matched the description against Maya’s original words, including the quantity and colour.

[Website handover test](../22-enquiry-handover-uat.html)

### Keep the next action visible

On ENQ-0011, completing the email task left Priya’s follow-up about the two-desk quote open. The task had an owner, a due date and a link to the enquiry. Those details tell another team member what is due and whom to ask.

[Follow-up history](../18-sales-follow-up.html)

### Find work that needs an owner

The manager’s report showed six active enquiries with no assigned rep. Drilling into the In Progress count identified ENQ-0004. Meera could check the activity history and assign the next customer contact. The report showed the need for that decision. A later assignment would require its own evidence.

[Manager report](../21-active-enquiry-report.html)

### Preserve separate requests during import

Three imported records reconciled to three successful inserts. Maya’s two-desk and ten-desk requests kept distinct enquiry numbers. A matching email helped identify records for review, while a blank Customer lookup kept an uncertain Contact link open for investigation.

[Import reconciliation](../19-enquiry-migration.html)

## What I would measure from day one

### Establish a baseline

Give every distinct enquiry a reference and record its channel and arrival time, including enquiries that receive no reply. Record the first documented sales reply or customer conversation and its time. A task assignment or automatic receipt alone cannot establish that Sales responded.

### Compare equivalent periods

Agree a reply window with Sales. For each period, divide the number of distinct enquiries with a documented sales reply inside that window by all distinct enquiries received across the same channels. Allow every enquiry the full window before calculating the rate. Reconcile channel logs against the enquiry register so missed requests are included.

## Closeout decision

### What the evidence supports

The development tests establish website capture, rep access to the original request, follow-up tracking and manager visibility for the tested scenarios. The five-minute walkthrough connects those findings to decisions a sales team can make.

[Rehearsed demonstration](../25-sales-follow-up-demo.html)

### Limits and lessons

This fictional case study closes with a working development demonstration. Public intake deployment, formal business-user acceptance and a measured change in reply rate or conversion would require separate evidence. I would agree the outcome measure during discovery and preserve the original request through each handover so the team can test both access and accuracy.
