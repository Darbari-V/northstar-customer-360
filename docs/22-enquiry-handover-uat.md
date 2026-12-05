# Artefact 022 · User Acceptance Test for the Website Enquiry Handover

Could a sales representative use the assigned Salesforce enquiry to quote for exactly what the customer requested? In Northstar’s development org, I followed one request for three blue visitor chairs from the local website form through manager assignment to the representative’s own view.

## Why the earlier passes left a question open

The website test on ENQ-0011 established that the receipt pointed to a saved enquiry. The assignment test on ENQ-0013 established that the manager could give a representative ownership and access. Both results belonged in the acceptance pack. They used different records, though. Neither check followed a single customer’s wording across the whole handover. That mattered because a rep could open a record successfully and still prepare the wrong quote.

## Acceptance criterion and test design

Given a fresh website enquiry with a known product, colour and quantity, when Meera assigns that enquiry to Priya, Priya must be able to open it under her own login and see the original request. I chose a distinctive description and captured the completed form before submission. The receipt ID would identify the Salesforce record throughout the test. Searching for Maya Shah alone would have been ambiguous because the development org already held several enquiries under her name.

## Execution record

| Checkpoint | Expected result | Observed evidence |
| --- | --- | --- |
| Website submission | The form accepts the request and returns a Salesforce record ID. | The form showed “Please quote for three blue visitor chairs.” The success receipt returned a00fj00002ulmW9AAI. |
| Manager handover | Meera opens the record identified by the receipt and assigns it to Priya. | Meera completed the assignment on ENQ-0016 using the record opened from that ID. |
| Representative’s view | Priya opens that same record and sees herself as the assigned rep and the original description. | In Priya’s session, Assigned Sales Representative showed Priya Northstar. Enquiry Description read “Please quote for three blue visitor chairs.” |

## Acceptance decision

Pass for website submission through manager assignment to representative access. The receipt provided a stable record identifier. ENQ-0016 provided the enquiry number Sales could recognise. Priya’s readback supplied the final business check: she had the request for three chairs, in blue, with the visitor-chair description intact. The test ended at her view of the enquiry. Preparing a quote, fulfilling an order and approving the wider rollout would each require further evidence.

## How a different result would change the decision

In a separate practice scenario, the rep opened the correct enquiry but saw a different product. I would record the defect as “Salesforce enquiry shows a different product from the one submitted on the website.” The evidence would pair the original request and its receipt with the description visible to the rep on the matching record. That comparison would show the mismatch while leaving its cause open for investigation.

An incorrect description could lead Sales to quote for the wrong item and, if the customer accepted, to an incorrect delivery. If the issue were reproducible and Sales had no reliable way to catch it, I would recommend holding rollout until a fix passed the same journey with a fresh enquiry. This was a decision exercise. The executed ENQ-0016 case passed.
