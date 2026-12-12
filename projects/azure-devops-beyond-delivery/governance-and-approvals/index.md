---
title: Governance and Approvals | Azure DevOps – Beyond Delivery
description: >-
  Exploring how Azure DevOps can support formal project approvals, protect agreed information and retain a history of decisions and controlled changes.
---

# Governance and Approvals

[← From Business Needs to Requirements](../from-business-needs-to-requirements/) · [Project Overview](../) · [Managing Business Processes →](../managing-business-processes/)

---

Managing project approvals can become difficult when decisions are recorded across emails, meeting minutes, documents and spreadsheets. Establishing exactly what was approved, by whom and when can take considerable effort, particularly when information has subsequently changed.

I wanted to explore whether these decisions could be managed alongside the information being approved within Azure DevOps.

## Governing Project Progression

As an initiative progresses, there are points at which the business needs to decide whether further investment of time and resources is justified.

I introduced a Governance Approval work item to capture these decisions, including the purpose of the approval, the responsible stakeholder, the version of the information being approved and any associated comments or conditions.

Multiple approvals can be associated with an initiative, allowing different stakeholders, such as the Project Sponsor, Information Security or Legal, to record their decisions individually.

When an approval is submitted for review, the nominated approver receives an email notification. The responsible Business Analyst is also notified of the approval or rejection, with rejected approvals automatically reassigned to them for further action. This reduces the need to manually monitor approval progress and chase responses.

I also configured rules to ensure that mandatory information was provided before certain records could be approved.

[![Formal stage gate approval](/assets/projects/azure-devops-beyond-delivery/stage-gate-approval.webp)](/assets/projects/azure-devops-beyond-delivery/stage-gate-approval.webp)

*Formal approval to progress to the next project stage, recording who approved the decision, which baseline was approved and any outstanding considerations.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

## Business and Technical Approvals

An important distinction I wanted to maintain was the difference between approving what the business requires and approving how those requirements are translated into work for the development team.

Business requirements should have appropriate business ownership and approval. Technical approval of User Stories, however, should remain a responsibility of the development team, through review by a suitably experienced peer or senior colleague.

By separating these responsibilities, I could retain the connection between business and solution requirements without treating their approvals as interchangeable.

[![Technical approval retained on a closed User Story](/assets/projects/azure-devops-beyond-delivery/technical-approval.webp)](/assets/projects/azure-devops-beyond-delivery/technical-approval.webp)

*Technical approval evidence is retained alongside the agreed solution requirements and acceptance criteria, including after the User Story has been closed.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

## Protecting Approved Information

Capturing an approval is useful, but its value is diminished if the information can subsequently be changed without further review.

I configured rules to protect agreed business information and approval details once records had been approved and baselined.

This allows requirements to remain connected to ongoing delivery activities without routinely reopening their agreed business content for editing.

[![Protected baselined business requirement](/assets/projects/azure-devops-beyond-delivery/baselined-business-requirement.webp)](/assets/projects/azure-devops-beyond-delivery/baselined-business-requirement.webp)

*Baselined business requirements remain connected to delivery activities while their agreed business content is protected against routine amendments.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

## Managing Change After Approval

Approval does not mean that a requirement can never change. New information, changing business priorities or technical constraints may all require an earlier decision to be revisited.

Rather than creating another document or overwriting approved information, I wanted to retain the existing requirement and its relationships while allowing it to undergo a further review and approval cycle.

Returning a requirement to Draft allows its content to be amended and resets the current approval details. Once reviewed and approved again, it can establish a new baseline.

The native work item history provides a record of these changes and previous approval decisions.

[![Requirement approval and revision history](/assets/projects/azure-devops-beyond-delivery/requirement-approval-history.webp)](/assets/projects/azure-devops-beyond-delivery/requirement-approval-history.webp)

*The work item history records approval decisions, who made them, when they occurred and the progression through subsequent review and approval cycles.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

## What I Learned

Azure DevOps provided more flexibility in managing approvals than I had initially expected. Bringing approval decisions, business requirements and delivery information together made it easier to understand the context behind a decision and locate its supporting information.

There were, however, some limitations.

Although rules can control individual work items, the approach I developed still relies on the person coordinating the initiative to ensure that all necessary stakeholder approvals have been obtained before progressing to the next project stage.

The protection of approved information should also not be confused with absolute immutability.

As Northbridge Retail is a fictional business environment, I was able to demonstrate the approval workflows and information protection using separate accounts, but not genuine independent business or technical approval.

For my own projects, the ability to retain approval decisions, agreed information and their associated history in one place provides a useful alternative to maintaining separate approval registers and document trails.

---

[← From Business Needs to Requirements](../from-business-needs-to-requirements/) · [Project Overview](../) · [Managing Business Processes →](../managing-business-processes/)

---

© 2026 Carl Patten. All rights reserved.
