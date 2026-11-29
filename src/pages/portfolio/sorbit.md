---
layout: ../../layouts/SimpleMdLayout.astro
title: Sorbit Case Study - Bryan Hogan
description: How Bryan Hogan, as a freelance developer, helped design and built Sorbit, a local-first relationship-care app for a psychology start-up, from user research to MVP.
heading: Sorbit
headingDetail: "Freelance case study: a relationship-care app"
---

Sorbit is an app that helps users keep up their closest relationships. Users place people on an orbit map based on how close they are to them, set how often they want to be in touch, get reminders, and write short reflections after they have met or talked.

- Role: Freelance developer, plus part of the UX design. I worked with the founder, a social psychologist with a PhD.
- Timeline: 2025 to 2026
- Stack: SvelteKit, Capacitor, Dexie.js
- Status: Tested with users, with an average SUS score above 90. Not released yet.
- Links: [sorbit.app](https://sorbit.app/) (German)

## Problem

Many young adults feel lonely, even though they are connected online all the time. Social media is built to keep people scrolling, and friendships fade when nobody reaches out. Sorbit shows users their most important relationships and reminds them to stay in touch.

## Process

1. We started with planning sessions, where the founder and I agreed on the goals and on the technical and organizational requirements.
2. Together we defined the core features and a timeline. We kept the feature priorities open and decided on them through the design iterations.
3. We created personas for the target users, and I made wireframes for the relevant user flows.
4. Using the wireframes as reference, an AI prototype was built. We tested it with users in task-based tests where they thought aloud, followed by interviews, using the approaches described by the Nielsen Norman Group on usability testing. With the results, we adjusted the feature plan and priorities.
5. Based on what we learned from those tests, we designed mockups for the home and orbit views.
6. I developed the app in two phases, first the core architecture and then the main features. After that, we did another round of user testing.

## Implementation

Sorbit uses the same tech stack as [DailySelfTrack](/portfolio/dailyselftrack). One codebase runs in the browser, as a PWA and as a native app on Android and iOS. All data stays on the user's device, in IndexedDB. That matters for an app where users write notes about people they know.

What I built for the MVP:

- Contacts with editable details
- The orbit view, an SVG visualization that places contacts by how close they are to the user
- Journal entries per contact with rating scales, summarized over time
- Reminders based on how often the user wants to be in touch with each person

I am leaving out more details since the app is not released yet. I structured the code so other developers can keep working on it now that my contract has ended.

## Looking back

I learned how to manage a larger freelance project. This included time estimates and communication between the different parties. I learned to explain how decisions affect each project phase, and saw how feedback iterations can delay deadlines.

I also learned how to write a contract and what belongs in it. A contract has to be as clear as possible. That is difficult when a project has exploratory design phases with unknown outcomes, since those outcomes change the development plan.

[Back to portfolio](/portfolio)
