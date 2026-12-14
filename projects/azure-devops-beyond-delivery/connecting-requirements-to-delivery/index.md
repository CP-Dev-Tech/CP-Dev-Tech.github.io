---
title: Connecting Requirements to Delivery | Azure DevOps – Beyond Delivery
description: >-
  Exploring how Azure DevOps can connect business requirements, delivery activities, technical testing, defects and formal business acceptance.
---

# Connecting Requirements to Delivery

[← Managing Business Processes](../managing-business-processes/) · [Project Overview](../) · [Managing Solutions Beyond Project Closure →](../managing-solutions-beyond-project-closure/)

One of the challenges I have experienced as a Business Analyst is maintaining the connection between the information gathered during analysis and the work that subsequently takes place during development and testing.

Even when requirements are well documented, maintaining that connection can become increasingly difficult when business requirements, delivery activities, test cases and defects are managed in different places.

I wanted to explore how much of this could be managed within Azure DevOps using its existing work item relationships.

## Connecting Business Requirements to Delivery

Rather than replacing User Stories with a separate requirements model, I wanted to retain the native approach to managing detailed solution requirements while providing a way to connect them to the wider business requirements and rules that informed them.

A business requirement may need several User Stories to deliver it. Equally, a business rule may apply to several different areas of a solution.

By maintaining these relationships, I could review which delivery activities supported a particular business requirement without having to duplicate information or maintain a separate mapping spreadsheet.

[![Business requirements and business rules linked to delivery work items](/assets/projects/azure-devops-beyond-delivery/business-requirements-delivery-traceability.webp)](/assets/projects/azure-devops-beyond-delivery/business-requirements-delivery-traceability.webp)

*Functional business requirements and reusable business rules remain connected to the delivery work they inform, preserving traceability beyond delivery completion.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

These relationships also provide a useful starting point when assessing the potential impact of a change to an existing requirement or business rule.

## Organising the Delivery Work

I retained the native Azure DevOps model of Features, User Stories and Tasks.

For the Northbridge Retail example, I grouped the work associated with loyalty membership into a single Feature, supported by User Stories covering customer identification, membership registration and membership cancellation.

Tasks provided a further level of detail for the development work.

Not every business requirement necessarily needs its own Feature. For smaller changes, linking a business requirement directly to a User Story may be sufficient.

The delivery model can therefore remain flexible without losing its connection to the original business requirements.

[![Historical delivery progress showing an active Feature and resolved User Stories](/assets/projects/azure-devops-beyond-delivery/delivery-backlog.webp)](/assets/projects/azure-devops-beyond-delivery/delivery-backlog.webp)

*The delivery backlog provides visibility of progress, with individual User Stories resolved while the overall Feature remains active. This example represents simulated delivery within Northbridge Retail.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

## Technical Testing and Business Acceptance

Another important distinction I wanted to maintain was the difference between validating that a solution behaves as specified and validating that it meets the needs of the business.

Although these activities are closely related, they have different purposes.

For technical testing, I linked Test Cases directly to User Stories, with individual test steps referencing their acceptance criteria.

[![Technical Test Case showing acceptance criteria, expected results and related work](/assets/projects/azure-devops-beyond-delivery/technical-test-case.webp)](/assets/projects/azure-devops-beyond-delivery/technical-test-case.webp)

*Technical test cases connect individual acceptance criteria to expected test outcomes, while retaining links to the solution requirements, implementation work and associated defects.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

For user acceptance testing, I linked Test Cases directly to the Business Requirements, allowing the business acceptance criteria to provide the basis for validation.

This meant that a business scenario could validate several related requirements without needing to create a separate Test Case for each one.

[![User acceptance Test Case linked to two Business Requirements](/assets/projects/azure-devops-beyond-delivery/business-acceptance-test-case.webp)](/assets/projects/azure-devops-beyond-delivery/business-acceptance-test-case.webp)

*User acceptance test cases link business scenarios and expected outcomes directly to the underlying business requirements, providing a basis for business validation and subsequent acceptance.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

Azure DevOps supported the creation of these Test Cases and their relationships without an additional licence in my environment. However, access to the full Test Plans functionality was restricted by licensing.

The Test Cases shown here were designed but not executed against an implemented solution.

## Managing Defects Without Losing Context

When a defect is identified during development or testing, understanding its potential business impact can be just as important as understanding the technical problem.

In the Northbridge Retail example, I introduced a simulated defect where customer registration could continue despite an unresolved ambiguous customer match.

Rather than recording this as an isolated development issue, I connected it to the relevant Business Requirement, Business Rule, User Story and Technical Test Case.

[![Simulated development defect showing business impact and linked requirements and test case](/assets/projects/azure-devops-beyond-delivery/development-defect-traceability.webp)](/assets/projects/azure-devops-beyond-delivery/development-defect-traceability.webp)

*Connecting development defects to the original business requirements, business rules and test cases helps preserve business context when assessing defects and their potential impact.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

This provides a way for someone investigating the defect to understand not only what the solution was expected to do, but also why that behaviour was important to the business.

It also provides a useful record for future investigation if a similar issue occurs.

## Confirming Business Acceptance

Completion of development work does not necessarily mean that the business has accepted the solution.

I wanted to retain a distinction between resolving the delivery work and obtaining formal business acceptance.

Using the Governance Approval approach introduced earlier, I created a business acceptance record covering the representative loyalty membership capability.

This brought together the acceptance scope, supporting delivery and validation records, outstanding considerations and the Business Owner's decision.

[![Formal business acceptance record showing approval evidence and limitations](/assets/projects/azure-devops-beyond-delivery/capability-business-acceptance.webp)](/assets/projects/azure-devops-beyond-delivery/capability-business-acceptance.webp)

*Formal business acceptance records what has been accepted, by whom and subject to which limitations, maintaining the connection between delivery, validation and business approval.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

Within the fictional scenario, this approval authorised the closure of the associated delivery work and the controlled publication of the revised business process described in the previous chapter.

The acceptance was deliberately limited to the representative capability rather than the entire loyalty programme.

## What I Learned

What I found useful was the ability to retain the business context throughout delivery without having to introduce a separate delivery management model.

Azure DevOps already provides much of the functionality needed to manage delivery activities, test cases and defects. Extending the information available before development and connecting it through native work item relationships allowed me to bring these activities together.

There are, however, limitations.

The existence of a relationship does not establish that a requirement has been fully addressed or successfully tested. My example retained several coverage gaps, including a User Story without a dedicated technical Test Case.

Maintaining meaningful relationships still requires discipline, and decisions about whether requirements have been adequately addressed remain a matter of professional judgement.

This led me to explore how the information could be brought together more effectively to identify potential gaps without manually reviewing every individual work item. I will return to that in the chapter on automating requirements traceability.

First, I wanted to consider what happens to all this information once a project has finished.

---

[← Managing Business Processes](../managing-business-processes/) · [Project Overview](../) · [Managing Solutions Beyond Project Closure →](../managing-solutions-beyond-project-closure/)

---

© 2026 Carl Patten. All rights reserved.
