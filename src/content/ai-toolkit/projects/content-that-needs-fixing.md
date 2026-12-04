---
title: Finding content to fix
caption: Our projects
description: We are working with the Defra content team to find out-of-date pages, broken links and wording that has drifted.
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
  - text: Finding content to fix
supportBox:
  title: Follow this project
  description: Get in touch if your team looks after a large amount of published content.
  items:
    - 'Email: <a href="mailto:AICapabilityAndEnablement@defra.gov.uk?subject=Content%20quality%20checks" class="govuk-link">AICapabilityAndEnablement@defra.gov.uk</a>'
---

<div class="govuk-inset-text">
  <p class="govuk-body govuk-!-margin-bottom-0">This is an experiment. We are testing whether AI can help.</p>
</div>

<h2 class="govuk-heading-m">The problem</h2>

<p class="govuk-body">The Defra content team looks after about 35,000 GOV.UK pages. The team thinks up to half of them may no longer be needed, but no one has measured it.</p>

<p class="govuk-body">Pages may be duplicated, barely read, out of date or replaced by something newer. Out of date guidance is a legal risk. Checking it all by hand is not realistic.</p>

<p class="govuk-body">Two related problems come from the same place. Links from GOV.UK to council websites break when councils change their sites. The same terms are also written in different ways, and many are not in the style guides.</p>

<h2 class="govuk-heading-m">What we built</h2>

<p class="govuk-body">We built three tools. Each one checks pages or links and suggests what to do. A person reviews every suggestion in a simple app.</p>

<p class="govuk-body">There are 2 ways to use them. A content designer can check a list of pages or a topic. They can also check planned new content against what is already published.</p>

<h3 class="govuk-heading-s">1. Finding content to retire</h3>
<p class="govuk-body">This tool uses each page's content, its change history and how many people visit it. It flags pages that are:</p>
<ul class="govuk-list govuk-list--bullet">
  <li>duplicates: AI compares similar pages and suggests merging them, linking them or keeping them apart</li>
  <li>barely used: few visits, and people do not stay</li>
  <li>out of date: no real update in over 2 years, or wording that has gone stale, such as a deadline that has passed</li>
  <li>possibly replaced: fixed rules look for warning signs, such as the word 'withdrawn'</li>
</ul>
<p class="govuk-body">Fixing a link or a typo does not count as a real update.</p>

<h3 class="govuk-heading-s">2. Fixing broken links</h3>
<p class="govuk-body">For each broken link to a council service, the tool searches the web. It suggests up to 3 pages that match the council and the service. It does not use AI.</p>
<p class="govuk-body">It sorts each problem into one of 3 groups: replace the link, ask the council to fix it, or check it by hand.</p>

<h3 class="govuk-heading-s">3. Spotting terms written in different ways</h3>
<p class="govuk-body">AI finds terms written in different ways across Defra guidance. The tool checks what the Defra and GOV.UK style guides say. Then it drafts a style guide entry, with quotes from the pages as evidence.</p>

<h2 class="govuk-heading-m">What it does not cover</h2>

<p class="govuk-body">Nothing is changed, removed or unpublished by the tools. Every suggestion goes to a content specialist, who accepts it, rejects it or changes it.</p>

<p class="govuk-body">The tools do not write or change pages.</p>

<h2 class="govuk-heading-m">What we found</h2>

<p class="govuk-body">In 342 trade guidance pages:</p>
<ul class="govuk-list govuk-list--bullet">
  <li>222 pairs of pages were similar, but only 1 pair was likely to be a true duplicate</li>
  <li>151 pages may be out of date, and some were last updated in 2011</li>
  <li>56 pages had wording about dates or deadlines to check</li>
</ul>

<p class="govuk-body">For council links, the tool found about 350 broken or missing links to dog fouling pages. It suggested replacements for each one. Some suggestions pointed to the council next door, so a person needs to check them.</p>

<p class="govuk-body">In 1,565 pages, 224 terms were written in different ways. For example, 'environmental permit' was written 12 ways. 189 of these terms are not in either style guide. The tool drafted 190 style guide entries.</p>

<h2 class="govuk-heading-m">Where it has got to</h2>

<p class="govuk-body">We are about to test the results with subject matter experts. The tools run on the Data Analytics and Science Hub (DASH), the data platform for the Defra group.</p>

<h2 class="govuk-heading-m">How we will know it works</h2>

<p class="govuk-body">We test the suggestions against examples where we already know the right answer. We measure:</p>

<ul class="govuk-list govuk-list--bullet">
  <li>how often the suggestions are right, and how often they are wrong</li>
  <li>whether a content designer can see why each one was made</li>
  <li>how much time it saves</li>
  <li>whether the same approach would work for other content teams</li>
</ul>

<h2 class="govuk-heading-m">What other teams could reuse</h2>

<ul class="govuk-list govuk-list--bullet">
  <li>Sorting change notes, so teams can see when a page was last really updated.</li>
  <li>The terms check. It could help any team that keeps a style guide or glossary.</li>
  <li>The link search. It could suit any service that links to councils or partners.</li>
  <li>Prompts that ask for evidence. AI flags a problem only when the text itself shows it, which cuts false alarms.</li>
  <li>The review apps. Experts can search, filter and act on results without reading code or data tables.</li>
  <li>Checking only pages that have changed. This keeps the cost of running the check again low.</li>
</ul>

<p class="govuk-body">To pick this up, a team would need:</p>

<ul class="govuk-list govuk-list--bullet">
  <li>access to the content tables on DASH, or a copy of the pages they want to check</li>
  <li>access to an AI model</li>
  <li>someone who can change the prompts and limits to suit their content</li>
  <li>subject matter experts to review the results</li>
</ul>

<h2 class="govuk-heading-m">What comes later</h2>

<p class="govuk-body">If the tests work, we turn what we learn into patterns other teams can pick up. That includes content teams in other organisations across the Defra group.</p>
