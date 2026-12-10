---
layout: training-lesson
title: Accessibility in Code Review
seoTitle: Accessibility in Code Review - Accessibility training
description: What a reviewer should check in the HTML, CSS, and JavaScript of a pull request to catch accessibility issues early.
permalink: /training/accessibility-in-code-review/
slug: accessibility-in-code-review
section: workflow
section_title: Developer Workflow Integration
lesson_number: 16
lesson_total: 20
video_embed: "https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=5e7946e2-aaa6-4622-a276-84397c3b3f96&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create"
video_link: "https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Accessibility-in-Code-Review-lesson-video_4.mp4?d=w5e7946e2aaa64622a27684397c3b3f96&csf=1&web=1"
video_duration: 7 minutes
deck: Accessibility in Code Review.pptx
prev_slug: accessibility-in-sdlc
prev_title: Accessibility in SDLC
next_slug: accessibility-in-github-workflows
next_title: Accessibility in GitHub Workflows
resources:
- title: Developer Guides
  url: /developer-guides.html
- title: UI Components
  url: /components/intro.html
objectives:
- Explain why code review is a good place to catch accessibility issues
- Check that semantic HTML elements and headings are used correctly
- Check contrast, use of color, focus outlines, and text sizing in CSS
- Check that scripts support the keyboard and announce changes
- Use the reviewer checklist on a pull request
slides:
- type: title
  title: Accessibility in Code Review
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Accessibility in Code Review
  items:
  - Why we review code for accessibility
  - 'Structure: the HTML'
  - 'Styles: the CSS'
  - 'Scripts: the JavaScript'
  - Three code examples
  - Reviewer checklist
- type: list
  title: Why Review for Accessibility
  header: Why Review for Accessibility
  items:
  - A code review is a teammate reading your changes before they are merged
  - It is one of the cheapest places to catch a problem
  - 'Shift left: find issues early, not after release'
  - A reviewer only needs to know what to look for
- type: list
  title: 'Structure: Semantic HTML'
  header: 'Structure: Semantic HTML'
  items:
  - Semantic HTML means the tag describes its content
  - header, nav, main, and footer mark the regions of a page
  - Headings h1 to h6 give the page an outline, with no skipped levels
  - Lists use real list tags
  - Actions use real buttons and links, not clickable div elements
- type: list
  title: 'Styles: CSS'
  header: 'Styles: CSS'
  items:
  - 'CSS: Cascading Style Sheets, which control how a page looks'
  - Normal text has at least 4.5 to 1 contrast
  - Color is never the only way information is shown
  - The focus outline is not removed
  - Text sizes use relative units, such as rem
- type: list
  title: 'Scripts: JavaScript'
  header: 'Scripts: JavaScript'
  items:
  - Custom controls respond to the keyboard, not only the mouse
  - Changing content reports its state, such as aria-expanded
  - Focus moves to new content when it appears
  - Updates are announced through a live region
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Page structure'
  - 'Example 2: Focus styles'
  - 'Example 3: Mouse-only events'
- type: list
  title: Reviewer Checklist
  header: Checklist
  items:
  - Semantic elements and headings are used correctly
  - Native buttons and links are used for actions
  - The focus outline is visible
  - Color is not the only signal, and contrast is sufficient
  - Everything works with the keyboard
  - Dynamic changes are announced
- type: list
  title: Recap
  header: Recap
  items:
  - Code review is an early, low-cost place to catch accessibility issues
  - Look at structure, styles, and scripts
  - Prefer native HTML
  - Keep focus visible
  - Never leave out the keyboard or the screen reader
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Reviewers need a short, consistent set of checks, not expert knowledge
  - Most issues come from missing structure, hidden focus, and mouse-only scripts
  - Catching them in review keeps them away from QA and from our users
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/developer-guides.html
---

A code review is when a teammate reads your changes before they are merged. It is one of the cheapest places to catch an accessibility issue, long before it reaches QA (quality assurance) or our users.

This lesson is written for staff who are new to accessibility. It gives reviewers a short set of checks in three areas: structure in the HTML, styles in the CSS, and behavior in the JavaScript. It ends with three code examples and a reviewer checklist.
