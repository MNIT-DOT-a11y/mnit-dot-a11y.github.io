---
layout: training-lesson
title: HTML Accessibility Fundamentals
seoTitle: HTML Accessibility Fundamentals - Accessibility training
description: 'How HTML elements give a page its meaning: page regions, headings, image text alternatives, links, buttons, page title, and language.'
permalink: /training/html-accessibility-fundamentals/
slug: html-accessibility-fundamentals
section: foundations
section_title: Accessibility Foundations
lesson_number: 2
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=0cde9aa1-1bed-4857-ab17-f2d805cf19c9&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/HTML-Accessibility-Fundamentals-lesson-video.mp4?d=w0cde9aa11bed4857ab17f2d805cf19c9&csf=1&web=1
video_duration: 5 minutes
deck: HTML Accessibility Fundamentals.pptx
prev_slug: accessibility-foundations
prev_title: Accessibility Foundations
next_slug: aria-fundamentals
next_title: ARIA Fundamentals
resources:
- title: UI Components
  url: /components/intro.html
objectives:
- Explain what semantic HTML is and why assistive technology relies on it
- Mark page regions with header, nav, main, and footer
- Build a heading outline with one h1 and no skipped levels
- Write text alternatives for images
- Choose between a link and a button
- Check a page against the HTML checklist
slides:
- type: title
  title: HTML Accessibility Fundamentals
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: HTML Accessibility Fundamentals
  items:
  - Why HTML matters
  - Page regions and headings
  - Text alternatives for images
  - Links and buttons
  - Page title and language
  - Three code examples
  - HTML checklist
- type: list
  title: Why HTML Matters
  header: Why HTML Matters
  items:
  - HTML is the markup language web pages are written in
  - Each element tells the browser what the content is
  - Assistive technology relies on that meaning
  - 'Semantic HTML: use the element that describes the content'
- type: list
  title: Regions and Headings
  header: Regions and Headings
  items:
  - header, nav, main, and footer mark the regions of a page
  - Screen reader users jump from region to region
  - Headings h1 to h6 form an outline of the page
  - One h1 for the page title, and no skipped levels
- type: list
  title: Images
  header: Images
  items:
  - Every image needs an alt attribute
  - Describe what the image shows, or what it does
  - Decorative images get an empty alt
  - Supports WCAG 1.1.1 Non-text Content
- type: list
  title: Links and Buttons
  header: Links and Buttons
  items:
  - A link goes somewhere
  - A button does something
  - Link text says where it goes, not "click here"
  - Never use a div as a button
- type: list
  title: Title and Language
  header: Title and Language
  items:
  - The title element names the page
  - The lang attribute sets the language
  - 'Lists use real list elements: ul, ol, and li'
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Page regions'
  - 'Example 2: Heading outline'
  - 'Example 3: Image, link, and button'
- type: list
  title: HTML Checklist
  header: Checklist
  items:
  - Page regions use header, nav, main, and footer
  - Headings are in order, with one h1
  - Images have alt text
  - Links and buttons are real elements with clear text
  - The page has a title and a language
- type: list
  title: Recap
  header: Recap
  items:
  - HTML gives content its meaning
  - Regions and headings let people find their way
  - Images need text alternatives
  - Links and buttons should be the real elements
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Good HTML gives you much of accessibility for free
  - Choose elements for what they mean, not how they look
  - When the structure is right, every other accessibility task gets easier
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/components/intro.html
---

HTML (HyperText Markup Language) is the language web pages are written in. Each element tells the browser, and assistive technology such as a screen reader, what a piece of content is. When the right elements are used, much of accessibility comes built in.

This lesson is written for staff who are new to accessibility. It covers page regions and headings, text alternatives for images, the difference between a link and a button, and the page title and language. It ends with three code examples and a short checklist.
