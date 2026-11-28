---
layout: ../../layouts/SimpleMdLayout.astro
title: DailySelfTrack Case Study - Bryan Hogan
description: How Bryan Hogan researched, designed and built DailySelfTrack, a customizable self-tracking app, from bachelor's thesis to working app.
heading: DailySelfTrack
headingDetail: "Case study: a customizable self-tracking app"
---

![DailySelfTrack screenshots showing three different views on a vibrant gradient background](../../assets/images/portfolio/DailySelfTrack-Main-Screenshots.png)

DailySelfTrack is an app for self-tracking. It combines elements from habit trackers, health logging tools and journals into one app. Users can freely choose what to track. Each tracker can be a number, range, percentage, a unit, a short text, long text, a list, a checkbox, a three-state selection, multiple choice or media.

The user can also choose to gamify each tracker, e.g. to count streaks or not, or to see an average value. Built-in templates make first setup easier without having to go through customization, e.g. a one-click setup for a gratitude journal, a habit streak or sleep. Existing trackers can be edited and adjusted.

- Role: My own project. I did the research, UX design, visual design, development, testing and product decisions.
- Timeline: 2024 to now. It started as a 3-month project before my bachelor's thesis, was then the central part of my thesis, and I have continued working on it.
- Stack: SvelteKit, Capacitor, Dexie.js
- Status: It runs in the browser, as a PWA and as a native Android app.
- Links: [app.dailyselftrack.com](https://app.dailyselftrack.com/), [dailyselftrack.com](https://dailyselftrack.com/)

## Problem

I wanted an app to track different aspects of my life, habits to reach goals I have, keep track of different aspects of my health and reflect on what I have been doing. Regular exercise and meditation help me, and so does keeping a gratitude journal. These aspects of my life are interrelated. They affect each other, and I wanted insights into that.

Most health tracking apps lack customization. It is not possible to adjust them to fit individual needs, especially for multiple issues. Regular habit trackers also lack customization, and they try to gamify every aspect, which is not wanted for many areas. Journaling tools allow you to write anything, but analyzing entries needs more complex workflows, and these are also difficult to adjust.

At the same time, people want solutions that do not send their data to a server, track them, serve ads or lock them into an ecosystem, especially for personal health data.

My bachelor's thesis explored this space. It asked whether more customization in a self-tracking app improves usability and market fit. I explored the flexibility–usability tradeoff, how to keep the complexity of more customization manageable, and its impact on market fit.

## Process

1. I analyzed the existing market and market trends, and compared 29 apps in the self-tracking space. This showed that greater customization, combined with more respect for user autonomy and privacy, could be a meaningful differentiator in a relevant market.
2. Starting with quantitative research, I surveyed people on what kind of self-tracking they have done, what matters to them, their experience and what they are looking for. This showed whether my existing hypotheses were supported or not.
3. The results supported my earlier findings and showed that solutions to this pain point are worth exploring further.
4. I created two personas to guide design decisions and used the Business Model Canvas.
5. I started with a flowchart of how the user would interact with the app, then made sketches and then a clickable wireframe in Figma. I tested the wireframe with users, using the approaches described by the Nielsen Norman Group on usability testing.
6. I explored and tested which technologies to use. I tried React Native, then Ionic React with Capacitor, and finally chose SvelteKit with Capacitor and my own design system, which is now described in my [Clean Web Development Guide](https://webdev.bryanhogan.com/) and used in [StarStarter for Astro](https://starter.bryanhogan.com/).
7. I built the MVP with SvelteKit, Capacitor and custom CSS. In it, users could create their own trackers, advanced options stay hidden until users look for them, the defaults make the first steps easy, and all data stays on the user's device.
8. I tested usability and market fit with task-based tests, the SUS questionnaire and follow-up questions.
9. I evaluated market fit with Dan Olsen's Product-Market Fit Pyramid, based on the competitor analysis and the user tests.

![Figma board with transition links between wireframe pages](../../content/blog-assets/images/Bryan-Hogan-CoCo-Final-Dev-Diary-Wireframe-Links.png)

The clickable wireframe in Figma. The links between the screens navigate through the different views.

## Testing results

More customization works, as long as the extra complexity stays hidden until someone needs it. Progressive disclosure, sensible defaults and contextual help were the main ways to get there. Participants also wanted a tool they can keep adjusting when their needs change.

The market analysis and the interviews showed a gap between rigid self-tracking apps and spreadsheet tools. A privacy-first app without a mandatory subscription, aimed at moderately technical users, could fill that gap.

## Features

- Each tracker can be a number, range, percentage, a unit, a short text, long text, a list, a checkbox, a three-state selection, multiple choice or media item.
- Trackers can be grouped, e.g. into a "Morning routine", and each group can have its own reminder that sends a notification.
- History as a calendar, chart or heatmap, with streaks and summaries.
- Data can be exported to CSV, TSV or JSON. No account is needed and it works offline.

## Implementation

The final tech stack, after two iterations, is SvelteKit, the meta-framework for Svelte that brings routing and other features needed for the web and PWA version, Capacitor for turning the web version into native mobile apps for Android and iOS, and Dexie.js for managing storage in IndexedDB. Styling is done with my own CSS, using a simple, flexible and performant token-based design system.

<video width="100%" height="400" aria-label="DailySelfTrack app demo" controls muted>
  <source src="/videos/DailySelfTrack-App-Demo-Video-Portfolio-Bryan-Hogan.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Looking back

I now know which tech stack to use. I learned how to approach building solutions from a design and business perspective, and what matters for development. This basis led me to the [Sorbit](/portfolio/sorbit) project.

The full thesis with the test results is available on request.

[Back to portfolio](/portfolio)
