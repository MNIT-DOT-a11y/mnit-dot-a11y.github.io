---
layout: training-lesson
title: Accessible Charts & Data Visualization
seoTitle: Accessible Charts & Data Visualization - Accessibility training
description: 'How to make charts usable by everyone: text alternatives, color and contrast, and the data as a table.'
permalink: /training/accessible-charts-and-data-visualization/
slug: accessible-charts-and-data-visualization
section: advanced
section_title: Optional Advanced Training
lesson_number: 20
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=0319fb30-f3b8-4ede-b93e-42319277e163&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Accessible-Charts-and-Data-Visualization-lesson-video.mp4?d=w0319fb30f3b84edeb93e42319277e163&csf=1&web=1
video_duration: 5 minutes
deck: Accessible Charts and Data Visualization.pptx
prev_slug: accessible-tables-and-data-grids
prev_title: Accessible Tables & Data Grids
resources:
- title: UI Components
  url: /components/intro.html
- title: Developer Guides
  url: /developer-guides.html
objectives:
- Describe who a chart can leave out
- Write a text alternative for a chart
- Avoid using color alone to tell data apart
- Meet the 3 to 1 contrast ratio for chart parts
- Provide the data as a table
- Check a chart against the chart checklist
slides:
- type: title
  title: Accessible Charts & Data Visualization
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Accessible Charts & Data Visualization
  items:
  - Who charts can leave out
  - Text alternatives
  - Color and contrast
  - Providing the data
  - Three code examples
  - Chart checklist
- type: list
  title: Who Charts Can Leave Out
  header: Who Charts Can Leave Out
  items:
  - People who are blind cannot see the chart
  - People with low vision may miss thin lines or small labels
  - People who are color blind may not tell the data apart
  - Keyboard users may not reach interactive parts
- type: list
  title: Text Alternatives
  header: Text Alternatives
  items:
  - Every chart needs a short text alternative
  - Say the type of chart, what it shows, and the main point
  - Put longer detail in the text near the chart
  - Supports WCAG 1.1.1 Non-text Content
- type: list
  title: Color and Contrast
  header: Color and Contrast
  items:
  - Do not use color alone to tell data apart (WCAG 1.4.1)
  - Add labels, patterns, or shapes
  - Lines, bars, and slices need 3 to 1 contrast (WCAG 1.4.11)
  - Label the data directly when you can
- type: list
  title: Provide the Data
  header: Provide the Data
  items:
  - Offer the same numbers in a data table
  - A table works with screen readers, zoom, and print
  - Interactive charts must work with the keyboard
  - Pop-up details appear on focus, not only on hover
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Chart image with alt text'
  - 'Example 2: A longer description'
  - 'Example 3: Data table alternative'
- type: list
  title: Chart Checklist
  header: Checklist
  items:
  - The chart has a text alternative
  - Color is not the only way to tell data apart
  - Chart parts have at least 3 to 1 contrast
  - The data is available as a table
  - Interactive parts work with the keyboard
- type: list
  title: Recap
  header: Recap
  items:
  - A chart is only useful to people who can read it
  - Give it a text alternative
  - Do not rely on color alone
  - Provide the data as a table
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - If the chart has a point, say it in words
  - Patterns and labels help everyone, not only people who are color blind
  - A data table is the most reliable alternative
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/components/intro.html
---

A chart is only useful to people who can read it. People who are blind, have low vision, are color blind, or use only the keyboard can all be left out when a chart is built without accessibility in mind.

This lesson is written for staff who are new to accessibility. It covers text alternatives, color and contrast, and providing the same data as a table. It supports WCAG (Web Content Accessibility Guidelines) 1.1.1 Non-text Content, 1.4.1 Use of Color, and 1.4.11 Non-text Contrast. It ends with three code examples and a short checklist.
