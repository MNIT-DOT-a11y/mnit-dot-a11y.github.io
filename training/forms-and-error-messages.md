---
layout: training-lesson
title: Forms & Error Messages
seoTitle: Forms & Error Messages - Accessibility training
description: 'How to build forms everyone can complete: connected labels, grouped fields, clear required fields, and error messages that explain the fix.'
permalink: /training/forms-and-error-messages/
slug: forms-and-error-messages
section: foundations
section_title: Accessibility Foundations
lesson_number: 4
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=9a45e790-4ccd-42cf-9c85-a9f38161f2d4&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Forms-and-Error-Messages-lesson-video.mp4?d=w9a45e7904ccd42cf9c85a9f38161f2d4&csf=1&web=1
video_duration: 5 minutes
deck: Forms and Error Messages.pptx
prev_slug: aria-fundamentals
prev_title: ARIA Fundamentals
next_section: core-testing
next_section_title: Accessibility Testing
resources:
- title: Form component guide
  url: /components/form.html
- title: Forms and input fields
  url: /how-to-test/form/
objectives:
- Explain why a form field needs a label in the code
- Connect a visible label to its field
- Group related fields with fieldset and legend
- Mark required fields in text and in code
- Write an error message that says what went wrong and how to fix it
- Check a form against the form checklist
slides:
- type: title
  title: Forms & Error Messages
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Forms & Error Messages
  items:
  - Why forms matter
  - Labels and instructions
  - Grouping related fields
  - Required fields and input help
  - Error messages
  - Three code examples
  - Form checklist
- type: list
  title: Why Forms Matter
  header: Why Forms Matter
  items:
  - A sighted user sees a label next to a box
  - A screen reader user hears only what the code provides
  - A field with no label is a mystery
  - Supports WCAG 3.3.1 Error Identification and 3.3.2 Labels or Instructions
- type: list
  title: Labels and Instructions
  header: Labels and Instructions
  items:
  - Every field has a visible label
  - The label is connected to the field in the code
  - Placeholder text is not a label
  - Instructions come before the field
- type: list
  title: Grouping Related Fields
  header: Grouping Related Fields
  items:
  - fieldset groups related fields
  - legend names the group
  - Use them for radio buttons and checkboxes
  - The legend is read along with each choice
- type: list
  title: Required Fields and Input Help
  header: Required Fields and Input Help
  items:
  - Say which fields are required, in words
  - Do not rely on color or an asterisk alone
  - The required attribute tells assistive technology
  - autocomplete fills in common details
- type: list
  title: Error Messages
  header: Error Messages
  items:
  - Say what went wrong, in text
  - Say how to fix it
  - Connect the message to its field
  - Keep what the user already typed
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Label and input'
  - 'Example 2: Group of radio buttons'
  - 'Example 3: Field with an error'
- type: list
  title: Form Checklist
  header: Checklist
  items:
  - Every field has a connected, visible label
  - Related fields are grouped with fieldset and legend
  - Required fields are marked in text and in code
  - Errors say what is wrong and how to fix it
  - Errors are connected to their fields
- type: list
  title: Recap
  header: Recap
  items:
  - Label every field
  - Group related fields
  - Mark required fields clearly
  - Write error messages that explain the problem and the fix
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - With no label, a screen reader user has to guess
  - Placeholder text is not a label
  - A clear error message is a second chance, not a dead end
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/components/form.html
---

Forms are how people apply, register, and report. A sighted user sees a label next to a box. A person using a screen reader hears only what the code provides, so a field with no label is a mystery.

This lesson is written for staff who are new to accessibility. It covers labels and instructions, grouping related fields, required fields and input help, and error messages. It supports WCAG (Web Content Accessibility Guidelines) 3.3.1 Error Identification and 3.3.2 Labels or Instructions. It ends with three code examples and a short checklist.
