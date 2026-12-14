---
title: Automating Requirements Traceability | Azure DevOps – Beyond Delivery
description: >-
  Exploring how existing Azure DevOps relationships can support automated requirements traceability, exception reporting and change impact assessment.
---

# Automating Requirements Traceability

[← Managing Solutions Beyond Project Closure](../managing-solutions-beyond-project-closure/) · [Project Overview](../) · [What Worked and What Didn't →](../outcomes-and-lessons-learned/)

## The Challenge of Maintaining Traceability

Connecting business requirements to delivery and testing is one thing. Maintaining a clear view of those connections as a project evolves is another.

A Requirements Traceability Matrix (RTM) can help identify whether business requirements have been addressed by delivery activities and whether appropriate validation has been planned. However, when the matrix is maintained separately from the requirements, stories and test cases themselves, keeping it up to date can become a considerable task.

I wanted to explore whether the relationships I was already maintaining in Azure DevOps could be used to generate that information automatically, rather than asking the Business Analyst to maintain another document alongside the project.

## Generating Traceability from Existing Relationships

I developed a reporting capability using an Azure DevOps pipeline to retrieve existing work items and their relationships and generate an Excel workbook. Reports can be produced for an individual initiative, a selected work item or across the project for exception analysis.

The project-wide report below includes 82 work items and 369 relationships, including links at the boundary of the reporting scope. It provides a starting point for understanding coverage and investigating potential gaps.

[![Project-wide traceability report overview](/assets/projects/azure-devops-beyond-delivery/traceability-report-overview.webp)](/assets/projects/azure-devops-beyond-delivery/traceability-report-overview.webp)

*An automatically generated project-wide traceability report that distinguishes potential gaps from relationships not yet expected at the current stage of an initiative.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

The integrated matrix brings business objectives, requirements, delivery activities and planned validation together in one view. The example below has been filtered to three business requirements, with selected columns displayed to make the relationships easier to follow. Links in the workbook allow the analyst to return directly to the original work items.

[![Integrated requirements traceability matrix extract](/assets/projects/azure-devops-beyond-delivery/integrated-requirements-traceability-matrix.webp)](/assets/projects/azure-devops-beyond-delivery/integrated-requirements-traceability-matrix.webp)

*An extract from the automatically generated Requirements Traceability Matrix, connecting business objectives, requirements, delivery activities and planned validation, with links back to the original work items.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

## Identifying Potential Gaps

One of the things I particularly wanted the report to do was help identify work that might otherwise be overlooked. This includes requirements without delivery or validation links, stories without business justification and orphaned work items.

Not every missing relationship is necessarily a problem. A high-level requirement still being developed may not yet be expected to have a test case or delivery story. I wanted the report to recognise this distinction rather than present every missing link as a failure.

[![Coverage summary with potential gaps and developing coverage](/assets/projects/azure-devops-beyond-delivery/traceability-coverage-summary.webp)](/assets/projects/azure-devops-beyond-delivery/traceability-coverage-summary.webp)

*The automated coverage summary highlights potential traceability gaps while taking account of the current lifecycle stage of each initiative.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

In the Northbridge Retail example, the report identified 19 exception assessments. Eighteen related to coverage that could still be developing, while one was identified as a potential gap: a closed User Story for loyalty membership cancellation (#421) had no linked technical Test Case.

This was a known omission in the representative scenario, but the report identified it from the underlying relationships without needing a manually maintained list of exceptions. The analyst can review the explanation, consider the recommended action and open the affected work item directly.

[![Traceability exceptions with assessment classifications and recommended actions](/assets/projects/azure-devops-beyond-delivery/traceability-exceptions.webp)](/assets/projects/azure-devops-beyond-delivery/traceability-exceptions.webp)

*The exceptions report distinguishes potential traceability gaps from developing coverage, helping the Business Analyst prioritise investigations and identify potentially overlooked activities.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

## Looking Forward and Backward

A spreadsheet is useful for reviewing coverage across a project, but it is not always the easiest way to understand the impact of changing a particular requirement. I also wanted to explore whether the same information could be presented visually.

Using customer identification and matching (#377) as an example, I generated forward and reverse traceability diagrams and published them in the initiative Wiki. The diagrams below are shown in two sections each to make them easier to read.

### Forward Traceability

Looking forward helps identify which business rules, delivery activities and planned tests may need to be reviewed if a requirement changes. The diagrams also show associated risks and governance decisions, providing context for that assessment.

[![Forward traceability showing business rules and governance context](/assets/projects/azure-devops-beyond-delivery/forward-requirements-traceability-context.webp)](/assets/projects/azure-devops-beyond-delivery/forward-requirements-traceability-context.webp)

*Forward traceability showing the business rules, risks, dependencies and governance decisions associated with a selected business requirement.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

[![Forward traceability showing delivery and validation relationships](/assets/projects/azure-devops-beyond-delivery/forward-requirements-traceability.webp)](/assets/projects/azure-devops-beyond-delivery/forward-requirements-traceability.webp)

*Following a business requirement through its associated delivery activities, planned validation and governance decisions, helping to identify the potential impact of a proposed change.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

### Reverse Traceability

Looking backward helps answer a different question: why does this requirement exist? The reverse view connects the requirement to its governing initiative, business objectives and stakeholders, alongside relevant contextual information.

[![Reverse traceability showing stakeholders and governance context](/assets/projects/azure-devops-beyond-delivery/reverse-requirements-traceability-context.webp)](/assets/projects/azure-devops-beyond-delivery/reverse-requirements-traceability-context.webp)

*Reverse traceability showing the wider business context, stakeholders and governance considerations associated with a selected business requirement.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

[![Reverse traceability showing business objectives, initiative and defects](/assets/projects/azure-devops-beyond-delivery/reverse-requirements-traceability.webp)](/assets/projects/azure-devops-beyond-delivery/reverse-requirements-traceability.webp)

*Tracing a business requirement back to its original business objectives and governing initiative, while retaining visibility of associated risks, decisions and defects.*

<p style="color:#6B7280; font-style:italic; font-size:0.85em;">Click the image to enlarge.</p>

In the Azure DevOps Wiki, the coloured boxes link directly to the underlying work items. Dashed lines identify contextual relationships rather than evidence of coverage. This is particularly useful when investigating changes to existing solutions, where the wider context may include operational defects as well as the original business requirements.

## Making Reporting Part of Everyday Business Analysis

Once the reporting environment is set up and the local reporting agent is running, the Business Analyst can select the scope of a report and generate it through the Azure DevOps browser interface. The Excel workbook can then be downloaded and used to investigate the findings. Selected diagrams can also be published manually in the Wiki for future reference.

The reporting capability uses native Azure DevOps work item relationships and pipelines alongside custom reporting scripts. It is not an out-of-the-box RTM feature, but I was able to develop it without purchasing additional licences or extensions, using my existing environment. Routine report generation does not require AI assistance.

## Understanding the Limitations

The report is only as useful as the information and relationships maintained in Azure DevOps. A link to a Test Case does not demonstrate that every acceptance criterion is covered, that a test has been executed or that the business has accepted the solution. The Northbridge Retail delivery and acceptance outcomes are simulated; the reporting outputs and underlying work item relationships are genuine.

Although no orphan-related potential gaps were found in this dataset, I have not yet validated the detection of an actual orphaned record. The absence of reported gaps should not be interpreted as proof of complete traceability.

Reports reflect the work items visible to the reporting identity at the time of retrieval. The diagrams deliberately limit the number of displayed work items to keep them manageable, and the published Wiki views are point-in-time reports rather than automatically refreshed diagrams. The workbook provides more detail for investigation.

For me, the value of this approach is not that it removes the need for a Business Analyst to assess traceability. It removes much of the repetitive work involved in assembling the information, allowing more time to be spent understanding the relationships, investigating exceptions and assessing the impact of change.

---

[← Managing Solutions Beyond Project Closure](../managing-solutions-beyond-project-closure/) · [Project Overview](../) · [What Worked and What Didn't →](../outcomes-and-lessons-learned/)

---

© 2026 Carl Patten. All rights reserved.
