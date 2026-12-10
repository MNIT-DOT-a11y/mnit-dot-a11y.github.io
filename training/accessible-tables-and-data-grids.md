---
layout: training-lesson
title: Accessible Tables & Data Grids
seoTitle: Accessible Tables & Data Grids - Accessibility training
description: 'How to build data tables and data grids that make sense to screen reader and keyboard users: captions, header cells, scope, and sorting.'
permalink: /training/accessible-tables-and-data-grids/
slug: accessible-tables-and-data-grids
section: advanced
section_title: Optional Advanced Training
lesson_number: 19
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=fa262a4e-bb79-4806-8dcc-9d48e550dfc6&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Accessible-Tables-and-Data-Grids-lesson-video.mp4?d=wfa262a4ebb7948068dcc9d48e550dfc6&csf=1&web=1
video_duration: 5 minutes
deck: Accessible Tables and Data Grids.pptx
prev_slug: developer-accessibility-checklist
prev_title: Developer Accessibility Checklist
next_slug: accessible-charts-and-data-visualization
next_title: Accessible Charts & Data Visualization
resources:
- title: UI Components
  url: /components/intro.html
objectives:
- Explain why a data table needs header cells
- Use caption, th, td, and scope
- Keep tables simple and avoid merged or nested cells
- Make sorting in a data grid work with the keyboard and be announced
- Check a table against the table checklist
slides:
- type: title
  title: Accessible Tables & Data Grids
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Accessible Tables & Data Grids
  items:
  - Why tables need structure
  - The parts of a data table
  - Simple and complex headers
  - Data grids
  - Three code examples
  - Table checklist
- type: list
  title: Why Tables Need Structure
  header: Why Tables Need Structure
  items:
  - Sighted users glance across rows and columns
  - Screen reader users hear one cell at a time
  - Header cells tell them what each value means
  - Use tables for data, not for page layout
- type: list
  title: Parts of a Data Table
  header: Parts of a Data Table
  items:
  - 'table: the container'
  - 'caption: the title of the table'
  - 'th: a header cell'
  - 'td: a data cell'
  - 'scope: says whether a header is for a column or a row'
- type: list
  title: Simple and Complex Headers
  header: Simple and Complex Headers
  items:
  - A simple table has one row of column headers
  - Add row headers when the first column names each row
  - Avoid merged cells and tables inside tables
  - Split a complicated table into simpler ones
- type: list
  title: Data Grids
  header: Data Grids
  items:
  - 'A data grid is an interactive table: sort, filter, edit'
  - Sort controls are real buttons
  - aria-sort reports the sort direction
  - Every action works with the keyboard
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Caption and column headers'
  - 'Example 2: Row headers'
  - 'Example 3: Sortable column'
- type: list
  title: Table Checklist
  header: Checklist
  items:
  - The table is used for data, not layout
  - It has a caption
  - Header cells use th with scope
  - Merged and nested cells are avoided
  - Sorting works with the keyboard and is announced
- type: list
  title: Recap
  header: Recap
  items:
  - Tables need headers so every value has meaning
  - Use caption, th, and scope
  - Keep tables simple
  - Make data grids work with the keyboard
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Without headers, a table is a list of numbers to a screen reader user
  - Simple tables are easier for everyone
  - Interactive grids need keyboard support and announced changes
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/components/intro.html
---

A sighted user can glance across the rows and columns of a table. A person using a screen reader hears one cell at a time, so header cells are what tell them what each value means.

This lesson is written for staff who are new to accessibility. It covers the parts of a data table, simple and complex headers, and data grids, which are interactive tables that can be sorted, filtered, or edited. It ends with three code examples and a short checklist.
