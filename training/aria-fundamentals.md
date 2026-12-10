---
layout: training-lesson
title: ARIA Fundamentals
seoTitle: ARIA Fundamentals - Accessibility training
description: What ARIA is, the first rule of ARIA, roles, states, and properties, accessible names, and live regions.
permalink: /training/aria-fundamentals/
slug: aria-fundamentals
section: foundations
section_title: Accessibility Foundations
lesson_number: 3
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=823bba17-ef7b-402a-90d9-d58b0659c521&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/ARIA-Fundamentals-lesson-video.mp4?d=w823bba17ef7b402a90d9d58b0659c521&csf=1&web=1
video_duration: 5 minutes
deck: ARIA Fundamentals.pptx
prev_slug: html-accessibility-fundamentals
prev_title: HTML Accessibility Fundamentals
next_slug: forms-and-error-messages
next_title: Forms & Error Messages
resources:
- title: UI Components
  url: /components/intro.html
objectives:
- Explain what ARIA is and what it does not do
- Apply the first rule of ARIA by using native HTML first
- Describe roles, states, and properties
- Give every control an accessible name
- Use a live region to announce an update
- Check a page against the ARIA checklist
slides:
- type: title
  title: ARIA Fundamentals
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: ARIA Fundamentals
  items:
  - What ARIA is
  - The first rule of ARIA
  - Roles, states, and properties
  - Accessible names
  - Live regions
  - Three code examples
  - ARIA checklist
- type: list
  title: What Is ARIA?
  header: What Is ARIA?
  items:
  - 'ARIA: Accessible Rich Internet Applications'
  - A set of attributes that you add to HTML
  - It describes content to assistive technology
  - It changes what is announced, not how things work
- type: list
  title: The First Rule of ARIA
  header: The First Rule of ARIA
  items:
  - If a native HTML element does the job, use it
  - Native elements have meaning and keyboard support built in
  - ARIA does not add keyboard behavior
  - No ARIA is better than bad ARIA
- type: list
  title: Roles, States, and Properties
  header: Roles, States, and Properties
  items:
  - 'Role: what something is, such as dialog or tab'
  - 'State: its condition right now, such as aria-expanded'
  - 'Property: extra information, such as aria-controls'
  - Your code must update states when things change
- type: list
  title: Accessible Names
  header: Accessible Names
  items:
  - Every control needs a name
  - Visible text is the best name
  - aria-label gives a name directly
  - aria-labelledby points to text already on the page
  - aria-describedby adds extra detail
- type: list
  title: Live Regions
  header: Live Regions
  items:
  - An area a screen reader watches for changes
  - aria-live polite waits for a pause
  - aria-live assertive interrupts
  - role status and role alert are ready made
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Naming an icon button'
  - 'Example 2: Expand and collapse'
  - 'Example 3: Status message'
- type: list
  title: ARIA Checklist
  header: Checklist
  items:
  - A native HTML element is used when one exists
  - Every control has an accessible name
  - Roles match what the element does
  - States are updated when things change
  - Updates are announced with a live region
- type: list
  title: Recap
  header: Recap
  items:
  - ARIA describes content to assistive technology
  - Use native HTML first
  - Give every control a name
  - Keep states up to date
  - Use live regions for updates
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - ARIA is a supplement to HTML, not a replacement
  - It changes what is announced, not how things work
  - Wrong ARIA is worse than no ARIA
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/components/intro.html
---

ARIA stands for Accessible Rich Internet Applications. It is a set of attributes that you add to HTML to describe content to assistive technology, such as a screen reader. ARIA changes what is announced. It does not change how anything works.

This lesson is written for staff who are new to accessibility. It covers the first rule of ARIA, which is to use a native HTML element whenever one exists. It then explains roles, states, and properties, accessible names, and live regions. It ends with three code examples and a short checklist.
