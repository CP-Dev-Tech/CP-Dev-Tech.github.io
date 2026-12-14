---
title: Learning & Build Notes | Carl Patten MBCS
description: Practical notes on the tools and methods used to build Carl Patten's portfolio and delivery frameworks.
---

# Learning & Build Notes

One of the reasons I started this portfolio was to give myself the opportunity to try different approaches to familiar business problems and learn from the results.

These notes capture some of the techniques I have found useful along the way, including where things did not work quite as I expected. They are not intended to be software tutorials, but a record of experience I can draw on in future projects.

## GitHub, Markdown and Version Control

I use Git and GitHub to manage changes to my portfolio and supporting documentation. Markdown gives me a relatively simple way to organise the information without needing to build each page from scratch.

While developing the GuitarTabs showcase, I started using a more controlled approach to updating the website. I make changes on a separate Git branch, edit the content in Visual Studio Code and preview it locally using Jekyll. Once I am happy with the changes, I can commit them, review them through a pull request and merge them into the published website. I then check the live pages.

I have continued using this approach for Beyond Delivery. Being able to work on a whole new section of the website without affecting what visitors can see has made the process much easier to manage.

## AI-assisted solution development

GuitarTabs gave me an opportunity to explore whether I could develop a working application with the help of generative AI, starting with a problem I wanted to solve for myself.

I used ChatGPT to help translate requirements into technical approaches, generate code, investigate defects and suggest corrections. My role was to define what the application needed to do, make design decisions, review the proposed solutions and test whether they met my requirements.

The process was rarely as simple as describing a requirement and accepting the first result. It often took several iterations to get the behaviour I wanted. I found that clear examples and specific feedback were particularly useful when something did not work as expected.

The experience reinforced something familiar from business analysis: a solution that runs is not necessarily a solution that meets the requirement.

[View the Guitar Tabs case study →](/projects/guitar-tabs/)

## Testing, validation and regression

While working on GuitarTabs, I found that changes to chord diagrams, fingering colours and musical notation could affect parts of the application that had previously worked. Fixing one problem sometimes introduced another.

I used representative test files to repeat checks of notation alignment, multiple measures, chord diagrams and print output. I also used a custom beat-checking utility to identify potential timing inconsistencies in AlphaTex notation.

Beyond Delivery introduced a different kind of validation. I needed to check not only whether individual functions worked, but whether approval evidence was retained, information was protected after approval and relationships remained available as records moved through their lifecycle.

Both projects reminded me of the value of checking the effects of a change beyond the immediate problem, particularly where several functions depend on the same configuration or logic.

## Working With Native Functionality

When I started exploring Azure DevOps beyond delivery, I wanted to see how far I could get using the functionality already available to me, without introducing additional subscriptions or extensions.

Some of the problems I was trying to solve could be addressed by combining existing features, such as work item relationships, queries, repositories and the Wiki. Others, particularly requirements traceability reporting, needed additional scripting.

I also found limitations in forward delivery forecasting and access to full Test Plans functionality. The exercise helped me distinguish between a genuine need for another tool and a problem that could be addressed by using an existing tool differently.

## REST APIs and PowerShell

While configuring Azure DevOps, I encountered situations where the browser interface did not provide the flexibility I needed. This led me to explore the Azure DevOps REST API, using PowerShell to retrieve configuration, make targeted changes and compare the results with the original settings.

I also used scripts to create and verify relationships between existing work items. For smaller batches, I found that native bulk editing was sometimes a simpler option.

What I found particularly useful was the ability to inspect the existing configuration before changing it, retain a copy and check what had actually changed afterwards. This gave me a more repeatable approach without having to rely entirely on manual checks in the browser.

## Version Control Beyond Software

I had originally thought of Git primarily as a way of managing code and website content. Beyond Delivery gave me an opportunity to apply the same principles to business process diagrams.

I used an Azure DevOps repository to retain editable Visio models and their PDF equivalents, keeping proposed revisions separate from the current published version. Business approval records identified the specific revision being approved, while the repository retained the history of changes.

One important distinction was that approval of a proposed process did not mean it was ready to become the current operational process. Publication still depended on checking the relevant implementation and acceptance evidence. In the fictional Northbridge Retail example, those delivery and acceptance outcomes were simulated, and some publication checks remained procedural rather than automated.

[Explore Managing Business Processes →](/projects/azure-devops-beyond-delivery/managing-business-processes/)

## Automating Repeatable Activities

Rather than maintain a separate requirements traceability spreadsheet by hand, I wanted to see whether the information already held in Azure DevOps could be used to generate one.

With PowerShell and the ImportExcel module, I developed reporting scripts that retrieve work items and their relationships and produce an Excel workbook and traceability diagrams. An Azure DevOps pipeline provides a browser-based way to run the reports once the local reporting agent has been started.

The reports can highlight potential gaps, but a missing link still needs to be interpreted in the context of the requirement and its stage in the lifecycle. Equally, the presence of a link does not establish that a test has passed or that a requirement is fully covered.

For me, the value of automation here is reducing the time spent collecting information, leaving more time to review it and decide what needs attention.

[Explore Automating Requirements Traceability →](/projects/azure-devops-beyond-delivery/automating-requirements-traceability/)

## Visualising Relationships With Mermaid

Mermaid provides a way to describe diagrams using text. I used it in Azure DevOps Wiki pages to explore how business, solution and requirements relationships could be presented visually.

I found that automatically generating a diagram was only part of the challenge. Once too many work items appeared together, the result became difficult to read. I refined the diagrams to show selected forward and reverse relationships, distinguish contextual links, provide clickable references and explain where information had been omitted.

This was a useful reminder that a visualisation should help someone answer a question, rather than simply display everything that is available.

## Project template and supporting materials

I created an Excel-based project template to bring the Power BI Delivery Framework into a practical working format, supported by how-to guides and stakeholder questionnaires.

My intention was to provide a starting point for future projects rather than recreate the same materials each time. The template can be adapted to suit the needs of an individual project.

[Explore Delivery Frameworks →](/delivery-frameworks/)

## Python and repeatable work

I used Python to help generate some of the guides and questionnaires for the Power BI project template. I review the resulting material against the framework to check that it remains consistent with the source.

This gave me another opportunity to explore where scripting can reduce repetitive work while retaining human review of the result.

## What comes next

I will continue adding notes when a project introduces a useful technique, a different way of approaching a problem or a lesson I would like to carry into future work.

The intention is to capture practical experience that can be reused, rather than document every tool or implementation detail.

<div style="
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  flex-wrap: wrap;
  margin-top: 28px;
  padding-top: 20px;
  border-top: 5px solid #eaecef;
">

  <div>
    © 2026 Carl Patten. All rights reserved.<br>
    <a href="mailto:carlpatten@synapex.co.uk">carlpatten@synapex.co.uk</a>
  </div>

  <div style="
    display: flex;
    align-items: center;
    gap: 14px;
    flex-wrap: wrap;
  ">
    <img src="/assets/branding/agileba-practitioner.png"
         alt="AgileBA Practitioner certification badge"
         style="max-height: 48px; width: auto;">

    <img src="/assets/branding/certified-in-cybersecurity-cc.png"
         alt="ISC2 Certified in Cybersecurity (CC) certification badge"
         style="max-height: 48px; width: auto;">

    <!--
    <img src="/assets/branding/badge-3.png"
         alt="Credential 3"
         style="max-height: 48px; width: auto;">
     -->
  </div>

</div>

