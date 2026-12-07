# Customer 360 — CRM Transformation & Customer Data Integration

**Organisation:** Northstar Services (Fictional)  
**Project Type:** Independent IT Business Analysis Case Study  
**Status:** MVP V1 Sales Enquiry demonstration verified in development and two website intake mock checks completed, with direct Salesforce API checks for a successful save and a rejected submission | Started October 2026\
**Focus:** Business Analysis · CRM · Customer Data · SaaS Implementation

## Project Overview

Customer 360 is an independently developed IT Business Analysis case study examining how a growing service organisation can improve fragmented customer information, inconsistent lead follow-ups and unreliable sales reporting.

The project follows a structured business analysis and technology transformation lifecycle, progressing from business problem investigation and process analysis to requirements engineering, data analysis, CRM solution design, integration and validation.

**Northstar Services is a fictional organisation.** This project is a simulated professional case study developed for practical learning and portfolio demonstration, not a real client engagement or completed production implementation.

**[View the published case study](https://darbari-v.github.io/northstar-customer-360/)**

## The Business Challenge

Northstar Services receives customer enquiries through multiple channels, including website forms, WhatsApp, telephone calls, referrals and marketing campaigns.

Customer and prospect information is maintained across spreadsheets, emails, personal notes and separate operational systems.

Management has reported three key challenges:

- Inconsistent lead follow-ups.
- Fragmented customer and prospect information.
- Difficulty producing reliable sales and conversion reports.

These challenges create a need to investigate existing business processes, information management practices, ownership responsibilities and reporting procedures before recommending technology changes.

## Project Objectives

The preliminary objectives are to:

- Improve consistency and completeness of customer and lead information.
- Establish clearer lead ownership and follow-up processes.
- Improve visibility and appropriate sharing of customer information.
- Support reliable and consistent sales performance reporting.
- Assess business requirements and technology options for improved customer information management.

These objectives are provisional and have not been formally approved by real stakeholders.

## Project Progress

| Phase | Key deliverables | Status |
|---|---|---|
| 1. Business Discovery & Process Analysis | Business problem, stakeholder investigation plan, As-Is/To-Be and gap analysis | Initial working drafts prepared |
| 2. Requirements Engineering | Bounded candidate requirements catalogue, business rules, user stories, acceptance criteria, traceability, simulated change analysis and validation-question dispositions | **Completed for Session 4 case-study scope** |
| 3. Customer Data & SQL | Logical data model, data dictionary, synthetic SQL investigations, data quality analysis, reconciliation and proposed validation controls | **Completed for Session 5 case-study scope** |
| 4. CRM Data & Solution Design | Proposed CRM objects, fields, relationships, validation and MVP design | **Session 6 proposed design prepared; scoped design implemented in later sessions** |
| 5. CRM Build & Integration | Scoped Salesforce Sales Enquiry MVP, validation rule and three list views. Two intake mock cases and two direct Salesforce API outcomes | **Sessions 7 and 9–13 documented. Local form connection verified in Session 16. Public deployment pending** |
| 6. Testing & Analytics | Salesforce development checks, restored test data, regression results and case-study walkthrough | **Development checks include separate-account access, the manager report and the receipt-to-rep handover** |

[Read the final evidence review](docs/26-case-study-closeout.md).

## Business Analysis Deliverables

### [Artefact 001 — Business Problem & Project Context](docs/01-business-context.md)

Documents the fictional business scenario, reported challenges, preliminary business needs, objectives, scope and root-cause hypotheses.

### [Artefact 002 — Stakeholder & Investigation Plan](docs/02-stakeholder-investigation-plan.md)

Identifies relevant stakeholder groups and proposes investigation techniques for understanding business processes, reporting needs and technology constraints.

### [Artefact 003 — Process Analysis & Gap Analysis](docs/03-process-gap-analysis.md)

Documents a preliminary As-Is process, reported and potential pain points, candidate business gaps and a proposed To-Be process.

### [Artefact 004 — Requirements Catalogue & Traceability](docs/04-requirements-catalogue.md)

A completed **fictional case-study specification** for a bounded Sales-enquiry ownership and visibility scope, with candidate requirements, business rules, user stories, synthetic Given–When–Then acceptance criteria, traceability, a **completed simulated CR-001 impact analysis**, and a register documenting how twelve validation questions were bounded or explicitly excluded from this case-study version.

The selected baseline is an **author-defined learning assumption**, not real stakeholder sign-off. The change exercise did not alter the scoped baseline and no test execution is claimed.

### [Artefact 005 — Customer Data Model & Data Quality Analysis](docs/05-customer-data-model-and-quality-analysis.md)

A completed fictional customer-data analysis comprising a proposed logical data model, data dictionary, seven SQL investigations using synthetic records, data-quality findings, source reconciliation and proposed validation controls. The analysis distinguishes missing Customer IDs from unmatched customer references and preserves the separate Sales ownership rules defined in Artefact 004.

[View portfolio presentation](05-customer-data.html) | [View SQL practice file](data/05-synthetic-data-and-checks.sql)

### [Artefact 006 — Proposed CRM Data & Solution Design](docs/06-crm-data-and-solution-design.md)

A proposed CRM design for the limited Northstar MVP V1 demonstration, covering logical entities, candidate Salesforce object mappings, field types, optional Customer–Enquiry relationships, Sales ownership rules, validation logic, manager views and proposed verification scenarios.

The design preserves the existing requirements baseline and identifies decisions requiring resolution before implementation. At the time Artefact 006 was written, no Salesforce configuration or application testing had been performed. Artefact 007 documents the subsequent limited demonstration.

### [Artefact 007 — Salesforce CRM Configuration & Functional Verification](docs/07-salesforce-crm-configuration-and-functional-verification.md)

An author-built Salesforce Sales Enquiry MVP demonstration with six synthetic enquiries, an active status-transition validation rule, three filtered list views, a representative display formula and an evidence register. Six reviewed Salesforce screenshots document configuration and observed development-test behaviour; separately executed role-based access testing, formal UAT, integrations and production deployment are not claimed.

[Read the complete public presentation](07-salesforce-configuration.html)

### [Artefact 008 — MVP V1 Sales Enquiry Verification](docs/08-mvp-verification-and-case-study-review.md)

Records the test steps and observed outcomes for three enquiry views, representative assignment, and blocked and allowed New-to-Contacted saves. It documents restoration of the test data, refreshed view results and the active validation rule. Customer linking remains deferred, and access with separate accounts remains unverified.

[Read the verification results and walkthrough](08-mvp-verification.html)

### [Artefact 009 — Website Enquiry Intake API Mock](docs/09-website-enquiry-api-mock.md)

Maps three proposed website form fields to a JSON request and documents two Postman mock runs. The complete enquiry returned 201 and the missing-email enquiry returned 400 with the expected prompt. Includes cropped execution evidence and the remaining implementation scope.

[Read the Postman mock results](09-website-enquiry-api-mock.html)

### [Artefact 010 — Website to Salesforce Enquiry Integration Design](docs/10-website-to-salesforce-integration-design.md)

Maps the website's name, email and enquiry message to proposed fields on the Sales Enquiry object. Defines the Salesforce and website outcomes for a successful save and a confirmed rejection. Artefact 016 later exercised the success and rejection scenarios through a local form.

[Read the integration design](10-website-to-salesforce-integration-design.html)

### [Artefact 011 — Creating and Verifying a Sales Enquiry](docs/11-salesforce-enquiry-api-verification.md)

Submitted a fictional quote request from Postman to Salesforce Developer Edition and verified four saved values on ENQ-0007 using the returned record ID.

[Read the Salesforce API verification](11-salesforce-enquiry-api-verification.html)

### [Artefact 012 — Verifying a Rejected Salesforce Enquiry](docs/12-rejected-enquiry-verification.md)

Traced a rejected field mapping to its Salesforce error and checked all seven saved enquiries for the second submission’s identifying text.

[Read the rejection test](12-rejected-enquiry-verification.html)

### [Artefact 013 — Checking the Customer Enquiry Failure Message](docs/13-customer-enquiry-failure-message.md)

Compared the customer-facing message after a simulated rejection with the agreed acceptance criterion. Includes the working practice form and observed screenshot.

[Read the customer message check](13-customer-enquiry-failure-message.html)

### [Artefact 014 — Customer Matching and Enquiry Linking](docs/14-customer-matching.md)

Defines the matching decisions and expected Salesforce results for new, confirmed returning and uncertain customers.

[Read the customer matching decision](14-customer-matching.html)

### [Artefact 015 — Verifying Customer Links in Salesforce](docs/15-customer-link-verification.md)

Verified customer links for Maya Shah and Asha Rao and saved an enquiry with an uncertain customer identity.

[Read the three Salesforce checks](15-customer-link-verification.html)

### [Artefact 016 — Verifying a Quote Request from Form to Salesforce](docs/16-local-form-salesforce-verification.md)

Matched the receipt to ENQ-0011, checked all four saved fields, and verified the CRM outcome of a browser resend and a rejected save.

[Read the local form verification](16-local-form-salesforce-verification.html)

### [Artefact 017 — Who Can Open and Assign a Sales Enquiry?](docs/17-sales-enquiry-access.md)

Separate rep and manager logins verified manual access and exposed a gap when assignments changed. [Read the access tests](17-sales-enquiry-access.html).

### [Artefact 018 — Tracking the Next Follow-Up on a Sales Enquiry](docs/18-sales-follow-up.md)

Two related tasks show how a representative tracks the next action and what her manager can discover. [Read the follow-up checks](18-sales-follow-up.html).

## Artefact 019 · Migrating and Reconciling Legacy Sales Enquiries

One legacy reference covered two separate quotes, and two Contacts matched the same name and email. I prepared three Sales Enquiry rows, imported them into Salesforce Developer Edition and checked the saved records against the worksheet.

[Read Artefact 019](docs/19-enquiry-migration.md) · [Reconciliation results](docs/19-enquiry-reconciliation.csv)

## Artefact 020 · Customer-Match Exceptions and Enquiry Ownership

Two desk quotes arrived under the same name and email. In this Salesforce Developer Edition exercise, Sales kept each quote open, assigned a representative to follow up and tested how the manager could hand over an enquiry.

[Read Artefact 020](docs/20-customer-match-exceptions.md) · [Customer-match exception register](docs/20-exception-register.csv)

## Artefact 021 · Active Enquiries by Sales Representative

Six of Northstar’s thirteen active enquiries had no assigned sales representative. One of those six was already marked In Progress. I built a Salesforce report that let Meera, the sales manager, go from a team workload count to the enquiry she needed to review.

[Read Artefact 021](docs/21-active-enquiry-report.md)

## Artefact 022 · User Acceptance Test for the Website Enquiry Handover

Could a sales representative use the assigned Salesforce enquiry to quote for exactly what the customer requested? In Northstar’s development org, I followed one request for three blue visitor chairs from the local website form through manager assignment to the representative’s own view.

[Read Artefact 022](docs/22-enquiry-handover-uat.md)

## Artefact 023 · Change Impact Assessment for Mandatory Customer Matching

Northstar’s sales manager wanted reliable customer histories. She proposed requiring a Customer on every new enquiry. I assessed how that rule would affect intake and follow-up, then verified a different way for the manager to find enquiries awaiting a match.

[Read Artefact 023](docs/23-customer-match-impact.md)

## Artefact 024 · Operational Handover for a Missed Sales Callback

A customer phones Support with a website confirmation and asks why nobody has called about her quote. This guide gives Support, Sales and the Salesforce administrator a way to identify the enquiry, find the person responsible and keep the customer’s next update visible.

[Read Artefact 024](docs/24-operational-handover.md)

## Artefact 025 · Five-Minute Salesforce Demo for Sales Follow-Up

Two Salesforce records answer two questions a sales manager can act on. Can Priya see exactly what Maya asked for? Which active enquiry still needs someone to follow up?

[Read Artefact 025](docs/25-sales-follow-up-demo.md)

## Artefact 026 · Case Study Closeout: What Northstar Verified

Northstar’s sales team could miss a request when it arrived in one channel and the next person worked in another. This independent case study followed one request from the website into a rep’s hands, then tested how a manager could find work still waiting for an owner.

[Read Artefact 026](docs/26-case-study-closeout.md)

## Techniques Applied So Far

- Business Problem Analysis
- Stakeholder Identification and Analysis
- Investigation Planning
- As-Is / To-Be Process Modelling
- Pain Point and Gap Analysis
- Requirements Classification and Specification
- Business Rules and User Stories
- Acceptance Criteria (Given–When–Then)
- Requirements Traceability and Simulated Change Impact Analysis
- Assumptions, Scope and Validation-Question Management
- Logical Data Modelling and Data Dictionary
- SQL Data Investigation (JOINs and NULL Checks)
- Data Quality Assessment and Reconciliation
- Proposed Data Validation Rules
- Salesforce Custom Object, Lookup, Formula and Validation-Rule Configuration
- CRM Functional Views, Synthetic Test Records and Development Verification
- Website Intake Field Mapping and Postman Mock API Verification
- Website-to-CRM Integration Design and Acceptance Criteria

## Project Integrity

This case study distinguishes between:

- **Scenario facts:** Information provided in the fictional business scenario.
- **Reported problems:** Challenges described by fictional management.
- **Hypotheses:** Potential causes requiring further investigation.
- **Selected exercise assumptions:** Illustrative rules chosen to create an internally consistent case-study specification.
- **Proposed improvements:** Future-state ideas not yet implemented, separate from the limited Salesforce demonstration.
- **Completed deliverables:** Documents and diagrams actually prepared and reviewed.

No real stakeholder interviews, production deployments, formal UAT or measured business improvements are claimed. Scoped development tests and reviewed screenshots for Artefact 007 are documented separately.

## About the Author

**Varun Kumar Darbari**  
IT Business Analyst | CRM & Customer Data Systems | SaaS Implementation

[Professional Portfolio](https://darbari-v.github.io/) | [GitHub Profile](https://github.com/Darbari-V) | [LinkedIn](https://www.linkedin.com/in/varun-darbari)

---

*Portfolio case study completed in Session 26.*
