---
layout: ../../layouts/SimpleMdLayout.astro
title: Sorbit Case Study - Bryan Hogan
description: How Bryan Hogan, as a freelance developer, helped design and build Sorbit, a local-first relationship-care app for a psychology start-up, from user research to MVP.
heading: Sorbit
headingDetail: "Freelance case study: a relationship-care app"
---

Sorbit is an app that helps users build and keep healthy friendships. It's built to improve social health. Users reflect on which people in their life are good for them and how often they want to be in touch. They get smart reminders and do quick or deeper reflections on their relationships based on psychological research.

- Role: Freelance developer, plus part of the UX design. I worked with the founder, a PhD psychologist.
- Timeline: 2025 to 2026
- Stack: SvelteKit, Capacitor, Dexie.js
- Status: Tested with users, with an average SUS score above 90. Not released yet.
- Links: [sorbit.app](https://sorbit.app/) (German)

## Problem

Social health is an often overlooked aspect of our health. Despite constant "connection" through social media, an increasing number of people experience loneliness. Digital platforms are increasingly optimized for lonely consumption, while the need for real human interaction is increasing.

The Sorbit app wants to address this by helping people form, maintain and reflect on their most important relationships. Existing tools in this space are usually made either for business connections, e.g. CRM tools, or for relationships with one specific partner, not for friendships.

## Process

1. After the first few exchanges, I joined Dr. Peter Grigo to work on his vision. We set up a contract and agreed on two main phases, a design phase for validating and exploring the idea, followed by development.
2. I set up our workflows for working together, e.g. Notion for tickets and general information.
3. We defined the core areas and a timeline. We kept the feature priorities open and decided on them through the design iterations. We narrowed down the pain we wanted to solve and validated pains and features with social media microtests.
4. We created personas for the target users, and I made wireframes for the relevant user flows.
5. Using the wireframes as reference, I explored using Lovable, Gemini Canvas, Figma Make and Claude Artifacts for building a first prototype. We tested it with users in task-based tests where they thought aloud, followed by interviews, using the approaches described by the Nielsen Norman Group on usability testing. With the results, we adjusted the feature plan and priorities.
6. Based on what we learned from those tests and earlier findings, I planned the technical implementation.
7. I developed the app in two phases, first the core architecture and then the main features. After that, we did another round of user testing.

## Implementation

Sorbit uses the same tech stack as [DailySelfTrack](/portfolio/dailyselftrack), so it runs in the browser, as a PWA, and as a native app on Android and iOS. All data stays on the user's device, in IndexedDB, since users write notes about people they know.

What I built for the MVP:

- Contacts with editable details
- The orbit view on the home view, with three tabs, each containing an SVG-based visualization that places the user's contacts on different orbits based on different criteria
- A view for each contact, which also has three tabs, each with an SVG-based visualization
- Journal entries per contact with rating scales, summarized over time
- Reminders based on how often the user wants to be in touch with each person

I am leaving out more details since the app is not released yet. I structured the code so other developers can keep working on it now that my contract has ended.

## Looking back

I managed a larger freelance project, including time estimates and communication between the different parties. I got better at explaining how a decision affects each project phase.

I also learned how to write a contract. It has to be as clear as possible, which is hard when exploratory design phases have unknown outcomes that change the development plan.

I learned about managing larger solo development projects.

[Back to portfolio](/portfolio)
