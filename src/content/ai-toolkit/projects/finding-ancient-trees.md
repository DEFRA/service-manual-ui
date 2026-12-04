---
title: Finding ancient trees
caption: Our projects
description: A lab tested whether maps from the 1800s and modern laser data can show where England's oldest trees might be.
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
  - text: Finding ancient trees
supportBox:
  title: Reuse this work
  description: Get in touch if your team works with old maps or needs to find features on them.
  items:
    - 'Email: <a href="mailto:AICapabilityAndEnablement@defra.gov.uk?subject=Ancient%20trees%20lab" class="govuk-link">AICapabilityAndEnablement@defra.gov.uk</a>'
---

<div class="govuk-inset-text">
  <p class="govuk-body govuk-!-margin-bottom-0">This was an experiment. It tested whether AI could help.</p>
</div>

<h2 class="govuk-heading-m">The problem</h2>

<p class="govuk-body">England may have up to 2 million ancient and veteran trees. Nature recovery teams need to know where they are, so they can protect them.</p>

<p class="govuk-body">The Woodland Trust's Ancient Tree Inventory records about 1 in 10 of them. Volunteers add most of the records.</p>

<h2 class="govuk-heading-m">What was built</h2>

<p class="govuk-body">A lab with Defra's nature recovery team and Natural England tested a new way to find these trees. The method:</p>

<ul class="govuk-list govuk-list--bullet">
  <li>finds tree symbols on maps from the 1800s</li>
  <li>lines each old map up with today's maps, to within 0.4 to 2.4 metres</li>
  <li>tells tree symbols apart from other marks on the map</li>
  <li>matches each old tree to a tree in today's laser height data, taken from the air</li>
  <li>ranks today's trees by how likely they are to be veterans, using their size and what is around them</li>
</ul>

<p class="govuk-body">Each county was mapped from its own starting line, so every map sheet has to be turned to fit. The method does this without a person picking points by hand.</p>

<p class="govuk-body">It does not use a language model. It matches symbols against examples, and ranks trees with a simple score that people can read.</p>

<h2 class="govuk-heading-m">What it does not do</h2>

<p class="govuk-body">It cannot prove a tree is a veteran. Only a visit on the ground can do that. The ranked list shows people where to look first. Defra and Natural England agreed at the start that this was still useful.</p>

<p class="govuk-body">A person can check each tree by eye against aerial photos.</p>

<p class="govuk-body">There is no screen for people to use yet.</p>

<h2 class="govuk-heading-m">What it found</h2>

<p class="govuk-body">The method was built on maps of Derbyshire, Herefordshire and Somerset. It was tested on Gloucestershire, then on Leicestershire.</p>

<ul class="govuk-list govuk-list--bullet">
  <li>It found 91% of tree symbols on the old maps. The target was 90%.</li>
  <li>Known veteran trees were 3 to 12 times more likely to be on its list than at random places.</li>
  <li>In Gloucestershire, about 5 in every 100 trees on the full list were known veterans. At the top of the ranked list, it was 12 to 13 in every 100.</li>
  <li>In Leicestershire, the top of the ranked list had 10 to 14 known veterans in every 100.</li>
  <li>The size of a tree's crown, the spread of its branches, was the strongest clue.</li>
</ul>

<p class="govuk-body">In Gloucestershire, 3 in 4 recorded veterans still show up as a tree in today's data. The rest have gone, or merge with the trees around them.</p>

<h2 class="govuk-heading-m">Where it has got to</h2>

<p class="govuk-body">The lab has finished. The code is ready to hand over to Defra. It can run on the Data Analytics and Science Hub (DASH), the Defra group's data platform.</p>

<p class="govuk-body">The lab suggests an 8-week discovery next. It would find out who would act on the results, such as tree officers and Natural England advisers. It would also agree who owns the results, and who can see where the trees are. Defra decides what happens next.</p>

<h2 class="govuk-heading-m">What other teams could reuse</h2>

<ul class="govuk-list govuk-list--bullet">
  <li>Lining up old maps with today's maps. This could help anyone looking for old hedgerows, ponds or land use.</li>
  <li>Reading symbols off old maps. Finding a new feature needs example symbols and some marked-up map sheets to test against.</li>
  <li>Testing against a record that is not complete. The lab compared how often known trees were on its list with how often they were at random places.</li>
  <li>Using a score to show field staff where to look first.</li>
</ul>

<p class="govuk-body">To pick this up, a team would need:</p>

<ul class="govuk-list govuk-list--bullet">
  <li>a data platform such as DASH</li>
  <li>the code and its guidance</li>
  <li>the old maps</li>
  <li>the Environment Agency's laser height data, which is free</li>
</ul>

<p class="govuk-body">Data taken from Defra's historic maps may have limits on sharing. Check the licence first.</p>
