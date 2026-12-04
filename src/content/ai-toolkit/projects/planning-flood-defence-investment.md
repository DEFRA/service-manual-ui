---
title: Planning flood defences
caption: Our projects
description: The Thames Estuary flood programme waits up to 3 weeks for one answer from its models. A proof of concept tested a faster way.
layout: section
sectionTitle: Our projects
sectionNav: nav-ai-projects
customNav:
  - text: Home
    href: /
  - text: Deliver with AI
    href: /ai-toolkit/deliver-with-ai
  - text: Find a tool
    href: /ai-toolkit/tools
  - text: Use AI patterns
    href: /ai-toolkit/patterns
  - text: See our projects
    href: /ai-toolkit/projects
headerServiceName: AI digital toolkit
headerServiceUrl: /ai-toolkit
breadcrumbItems:
  - text: Digital Defra
    href: /
  - text: AI digital toolkit
    href: /ai-toolkit
  - text: Our projects
    href: /ai-toolkit/projects
  - text: Planning flood defences
supportBox:
  title: Reuse this work
  description: Get in touch if your team has large sets of model results that only a few people can read.
  items:
    - 'Email: <a href="mailto:AICapabilityAndEnablement@defra.gov.uk?subject=Flood%20defence%20investment%20planning" class="govuk-link">AICapabilityAndEnablement@defra.gov.uk</a>'
---

<div class="govuk-inset-text">
  <p class="govuk-body govuk-!-margin-bottom-0">This was an experiment. It tested whether AI could help.</p>
</div>

<h2 class="govuk-heading-m">The problem</h2>

<p class="govuk-body">The Thames Estuary programme protects 1.51 million people and £401 billion of property. It looks after about 3,200 assets along 330 kilometres of flood defences.</p>

<p class="govuk-body">The programme has to make the case for the next 15 years of spending.</p>

<p class="govuk-body">Specialists use models to plan this. The models predict when each asset will need repair or replacement over the next 100 years. They also predict the cost, the carbon and the risk.</p>

<p class="govuk-body">One question can take 3 weeks to answer. It takes a week to prepare the data and a week to run the model. Then it takes a week to read the results. Only a few specialists can do this work.</p>

<h2 class="govuk-heading-m">What was built</h2>

<p class="govuk-body">A proof of concept with the Environment Agency's flood and coastal risk management team. It has 2 linked tools.</p>

<h3 class="govuk-heading-s">1. Running the models faster</h3>
<p class="govuk-body">The first tool moves the existing model code to a cloud data platform. It runs many options and keeps the best ones. This part does not use AI.</p>
<p class="govuk-body">In the test it ran about 500 options for cost, carbon and how assets perform. It kept the best 40.</p>

<h3 class="govuk-heading-s">2. Asking questions in plain English</h3>
<p class="govuk-body">The second tool is a chat tool. An asset manager can ask, for example, for the best plan for one area.</p>
<p class="govuk-body">The tool looks up the answer in the model results. It explains the plan, the repairs it needs, the cost and carbon, and why it is best.</p>
<p class="govuk-body">It also shows the search it ran. A specialist can run the search again to check the numbers.</p>

<h2 class="govuk-heading-m">What it does not do</h2>

<p class="govuk-body">Specialists still make the decision. People still prepare the model inputs by hand.</p>

<h2 class="govuk-heading-m">What it found</h2>

<ul class="govuk-list govuk-list--bullet">
  <li>Running the models took about 80% less time. This is the only part that could be measured.</li>
  <li>Reading the results is faster too, but it is too early to say by how much.</li>
  <li>Asset managers can ask questions in plain English, instead of reading raw results.</li>
  <li>Specialists can now search the results directly, which they could not do before.</li>
  <li>More options can be tested, with less need for a few specialists.</li>
  <li>The business case gets evidence that can be traced back to the results.</li>
</ul>

<p class="govuk-body">Only 1 person from the programme has tried it so far. It has not been tested with asset managers yet.</p>

<h2 class="govuk-heading-m">Where it has got to</h2>

<p class="govuk-body">The proof of concept has finished. It is built on the Data Analytics and Science Hub (DASH), the data platform for the Defra group. The Environment Agency is discussing what happens next.</p>

<h2 class="govuk-heading-m">What other teams could reuse</h2>

<ul class="govuk-list govuk-list--bullet">
  <li>Asking plain English questions of large model results. Many teams have results that only a few people can read.</li>
  <li>Showing the search behind each answer, so people can check the numbers.</li>
</ul>

<p class="govuk-body">Two more ideas still need testing:</p>

<ul class="govuk-list govuk-list--bullet">
  <li>running and comparing many options, for other asset or spending plans</li>
  <li>answers that explain the reasons and trade-offs, as well as giving a number</li>
</ul>
