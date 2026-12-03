# Artefact 018 — Tracking the Next Follow-Up on a Sales Enquiry

Maya Shah asked Northstar for a quote for two desks. Sales needed to see which action Priya had completed, what she still owed Maya and when it was due.

## Follow-up workflow

In this fictional case, Maya asked for the quote by email by 9 December 2026. Priya then needed to call on Monday 14 December to hear what Maya thought. I represented each commitment as a separate task linked to ENQ-0011. This lets the rep complete one action while keeping the next one visible.

## Acceptance criteria

An open task due today should appear as due today. If its due date passes while it remains open, it should be overdue. Completing the email task should preserve its history and leave the callback open. The due-today and overdue transitions were worked scenarios. The completion check was executed in Salesforce Developer Edition.

## Salesforce development check

I enabled activities on Sales Enquiry and saved the task “Call Maya about her review of the two-desk quote”. Related To was ENQ-0011, Assigned To was Priya Northstar, Due Date was 14 December 2026 and Status was Not Started. Priya could find and open the callback in Open Tasks.

## What the manager could find

Meera opened the callback through its direct record link and verified the details. After opening it, she could find it in Recently Viewed. The callback was absent from her Open Tasks. A team worklist that lets Meera discover outstanding follow-ups without receiving individual links remains an open reporting need.

## Completion and enquiry history

As the administrator, I marked “Email Maya the two-desk quote” complete. On ENQ-0011 the email task appeared in activity history and the callback remained under Upcoming & Overdue. The enquiry still showed New and Priya remained its assigned representative. This check verified CRM task completion. Actual email delivery was outside the test.

## Interview takeaway

I tested three questions separately. Could the rep find her next action? Could the manager discover it independently? Did finishing one task preserve the next commitment? Reading the record as Meera answered the access question, while checking her worklist exposed a separate discovery gap.
