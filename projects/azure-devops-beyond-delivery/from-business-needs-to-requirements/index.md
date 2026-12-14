---
title: From Business Needs to Requirements | Azure DevOps – Beyond Delivery
description: >-
  Exploring how Azure DevOps can support business analysis,
  progressive requirements development and the connection
  between business objectives and solution delivery.
---

# From Business Needs to Requirements

[← Understanding the Business](../understanding-the-business/) · [Project Overview](../) · [Governance and Approvals →](../governance-and-approvals/)

Understanding how a business operates and the technology it already uses provides a useful starting point for any new initiative. The next challenge is capturing what the business wants to achieve and developing that understanding into requirements that can inform the delivery of a solution.

I wanted to explore whether this work could be managed within Azure DevOps rather than maintaining separate documents and spreadsheets alongside it.

## Starting with the Business Need

Before considering what a solution might look like, I wanted somewhere to capture why an initiative was needed, what the business expected to achieve and what value it might deliver.

I introduced a Project Definition to bring this information together. It provides a single reference for the initiative, including its business context, scope, expected outcomes and, as the analysis progresses, the proposed solution approach.

I also wanted the Project Definition to evolve throughout the project lifecycle, rather than expecting all the information to be available at the beginning.

During Discovery, the emphasis is on understanding the business need, intended outcomes, context and scope. As the initiative progresses into Analysis & Design, greater emphasis is placed on evaluating solution options, establishing the preferred approach and defining how the solution will be operated and supported.

This allows information to develop as understanding grows, with different information requirements at each stage of the project lifecycle. How that progression is governed through reviews, approvals and stage gates is something I explore in the next chapter.

For Northbridge Retail, the starting point was the opportunity to introduce a consistent customer loyalty experience across its physical stores and online sales channels.

[![Northbridge Retail Project Definition](/assets/projects/azure-devops-beyond-delivery/project-definition.webp)](/assets/projects/azure-devops-beyond-delivery/project-definition.webp)

*The Project Definition keeps the business need, intended outcomes, expected value and related project records together as the initiative progresses.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

## Building the Business Picture

There is often a considerable amount of business analysis that takes place before a User Story is written.

Understanding business opportunities, identifying stakeholders, establishing objectives and exploring expected benefits all help shape what eventually needs to be delivered.

Rather than maintaining this information in separate documents, I introduced Business Artefacts as individual records that could be linked to the initiative and to other relevant information.

[![Northbridge Retail Business Artefacts](/assets/projects/azure-devops-beyond-delivery/business-artefacts.webp)](/assets/projects/azure-devops-beyond-delivery/business-artefacts.webp)

*Business objectives, opportunities, stakeholders and expected benefits can be maintained as individual records within Azure DevOps, rather than dispersed across separate documents and spreadsheets.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

I also brought risks, assumptions, issues and dependencies into the same environment. This allowed them to be recorded alongside the business requirements and linked to the areas of the initiative they might affect.

## Connecting Requirements to Business Objectives

One of the things I wanted to retain was the relationship between a requirement and the reason it existed.

For example, Northbridge Retail wanted to provide a consistent customer experience across its sales channels. Supporting that objective was a need to identify existing customers consistently and avoid creating duplicate customer records.

By maintaining business objectives and requirements as individual, connected records, it becomes easier to understand why a requirement exists and what other information might need to be considered if it changes.

It also provides a useful starting point for assessing the impact of proposed changes.

## Developing Requirements as Understanding Grows

Requirements are rarely fully understood at the beginning of an initiative.

During Discovery, a high-level requirement may be sufficient to establish what the business needs. As conversations take place, processes are explored and business rules become clearer, that same requirement can be developed in more detail.

I wanted to support this progression without creating a new set of requirements at each stage or losing the relationships already established.

The approach I developed allows an existing Business Requirement to progress from high-level to detailed, retaining its identity, business rationale, ownership, priority and relationships.

[![Detailed Business Requirement – Customer identification and matching](/assets/projects/azure-devops-beyond-delivery/business-requirement.webp)](/assets/projects/azure-devops-beyond-delivery/business-requirement.webp)

*An individual business requirement retains its business rationale, ownership, priority and relationships as it develops from initial discovery into detailed analysis.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

Business rules can also be maintained independently where they need to be referenced by multiple requirements. This helps avoid repeating the same business policy in several places, particularly where a future change could affect more than one part of a solution.

## Preparing for Delivery

As the analysis develops, it becomes possible to consider alternative solution approaches, assess how well they meet the business needs and identify any constraints or dependencies.

An equally important part of this work is establishing how the business will determine whether its requirements have been satisfied.

I included Business Acceptance Criteria within each detailed Business Requirement, providing a reference for subsequent solution design and user acceptance testing.

[![Business Acceptance Criteria – Customer identification and matching](/assets/projects/azure-devops-beyond-delivery/business-acceptance-criteria.webp)](/assets/projects/azure-devops-beyond-delivery/business-acceptance-criteria.webp)

*Business acceptance criteria establish what the business expects to achieve, providing a reference for subsequent solution design and user acceptance testing.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">
Click the image to enlarge.
</p>

This approach was not intended to replace User Stories. Azure DevOps already provides a way of managing detailed solution requirements through User Stories, and I wanted to retain that capability.

What I wanted to achieve was a better connection between those User Stories and the business analysis that informs them.

Whilst bringing this information together makes it easier to navigate and maintain, it does not remove the need for stakeholder engagement, effective analysis or professional judgement. Nor does creating relationships between records automatically guarantee that every business need has been addressed.

The next question was how I could manage the review and approval of this information, whilst allowing it to develop as the initiative progressed.

---

[← Understanding the Business](../understanding-the-business/) · [Project Overview](../) · [Governance and Approvals →](../governance-and-approvals/)

---

© 2026 Carl Patten. All rights reserved.
