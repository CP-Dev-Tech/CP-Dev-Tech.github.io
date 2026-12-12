---
title: Managing Business Processes | Azure DevOps – Beyond Delivery
description: >-
  Exploring how Azure DevOps can support business process ownership, version-specific
  approval, controlled publication and access to current and historical process models.
---

# Managing Business Processes

[← Governance and Approvals](../governance-and-approvals/) · [Project Overview](../) · [Connecting Requirements to Delivery →](../connecting-requirements-to-delivery/)

Business process diagrams can be invaluable when investigating a business problem or assessing the impact of a proposed change. However, their usefulness depends on being able to find them and knowing whether they still represent how the business operates.

When diagrams are dispersed across different SharePoint sites, project folders and individual documents, it can be difficult to establish which version is current, who owns the process and whether subsequent changes have been approved.

I wanted to explore whether Azure DevOps could provide a more connected way of managing this information.

## Creating a Business Process Library

Rather than organising business processes around individual projects or technology solutions, I created a Business Process Library within the Wiki, organised around business capabilities.

Each process has a permanent reference, an accountable business owner, a lifecycle status and, where available, a published model version.

[![Business Process Register](/assets/projects/azure-devops-beyond-delivery/business-process-register.webp)](/assets/projects/azure-devops-beyond-delivery/business-process-register.webp)

*The Business Process Library provides a central register of business processes, their ownership, lifecycle status and current published model versions.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

This provides a starting point for finding existing process documentation, identifying the people responsible for it and understanding which processes might be affected by a proposed change.

I retained Microsoft Visio for creating formal business process diagrams, using Business Process Model and Notation (BPMN). The intention was not to replace a specialist modelling tool, but to explore how its outputs could be better managed within Azure DevOps.

## Managing Proposed Changes

One of the challenges with maintaining business process documentation is distinguishing how the business currently operates from how it might operate following a project.

In the Northbridge Retail example, customer registration was initially managed separately across stores and online channels.

[![Customer Registration AS-IS v1.0](/assets/projects/azure-devops-beyond-delivery/customer-registration-as-is.webp)](/assets/projects/azure-devops-beyond-delivery/customer-registration-as-is.webp)

*The original customer registration process provides a baseline for understanding existing business activities and identifying where changes are needed.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

The proposed loyalty programme introduced a need for consistent customer identification, management of potential duplicate records and common membership rules across both channels.

This resulted in a revised version of the existing customer registration process.

[![Customer Registration TO-BE v2.0](/assets/projects/azure-devops-beyond-delivery/customer-registration-to-be.webp)](/assets/projects/azure-devops-beyond-delivery/customer-registration-to-be.webp)

*The revised customer registration process introduces consistent customer identification and loyalty membership management across retail and digital channels.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

Rather than creating an unrelated process document, I retained the original process reference and developed a new revision.

The proposed model could then be reviewed and refined while the existing operational model remained available and unchanged.

## Approving a Specific Process Revision

Having an approval record is useful, but its value is limited if it is difficult to establish exactly what was approved.

I used Azure Repos to maintain the process diagrams, taking advantage of its existing version control capabilities. Both the editable Visio file and its PDF representation were stored together.

The Governance Approval work item introduced in the previous chapter was then used to record the business decision, referencing the exact revision of both files.

[![Process Design Approval](/assets/projects/azure-devops-beyond-delivery/business-process-design-approval.webp)](/assets/projects/azure-devops-beyond-delivery/business-process-design-approval.webp)

*Business stakeholders approve a specific revision of the process, with the approval record retaining the exact document references, decision and conditions for publication.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

This also allowed the process approval to be connected to the initiative, relevant business requirements and business rules.

Importantly, the business stakeholder only needs to review the process diagram and record their decision through the approval work item. They do not need to understand version control or how the underlying repository works.

## Controlled Publication

Approval of a proposed process does not necessarily mean that it is ready to replace the existing operational documentation.

I wanted to maintain a distinction between approval of the process design and acceptance of the changes needed to put it into operation.

In the Northbridge example, version 1.0 remained the current process model until the representative delivery, validation and business acceptance activities had been completed within the fictional scenario.

The approved version 2.0 was then published using the existing repository controls, and the individual process page was updated to reflect the new baseline.

[![Current Business Process Baseline](/assets/projects/azure-devops-beyond-delivery/business-process-current-baseline.webp)](/assets/projects/azure-devops-beyond-delivery/business-process-current-baseline.webp)

*The individual process page provides a single reference point for the current published model and its associated approval, acceptance and publication records.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

The links used to access the current process diagrams remain unchanged when a new revision is published. This reduces the risk of existing documentation continuing to direct people towards superseded copies.

Previous versions remain accessible, together with their original approval and publication records.

[![Business Process Publication History](/assets/projects/azure-devops-beyond-delivery/business-process-publication-history.webp)](/assets/projects/azure-devops-beyond-delivery/business-process-publication-history.webp)

*When a new process revision is published, the previous version and its associated approval records remain accessible, preserving the history of business process changes.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

Although the document approval and publication activities were genuinely performed in Azure DevOps, the underlying loyalty solution delivery, validation and business acceptance were simulated for this example.

## What I Learned

Combining the Wiki, work items and version control provided a way of managing business process documentation without introducing a separate process management system.

The Wiki provides a business-facing library, work items capture approval decisions and relationships, and the repository maintains the process files and their revision history.

There are some compromises. The person responsible for publishing a process must still verify that the correct revision has been approved and that the necessary business acceptance has been obtained. These checks are not automatically enforced across the associated work items, and the process register requires ongoing maintenance.

Nevertheless, I found this a useful way of bringing business process ownership, documentation, approval history and project activity together within the same environment.

It also provides a foundation for understanding how future initiatives might affect existing business processes, rather than treating each project as an isolated piece of work.

---

[← Governance and Approvals](../governance-and-approvals/) · [Project Overview](../) · [Connecting Requirements to Delivery →](../connecting-requirements-to-delivery/)

---

© 2026 Carl Patten. All rights reserved.
