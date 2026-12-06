# Artefact 024 · Operational Handover for a Missed Sales Callback

A customer phones Support with a website confirmation and asks why nobody has called about her quote. This guide gives Support, Sales and the Salesforce administrator a way to identify the enquiry, find the person responsible and keep the customer’s next update visible.

## Find the request before promising a callback

Ask for the reference on the confirmation receipt. In Northstar’s local website demo, that reference is the Salesforce record ID. Maya Shah had made several requests using the same name and email. In the earlier acceptance test, the receipt led to ENQ-0016, where Priya read back “Please quote for three blue visitor chairs.” If the caller has lost the receipt, ask for the description and approximate submission time. Check those details against the candidate enquiries before recording the call.

Open the matching enquiry and check Assigned Sales Representative, the activity history and any open callback task. The Salesforce Owner field can still name the administrator on an intake record. The representative field tells Support whether Sales has allocated the follow-up.

## Who takes the next action?

| Finding | Who acts | What to record or communicate |
| --- | --- | --- |
| Assigned Sales Representative is blank. | Meera, the sales manager, selects a rep. Support owns the customer update it promised. | Pass Meera the enquiry number and callback request. Agree a time by which Support will update Maya about the assignment. |
| Priya is assigned and a callback task is overdue. | Support alerts Priya. Priya owns the callback. | Add a dated note with Maya’s account of the missed call and reference the existing task. Keep that task open and preserve the original due date in the history. |
| Priya receives “Page not found”. | Meera verifies the assignment. Varun, the administrator, investigates access if Priya is correctly assigned. | Pass along the enquiry number, the affected user and the error from her session. Meera remains responsible for arranging customer follow-up while access is investigated. |
| Varun reports that access has been restored. | Priya checks the same record from her own login. | Confirm the enquiry number and quote description. Close the access issue once Priya can open the right record. Keep the callback open until Sales records its outcome. |

## What Support can tell Maya

While assignment is pending, Support can say, “I’ve found your enquiry about the three blue visitor chairs. I’ve asked our sales manager to assign someone, and I’ll update you by the time we’ve agreed.” Record the agreed time and who will give that update. A sales callback time can be confirmed once the rep has accepted it.

## Record the outcome of an attempted call

If Priya reaches voicemail, she records the date and time on the enquiry. Example: “Called Maya about the three blue visitor chairs. Reached voicemail.” Add whether a message was left if that is known. Keep Priya responsible for the callback, agree or schedule a specific next attempt, and retain the earlier missed deadline in the activity history. For an enquiry still marked New, an unanswered attempt alone leaves the status New under the rule used in this exercise.

## Evidence behind the guide

In the development org, the ENQ-0016 acceptance test verified the receipt, Meera’s assignment and Priya’s access to the original description. Earlier access and activity checks informed the routing decisions. Session 24 was a walkthrough: the missed callback, access escalation, recovery and voicemail were scenarios used to establish responsibilities. A live support incident or completed callback would require its own dated evidence.
