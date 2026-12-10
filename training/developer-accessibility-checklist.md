---
layout: training-lesson
title: Developer Accessibility Checklist
seoTitle: Developer Accessibility Checklist - Accessibility training
description: 'A short checklist developers use on every feature: automated, keyboard, visual, and screen reader checks.'
permalink: /training/developer-accessibility-checklist/
slug: developer-accessibility-checklist
section: workflow
section_title: Developer Workflow Integration
lesson_number: 18
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=3c783151-c439-4215-8e17-93dc34b1ba48&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Developer-Accessibility-Checklist-lesson-video.mp4?d=w3c783151c43942158e1793dc34b1ba48&csf=1&web=1
video_duration: 5 minutes
deck: Developer Accessibility Checklist.pptx
prev_slug: accessibility-in-github-workflows
prev_title: Accessibility in GitHub Workflows
next_section: advanced
next_section_title: Optional Advanced Training
resources:
- title: Developer Guides
  url: /developer-guides.html
objectives:
- Explain how a checklist fits into the Definition of Done
- Run automated checks with Axe DevTools
- Check a feature with the keyboard
- Check contrast, color, zoom, and text spacing
- Check names, headings, and errors with a screen reader
- Use the developer checklist before handing work to QA
slides:
- type: title
  title: Developer Accessibility Checklist
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Developer Accessibility Checklist
  items:
  - Why we use a checklist
  - Automated checks
  - Keyboard checks
  - Visual checks
  - Screen reader checks
  - Three code examples
  - The full checklist
- type: list
  title: Why Use a Checklist?
  header: Why Use a Checklist?
  items:
  - 'Definition of Done: what a feature must meet before it is finished'
  - A checklist makes accessibility part of that list
  - Every developer checks the same things, every time
  - Issues are caught before QA
- type: list
  title: Automated Checks
  header: Automated Checks
  items:
  - Run Axe DevTools on every page you changed
  - Fix critical and serious issues before you commit
  - Make sure the CI build passes
  - Automated tools find only part of the problems
- type: list
  title: Keyboard Checks
  header: Keyboard Checks
  items:
  - Everything works without a mouse
  - The focus order is logical
  - Focus is always visible
  - Focus is never trapped
- type: list
  title: Visual Checks
  header: Visual Checks
  items:
  - Text contrast is at least 4.5 to 1
  - Color is not the only signal
  - The page works at 200% and 400% zoom
  - No content is lost when text spacing is increased
- type: list
  title: Screen Reader Checks
  header: Screen Reader Checks
  items:
  - Images have alt text
  - Form fields have labels
  - Headings and page regions are announced
  - Errors and updates are announced
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Image alt text'
  - 'Example 2: Form label'
  - 'Example 3: Visible focus'
- type: list
  title: Developer Checklist
  header: Checklist
  items:
  - Axe DevTools shows no critical or serious issues
  - Everything works with the keyboard
  - Focus is visible, logical, and never trapped
  - Contrast is sufficient, and color is not the only signal
  - The page works at 200% and 400% zoom
  - A screen reader announces names, headings, and errors
- type: list
  title: Recap
  header: Recap
  items:
  - A checklist makes accessibility part of your Definition of Done
  - It covers automated, keyboard, visual, and screen reader checks
  - It takes only a few minutes for each feature
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Check your own work before QA does
  - Automated tools are the start, not the finish
  - A short checklist, used every time, prevents most common issues
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/developer-guides.html
---

Most teams have a Definition of Done, which is the list of things a feature must meet before it is finished. An accessibility checklist adds accessibility to that list, so every developer checks the same things every time and issues are caught before QA (quality assurance).

This lesson is written for staff who are new to accessibility. It covers four kinds of checks: automated, keyboard, visual, and screen reader. It ends with three code examples and the full checklist.
