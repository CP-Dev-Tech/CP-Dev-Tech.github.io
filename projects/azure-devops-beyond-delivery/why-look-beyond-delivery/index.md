---
title: Why Look Beyond Delivery? | Azure DevOps – Beyond Delivery
description: >-
  Exploring the challenges of managing business requirements,
  project approvals, process documentation and technology knowledge
  across separate tools throughout the project lifecycle.
---

# Why Look Beyond Delivery?

[← Project Overview](../) · [Understanding the Business →](../understanding-the-business/)

## The Challenge of Keeping Everything Connected

As a Business Analyst and Project Manager, I have worked with a
variety of tools to capture requirements, document business processes,
manage approvals and support technology delivery.

Individually, these tools generally do their jobs well. The difficulty
often comes from keeping the information in them connected.

A change to a business requirement might also affect a process
diagram, a development story, several test cases and an earlier
approval decision.

When these are held in different places, someone needs to know
where they are, understand the relationships between them and make
sure the relevant information is updated.

The more complex the project becomes, the more effort this can take.

It can also make some seemingly simple questions surprisingly
difficult to answer:

- Are we developing what the business actually approved?
- Which business processes will this change affect?
- Have all the requirements been considered during development and testing?
- Which version of a process diagram is current, and who approved it?
- If a requirement changes, what else needs to change?

Finding the answers should not require searching through several
document libraries, spreadsheets and email conversations.

Azure DevOps already provides a way to manage requirements through User Stories. However, a User Story is often the result of a much wider piece of business analysis.

The business needs, objectives, stakeholder requirements, scope, business rules and decisions that inform those stories may have been captured in a collection of separate documents.

What interested me was whether I could maintain that information alongside the User Stories, keeping the connection between what the business wants to achieve and what the development team is being asked to deliver.

## What Happens When a Project Finishes?

Projects are temporary, but the business processes and technology
solutions they introduce can remain in use for many years.

When a new initiative starts, understanding what is already in place
should be a starting point rather than a separate investigation.

Ideally, I would like to be able to find out:

- What an existing solution does and which business areas use it.
- Who owns the solution and its associated business processes.
- Which other systems and processes depend on it.
- Which business requirements and rules underpin its behaviour.
- What has already been delivered and what changes are planned.
- Which operational defects and risks are outstanding.
- Which risks the business has knowingly accepted.

If that information is difficult to find, Business Analysts can end
up spending time rediscovering knowledge that the organisation
already possesses.

I wanted to explore whether the work carried out during a project
could contribute more directly to the knowledge needed to support
future projects.

## Could Azure DevOps Do More?

Azure DevOps already provides ways to manage work, connect related
items, maintain documents, track changes and record their history.

Rather than introducing another tool, I wanted to see how far I
could extend those existing capabilities.

Could business requirements be managed alongside development
requirements? Could business stakeholders approve them without
needing to work with source code? Could process diagrams be
maintained in a dedicated repository while remaining accessible
through a business-friendly knowledge library?

And could the relationships between all this information be used
to generate a requirements traceability matrix, rather than
maintaining one separately in Excel?

I was not looking to replace every specialist tool used by a
Business Analyst or Project Manager. For example, I still wanted
to use Visio to create business process diagrams and Excel where
it made sense to present and analyse information.

The aim was to bring the information together and make it easier
to manage, not necessarily to create it all using the same tool.

## What I Wanted to Achieve

[![Comparison of fragmented business information and a connected approach using Azure DevOps](/assets/projects/azure-devops-beyond-delivery/fragmented-vs-connected-business-information.webp)](/assets/projects/azure-devops-beyond-delivery/fragmented-vs-connected-business-information.webp)

*The approach I wanted to explore was to keep the business analysis that informs delivery connected to the delivery work itself.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Conceptual illustration. Click the image to enlarge.
</p>

I identified eight practical objectives to guide the project.

| Objective | What I wanted to improve |
|---|---|
| Centralised business information | Reduce the need to search across separate documents and repositories. |
| Approval governance | Make it clear what was approved, by whom and when. |
| Requirements traceability | Follow business needs through to development, testing and acceptance. |
| Business process management | Maintain current process diagrams, approved revisions and their history. |
| Enterprise solution knowledge | Understand existing solutions, their capabilities and dependencies. |
| Ongoing solution management | Connect delivered, current and planned initiatives with operational defects and risks. |
| Business process ownership | Make it clear who is responsible for each business process. |
| Automated traceability reporting | Reduce manual spreadsheet maintenance and make potential coverage gaps and disconnected work items easier to identify. |

These objectives gave me a way to assess whether the approach was
worth pursuing.

Not everything needed to be automated, and not everything needed
to be managed in Azure DevOps. What mattered was whether the
approach made the information easier to find, understand, govern
and maintain.

The next step was to create a business environment in which I
could put these ideas into practice.

---

[← Project Overview](../) · [Understanding the Business →](../understanding-the-business/)

[Home](/) · [Projects](/projects/) · [Azure DevOps – Beyond Delivery](../)

---

© 2026 Carl Patten. All rights reserved.
