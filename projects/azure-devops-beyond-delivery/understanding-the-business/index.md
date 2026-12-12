---
title: Understanding the Business | Azure DevOps – Beyond Delivery
description: >-
  Exploring how business functions, technology solutions, ownership
  and organisational knowledge can be brought together within
  Azure DevOps to support business analysis and change impact assessment.
---

# Understanding the Business

[← Why Look Beyond Delivery?](../why-look-beyond-delivery/) · [Project Overview](../) · [From Business Needs to Requirements →](../from-business-needs-to-requirements/)

## Creating a Business to Work With

Before I could explore how Azure DevOps might support an entire
project lifecycle, I needed a business to work with.

I could have created a standalone project and populated it with
some example requirements and User Stories. However, that would
not have helped me explore how projects relate to the wider
business, its existing processes and the technology it already uses.

Instead, I created Northbridge Retail, a fictional UK fashion
and lifestyle retailer with 75 stores, an e-commerce website,
online marketplaces, a head office and a central distribution centre.

This gave me a business environment with enough complexity to
explore some of the challenges a Business Analyst might encounter
when working across different business areas and technology solutions.

The intention was not to design an entire retail business, but
to establish enough context to make the examples meaningful.

## Understanding How the Business Operates

When starting a new project, one of the first things I want to
understand is how the business operates and who is responsible
for what.

For example, introducing a customer loyalty programme might
initially appear to be a Marketing initiative. However, it could
also affect Retail Operations, Digital Commerce, Customer Services,
Finance, Data and Analytics, and IT.

Each area may have different requirements, concerns and
responsibilities.

I created a Business Functions register within the Azure DevOps
Wiki to provide a starting point for understanding those
responsibilities.

[![Northbridge Retail business functions register](/assets/projects/azure-devops-beyond-delivery/northbridge-business-functions.webp)](/assets/projects/azure-devops-beyond-delivery/northbridge-business-functions.webp)

*Documenting business functions and their responsibilities provides a useful starting point for identifying stakeholders and understanding who might be affected by a proposed change.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

A register like this does not replace conversations with the
business or the need to identify individual stakeholders.
It does, however, provide a useful starting point that can be
reused across projects.

It also gives me a consistent way to identify which business
areas are responsible for particular processes and solutions.

## Understanding the Technology Landscape

Understanding the business is only part of the picture.
I also need to understand the technology that supports it.

A change that appears relatively straightforward from a business
perspective may have implications for several existing systems.

For example, a customer registering for a loyalty programme in
a retail store may need to be recognised when they subsequently
shop online. That information may also be needed by Customer
Services, Marketing and reporting systems.

Knowing which solutions are involved and how they relate to
one another helps me ask the right questions before requirements
are handed over to a development team.

I created a high-level view of Northbridge Retail's technology
landscape using a diagram rendered directly within the Azure
DevOps Wiki.

[![Northbridge Retail enterprise architecture landscape](/assets/projects/azure-devops-beyond-delivery/northbridge-enterprise-architecture.webp)](/assets/projects/azure-devops-beyond-delivery/northbridge-enterprise-architecture.webp)

*Understanding how existing technology solutions fit together helps identify which systems might be affected by a proposed change.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

The diagram is intentionally high-level. Its purpose is to
help people understand the relationships between solutions,
rather than describe every technical interface or how each
application has been implemented.

The screenshot shows the landscape as it evolved during the
case study, with Customer Loyalty Management identified as
a solution in development.

This is an illustrative technology landscape for a fictional
business, not the architecture of a live retail organisation.

## Giving Business Knowledge a Home

One distinction I wanted to make was between a technology
platform and the business solutions it supports.

A single application might support several different business
capabilities, each with different owners, requirements,
processes and planned changes.

Simply knowing which applications an organisation uses does
not necessarily tell me what the business can do with them
or who is responsible for those capabilities.

To address this, I created a Solution Register alongside
the existing application landscape.

[![Northbridge Retail solution register showing ownership and lifecycle status](/assets/projects/azure-devops-beyond-delivery/northbridge-solution-register.webp)](/assets/projects/azure-devops-beyond-delivery/northbridge-solution-register.webp)

*The solution register provides a single place to find existing and emerging solutions, who is responsible for them and their current lifecycle status.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

Each solution has its own reference, a business owner function,
a technical owner function and a lifecycle status.

The idea is that more detailed information about a solution
can be maintained as it becomes available, rather than being
scattered across the projects that introduced or changed it.

I also wanted to avoid creating another source of information
that would need to be reconciled with everything else.

The Wiki provides a place for people to read and navigate
business knowledge, while structured requirements, approvals,
risks and delivery activities can be managed as work items
within the same Azure DevOps project.

There is still a responsibility to keep the Wiki information
up to date. Bringing information together does not automatically
ensure that it remains accurate.

However, having an established place for that information
makes it clearer where it should be maintained and where
someone should look for it.

## Starting a New Initiative

With this business context in place, I needed an example
initiative to explore the rest of the project lifecycle.

I chose the introduction of a customer loyalty programme.

It provided an opportunity to explore business objectives,
stakeholder requirements, business rules, process changes,
solution options, integrations, approvals, development and
testing across several business areas.

It also allowed me to consider how the knowledge created
during the project could be retained and reused when
subsequent changes were proposed.

The loyalty programme itself was not the focus of the case
study. It was a way of exploring whether the approach I had
developed could support the work of a Business Analyst
throughout a project and beyond.

The next step was to establish what the business wanted
to achieve and begin translating that into requirements.

---

[← Why Look Beyond Delivery?](../why-look-beyond-delivery/) · [Project Overview](../) · [From Business Needs to Requirements →](../from-business-needs-to-requirements/)

---

© 2026 Carl Patten. All rights reserved.
