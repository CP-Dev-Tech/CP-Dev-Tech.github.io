---
title: What Worked and What Didn't | Azure DevOps – Beyond Delivery
description: >-
  Reflecting on the strengths, limitations and practical compromises
  of using Azure DevOps to support business analysis, governance,
  requirements traceability and the wider project lifecycle.
---

# What Worked and What Didn't

[← Automating Requirements Traceability](../automating-requirements-traceability/) · [Project Overview](../)

---

I started this exercise with a relatively simple question. Could Azure DevOps support more of the project lifecycle than I had typically seen it used for?

Much of the motivation came from my experience of business information being spread across Word documents, spreadsheets, SharePoint sites and delivery tools. Each served a purpose, but maintaining the connections between them often required considerable manual effort.

I wanted to see how much of that information could be brought together within an existing environment, without introducing another application or increasing subscription costs.

The Northbridge Retail exercise gave me an opportunity to explore that question across a representative project lifecycle.

## Bringing Business Information Together

One of the most useful outcomes was being able to manage business analysis artefacts alongside the delivery work they informed.

Business objectives, stakeholder requirements, business rules, scope, risks and decisions could be captured as structured information rather than being spread across separate project documents.

The combination of the Wiki, work items and repositories also provided somewhere to maintain knowledge that would remain useful beyond an individual project.

Business processes could be organised by business area, with identified ownership, approved versions and revision history. Solutions could have their own documentation describing their capabilities, dependencies and associated business processes.

By connecting this information to projects, requirements and operational defects, it became possible to explore the business and its technology landscape from several different perspectives without maintaining separate copies of the same information.

The benefit was not simply having everything in one application. It was being able to understand how the information related to other parts of the business.

## Making Governance More Meaningful

I was also interested in whether approvals could become part of the information management process rather than something recorded separately in emails or meeting minutes.

Azure DevOps allowed me to introduce formal business approvals, capture who approved information and when, and protect approved content from routine amendment.

Information could develop progressively as the analysis matured, with controlled amendments and further approvals when necessary.

Business process governance was particularly interesting. It was possible to associate an approval with a specific revision of a process model, retain its publication history and keep a proposed change separate from the current operational version.

There was still a need for human judgement. The existence of an approval does not establish that the underlying analysis is correct, and some governance activities still rely on people following agreed procedures.

However, bringing the information and its approval history together made the basis for decisions much easier to follow.

## Connecting the Entire Lifecycle

Requirements traceability was one of the main reasons for undertaking this exercise.

Using relationships between work items, I could connect business needs and requirements to detailed solution requirements, delivery activities, test cases and formal acceptance records.

Those connections could also be explored in reverse, helping to establish why a particular piece of work was undertaken and which business requirements it supported.

The solution library extended this principle beyond delivery. It provided a way to retain knowledge of existing capabilities while bringing together related initiatives, outstanding work, operational defects and risks.

Automating the Requirements Traceability Matrix was another important outcome. Instead of manually maintaining a separate spreadsheet, I could generate an Excel report and supporting diagrams from the information already held in Azure DevOps.

The reporting also highlighted potential gaps in traceability. In the representative example, it identified a User Story without a directly associated technical test case.

This is useful as a starting point for investigation, although the presence of relationships does not establish that every requirement or acceptance criterion has been adequately covered.

## Where Azure DevOps Fell Short

Having worked as both a Business Analyst and a Project Manager, I was interested in how well Azure DevOps could support delivery planning as well as business analysis.

There were several useful native capabilities. I could estimate work, review sprint capacity, identify resource over-allocation, visualise dependencies and monitor completed and outstanding effort.

Delivery Plans also provided a useful view of planned work across iterations, while velocity-based forecasting offered an indication of how a backlog might be distributed across future sprints.

However, I was unable to establish an integrated approach to delivery forecasting that met all of my project management needs.

Ideally, I would want to begin with high-level estimates during analysis and design, refine those estimates as developers reviewed the work, and establish an agreed delivery baseline.

As work progressed, I would then want to compare actual progress against that baseline and understand how changes in effort, resource availability or dependencies might affect the expected delivery date.

Although Azure DevOps provided useful information to support parts of this process, I did not establish a native way to bring them together into a reliable, automatically revised delivery forecast.

Managing original and revised delivery baselines, cross-initiative resource allocation and forecasting remain areas I would like to explore further.

Another limitation was access to the full functionality of Azure Test Plans. I could create test cases and establish relationships with business requirements and User Stories, but I did not have the additional licence needed to explore the complete test management and execution capabilities.

These are examples of where specialist tools or additional capabilities may still be appropriate.

## The Practical Compromises

Bringing these capabilities together required some initial configuration and a degree of ongoing information management.

Business process documentation, solution descriptions and ownership information still need to be maintained. Relationships between work items need to be created correctly, and some governance checks remain procedural rather than automatically enforced.

The automated traceability reporting also required a reporting pipeline and a locally hosted agent. Once configured, the reports could be requested through a browser without relying on AI or manually assembling spreadsheets.

For my intended use, this was an acceptable compromise, particularly as it avoided additional subscription and infrastructure costs.

There are also important boundaries to what this exercise demonstrated.

Northbridge Retail is a fictional organisation. The Azure DevOps configuration, work item relationships, reporting outputs and document publication activities are genuine, but the loyalty solution itself was not developed or deployed. Delivery progress, defect scenarios and business acceptance outcomes were simulated, and no actual solution tests were executed.

The governance controls were evaluated through representative scenarios in a non-production environment. Genuine separation of duties, comprehensive security assurance and complete requirements coverage were not established.

Similarly, although the reporting was designed to identify disconnected work items, its ability to identify a genuine orphaned item has not yet been demonstrated through a positive example.

These limitations do not prevent the approach from being useful, but they are important considerations before relying on it in a wider organisational environment.

## Would I Use This Approach Again?

Yes, particularly for projects where I need to maintain the connections between business needs, requirements, governance, delivery and longer-term solution knowledge.

I would not necessarily use every part of the approach on every project. A small change may require little more than a handful of requirements, delivery activities and appropriate acceptance evidence. A larger initiative may benefit from more structured analysis, formal stage approvals and governed process documentation.

The intention is to use the capabilities where they add value rather than introduce governance or documentation for its own sake.

I called this approach the Integrated Technology Management Framework (ITMF), primarily as a way of organising the capabilities and working practices I developed for my own use.

It is not intended to replace every specialist business analysis, project management or modelling tool.

What I found through this exercise was that Azure DevOps could support substantially more than the management of a delivery backlog.

It could provide a connected environment in which business knowledge, project decisions, requirements, delivery activities and ongoing solution changes could be understood together.

For me, that is the most valuable outcome of exploring Azure DevOps beyond delivery.

---

[← Automating Requirements Traceability](../automating-requirements-traceability/) · [Project Overview](../)

---

© 2026 Carl Patten. All rights reserved.
