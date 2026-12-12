---
title: Managing Solutions Beyond Project Closure | Azure DevOps – Beyond Delivery
description: >-
  Exploring how Azure DevOps can retain business and solution knowledge beyond
  individual projects, supporting future change and ongoing solution management.
---

# Managing Solutions Beyond Project Closure

[← Connecting Requirements to Delivery](../connecting-requirements-to-delivery/) · [Project Overview](../) · [Automating Requirements Traceability →](../automating-requirements-traceability/)

---

## Looking Beyond Project Closure

One of the challenges I have encountered is that much of the knowledge acquired during a project remains within the project itself. Business requirements, process diagrams, design decisions and supporting documentation can become dispersed across different locations once a project finishes.

When another initiative affects the same solution, business analysts may find themselves having to rediscover information that has already been documented.

I wanted to explore whether Azure DevOps could provide a more permanent home for this knowledge, connecting individual projects to the solutions they introduce and subsequently change.

## Giving Each Solution a Permanent Home

Within the Solution Library, I created a dedicated page for Customer Loyalty Management, with its own permanent reference, business owner, technical owner and lifecycle status.

The solution is treated as something that exists independently of the projects that introduce or enhance it.

[![Solution identity and ownership](/assets/projects/azure-devops-beyond-delivery/solution-identity-and-ownership.webp)](/assets/projects/azure-devops-beyond-delivery/solution-identity-and-ownership.webp)

*A permanent home for solution knowledge, bringing together its purpose, ownership and lifecycle status independently of individual projects.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

Rather than describing the solution purely in terms of its technology, I wanted to capture the business capabilities it supports.

The capability register provides a business-facing view of what the solution does, or is intended to do, with links to the underlying business requirements.

[![Solution capability register](/assets/projects/azure-devops-beyond-delivery/solution-capability-register.webp)](/assets/projects/azure-devops-beyond-delivery/solution-capability-register.webp)

*A business-facing view of the solution's capabilities, their current position and the underlying business requirements.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

Individual capabilities may be introduced, enhanced or retired at different points during the lifetime of a solution. Their history does not need to be confined to a single project.

## Connecting Existing Knowledge to Future Change

Understanding the potential impact of a proposed change often requires looking beyond the solution itself.

By connecting the solution to the Business Process Library, I can navigate directly to the relevant process documentation, including its current version, previous revisions and associated approvals.

[![Solution process traceability](/assets/projects/azure-devops-beyond-delivery/solution-process-traceability.webp)](/assets/projects/azure-devops-beyond-delivery/solution-process-traceability.webp)

*Connecting solution knowledge to authoritative business process documentation and its associated governance history, without duplicating information.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

I also documented the relationships between the loyalty solution and other solutions within the business.

[![Solution dependencies](/assets/projects/azure-devops-beyond-delivery/solution-dependencies.webp)](/assets/projects/azure-devops-beyond-delivery/solution-dependencies.webp)

*Identifying relationships with other business solutions provides a starting point for understanding the wider impact of proposed changes.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

For example, a proposed change to loyalty points could have implications for customer communications, store operations, e-commerce, financial reconciliation and reporting.

Having these relationships documented provides a useful starting point for change impact assessment, although it does not replace more detailed business and technical analysis.

## Understanding the Pipeline of Change

Another question I wanted to explore was whether it was possible to see all the initiatives associated with a particular solution, rather than having to navigate through individual project records.

Using solution references and native Azure DevOps queries, I created a solution-specific view of projects and initiatives.

[![Solution initiative pipeline](/assets/projects/azure-devops-beyond-delivery/solution-initiative-pipeline.webp)](/assets/projects/azure-devops-beyond-delivery/solution-initiative-pipeline.webp)

*A solution-specific view of ongoing and proposed initiatives, providing visibility of change beyond the original implementation project.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

In the Northbridge Retail example, the original loyalty implementation remains in Delivery, whilst a subsequent initiative to introduce advance points expiry notifications is at the Discovery stage.

The intention is that the same view could provide visibility of previous, ongoing and proposed initiatives as the solution evolves.

The subsequent initiative also references an existing approved and baselined business requirement relating to loyalty points expiry.

[![Solution subsequent initiative](/assets/projects/azure-devops-beyond-delivery/solution-subsequent-initiative.webp)](/assets/projects/azure-devops-beyond-delivery/solution-subsequent-initiative.webp)

*A subsequent initiative builds upon existing business requirements and solution knowledge, rather than starting the analysis from scratch.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

This allows the analysis to build upon existing business knowledge without having to duplicate the original requirement.

## Managing Operational Defects and Risks

Once a solution becomes operational, not every piece of work affecting it will necessarily form part of a project.

Defects may be identified through everyday business operations, whilst existing risks may need to be monitored beyond the closure of the initiative that originally identified them.

I wanted to retain visibility of these items without mixing operational defects into the development backlog of individual projects.

Using native work items, Area Paths, tags and queries, I created a separate operational defect view for the solution.

[![Solution operational defects](/assets/projects/azure-devops-beyond-delivery/solution-operational-defects.webp)](/assets/projects/azure-devops-beyond-delivery/solution-operational-defects.webp)

*A dedicated operational defect view provides visibility of issues affecting a solution independently of individual delivery projects.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

The two fictional defects in this example retain relationships to existing business requirements and test cases. This provides a starting point for understanding the expected behaviour, assessing the business impact and identifying potential regression testing requirements.

The solution page also provides access to its associated risks, assumptions, issues and dependencies.

## Maintaining the Bigger Picture

What I found particularly useful was the ability to bring several different perspectives together within a single solution page:

- Business and technical ownership.
- Business capabilities, requirements and rules.
- Supporting business processes.
- Relationships with other solutions.
- Previous, ongoing and proposed change.
- Operational defects and risks.

The Northbridge Retail example demonstrates how this information can be organised and connected within Azure DevOps. The business delivery and operational scenarios are simulated, and the wider loyalty solution remains in development.

There are limitations to this approach. Solution documentation, capability status and relationships still need to be maintained, and the quality of the query results depends upon consistent classification of work items. Azure DevOps does not automatically determine the impact of a proposed change.

Nevertheless, bringing this information together provides a useful foundation for future business analysis and ongoing solution management, rather than allowing valuable knowledge to become fragmented when projects finish.

Having established these connections, my next question was whether I could make the process of producing and maintaining requirements traceability more efficient.

---

[← Connecting Requirements to Delivery](../connecting-requirements-to-delivery/) · [Project Overview](../) · [Automating Requirements Traceability →](../automating-requirements-traceability/)

---

© 2026 Carl Patten. All rights reserved.
