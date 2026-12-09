---
title: "AI platform progress update: what we have built so far"
date: 2026-12-09
type: Blog post
author: Dan Roszkowski (Platform Technical Deployment Lead), Ramin Zarghany and Padget Avery (Forward Deployed Engineers)
summary: What the AI platform is for, what works today, and what has to happen before teams can use it for real.
---

In September, Steve Dickinson wrote about [our first 6 months](/ai-toolkit/whats-changed/six-months-of-the-ai-capability-and-enablement-team). Top of his list for what comes next was building an AI platform. It will help Defra keep up with demand for services that use AI.

We started building it in mid-September. This is our first update.

## Why Defra needs an AI platform

More Defra teams want to use artificial intelligence (AI) models and agents in their services. Today, each team works out the same things on its own:

- which models it can use
- how to create an agent
- how to set up cloud environments, secure networking and sign-in
- how to keep data safe and in the right place
- who pays

That is slow and costly, and every team does it differently.

^ The AI platform does this work once, for everyone. ^

A team asks for what it needs in a web portal styled like GOV.UK, and the platform sets it up safely, in a standard way.

The team still builds, runs and owns its service. The platform gives it shared capabilities from the AI Capability and Enablement team.

Keeping carbon and environmental impact low is part of the design. That means making sure teams use the most efficient models, and sharing infrastructure and resources where possible.

## Who it is for

The platform is for anyone who develops applications at Defra, or works on them. We designed it around the experience of developers and the other people who use it.

It gives self-service access to large language models (LLMs) in 2 ways:

- team access, usually for development teams building apps
- personal access, for anyone in Defra who needs secure access to a model, such as user researchers, data engineers and architects, or people doing research

We have started with user experience and app development teams. We expect to open personal access to more people.

## What we have built

We have built a self-service AI platform with a web portal. It follows the same principles as an internal developer platform (IDP).

<figure>
  <ol class="app-flow">
    <li class="app-flow__step"><strong class="app-flow__action">Sign in</strong> with a Defra account</li>
    <li class="app-flow__step"><strong class="app-flow__action">Try a model</strong> in less than 5 minutes</li>
    <li class="app-flow__step"><strong class="app-flow__action">Get team models</strong> in less than 2 minutes</li>
    <li class="app-flow__step"><strong class="app-flow__action">Connect an app</strong> in 10 minutes</li>
  </ol>
</figure>

Teams can set up, manage and promote their own dedicated models, all the way to production.

### Try a model on your own

A developer signs in with their Defra account and gets short-lived personal credentials. They can use these to try shared AI models and test ideas.

We call this the research tier. It gives people a secure, low-effort way to start with AI.

### Get models for your team

A team creates its own space in the portal, adds its members and asks for dedicated models. It can watch the automated setup, which takes less than 2 minutes.

Each team has its own credentials, usage limits and a 3-character service code. The code means usage and costs are linked to the right business service.

### Build and integrate in minutes

Teams use the model endpoints and credentials from the platform to add AI to their applications.

In 10 minutes, a team can securely connect its application to a Chat Completions API, or build its first chatbot and get real responses from an LLM.

This removes the usual barriers of infrastructure, security and setup. Teams can focus on solving business problems, not on building AI infrastructure.

### What else the portal does

The portal also has:

- a model catalogue, showing every AI model, including those not yet available and why
- dashboards for each team and environment, showing deployed models, resources and audit data
- a central view of all teams for administrators, with a full record of platform activity
- self-service model promotion, so teams can move their own models between environments
- self-service credentials, including creating and rotating keys, and identity federation across clouds
- team and access management, so teams control their own membership and who can use their models and credentials, and in future their agents and evaluations
- a view of costs and carbon use, with practical advice on cutting both

## Safe by design

We have built security into the platform from the start, and will continue to strengthen its safeguards as it develops.

- The portal only offers models and services that process data in UK or EU data centres. We will not offer options that allow data to be processed outside those regions.
- Teams never receive the AI provider's keys or direct access to the cloud resources behind the platform. Every model request goes through one central gateway.
- The gateway applies a common set of security checks to every request, followed by additional controls for each team's needs.
- We will build in content filters to help detect and block harmful content in prompts and model responses.
- We will also add safeguards against prompt injection: attempts to make the AI ignore its instructions or bypass its controls. These safeguards will help detect and block malicious instructions in user inputs.
- Development credentials are kept in a secure vault, and private networking is built into the platform.
- We restrict which models and deployment options teams can use, and apply usage limits and budgets to help manage demand and costs.
- We will maintain an audit trail of platform access and activity, and monitor for unusual activity.
- Our administrators will be able to suspend a team's access or revoke its credentials in an emergency.

We will test and review these safeguards as models, threats and uses change. These controls help reduce risk, and we provide [dedicated guidance](/ai-toolkit/deliver-with-ai) to teams to evaluate their applications, check AI outputs and keep people accountable for decisions.

### Everything is code

When a team asks for a model, the portal does not change the cloud resources itself. It writes the change to a file in GitHub.

An automated pipeline checks the change. If it passes, the pipeline builds it with Terraform, a tool that describes cloud resources as code.

Every change is recorded, and can be repeated or reversed. No request waits for a person to approve it: automatic checks decide, within limits we set.

Since mid-October 2026, the pipeline has done this more than 100 times for our test teams.

## How we build it

We are a small, forward deployed team. We use AI coding agents and tools through the whole development lifecycle.

[GitHub Copilot](/ai-toolkit/tools/github-copilot) agents plan, write, test and review code across at least 11 repositories, to [Defra's software development standards](https://defra.github.io/software-development-standards/).

People stay in charge. We approve every plan, every change we ship and every deployment. The agents cannot merge a change, and must ask before they push code or deploy.

An independent AI reviewer agent reviews every code change, then a person approves it. In 10 weeks we have merged more than 250 changes, backed by more than 5,000 automated tests.

Our agents are public on GitHub, so other teams can reuse them.

## What comes next

Next, we will:

- let team applications connect without a static password: a service on the [Core Delivery Platform (CDP)](/architecture-and-software-development/core-delivery-platform), Defra's platform for hosting apps, will prove who it is with a short-lived token, so there is no secret to leak or rotate
- add full usage and cost reports, and a way to ask for higher limits
- add tracing, dashboards and alerts so the platform is reliable and assured in production
- work with a few early teams to try it out and take it to production as a minimum viable product (MVP)
- add agent workflows that call tools over several steps and use retrieval-augmented generation (RAG), including hosting agents
- host [Model Context Protocol (MCP)](/ai-toolkit/tools/model-context-protocol) servers and endpoints, and look at agent-to-agent (A2A) capabilities

<p class="govuk-body">If your team is building a service that needs AI models, agent hosting or AI coding tools, we would like to hear from you.</p>

<p class="govuk-body">Email <a class="govuk-link" href="mailto:AICapabilityAndEnablement@defra.gov.uk?subject=AI%20platform">AICapabilityAndEnablement@defra.gov.uk</a></p>
