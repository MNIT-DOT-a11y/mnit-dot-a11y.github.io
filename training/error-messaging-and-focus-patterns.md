---
layout: training-lesson
title: Error Messaging & Focus Interaction Patterns
seoTitle: Error Messaging & Focus Interaction Patterns - Accessibility training
description: How to manage focus, keep it visible, announce updates with live regions, and write error messages every user can find and fix.
permalink: /training/error-messaging-and-focus-patterns/
slug: error-messaging-and-focus-patterns
section: patterns
section_title: Technology-Agnostic Accessibility Patterns
lesson_number: 14
lesson_total: 16
video_embed: "https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=e356d13e-dcdc-4cc9-9b08-84b45e80ddcd&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create"
video_link: "https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Error-Messaging-and-Focus-Interaction-Patterns-lesson-video_6.mp4?d=we356d13edcdc4cc99b0884b45e80ddcd&csf=1&web=1"
video_duration: 7 minutes
deck: Error Messaging and Focus Interaction Patterns.pptx
prev_slug: accessible-component-patterns
prev_title: Accessible Component Patterns
next_section: workflow
next_section_title: Developer Workflow Integration
resources:
- title: Keyboard and Focus
  url: /how-to-test/keyboard-focus/
- title: Forms and input fields
  url: /how-to-test/form/
- title: UI Components
  url: /components/intro.html
objectives:
- Explain what focus is and how code can move it
- Keep the focus indicator visible
- Choose between polite and assertive live regions
- Connect an error message to its field with aria-describedby and aria-invalid
- Check a form against the error and focus checklist
slides:
- type: title
  title: Error Messaging & Focus Interaction Patterns
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Error Messaging & Focus Interaction Patterns
  items:
  - Why errors and focus matter
  - What focus is and how to manage it
  - Visible focus indicators
  - Announcing updates with live regions
  - Accessible error messages
  - Three code examples
  - Error and focus checklist
- type: list
  title: Why Errors and Focus Matter
  header: Why Errors and Focus Matter
  items:
  - Modern pages change without reloading
  - A screen reader user may not know anything changed
  - A keyboard user can lose their place
  - An error that is not announced is an error the user never finds
- type: list
  title: Managing Focus
  header: Managing Focus
  items:
  - Focus is the element that receives the next key press
  - The focus() method moves focus with code
  - tabindex 0 places an element in the Tab order
  - tabindex -1 lets code focus it, but the Tab key skips it
  - Modal dialogs move focus in, keep it in, and return it
  - Supports WCAG 2.4.3 Focus Order
- type: list
  title: Visible Focus Indicators
  header: Visible Focus Indicators
  items:
  - Keyboard users rely on the focus outline
  - 'Writing outline: none in CSS hides focus completely'
  - Only remove the outline if you add a clear replacement
  - Aim for at least 3 to 1 contrast on the indicator
  - Avoid tabindex values greater than 0
- type: list
  title: Live Regions
  header: Live Regions
  items:
  - A live region is an area a screen reader watches for changes
  - 'aria-live polite: waits for a pause, use for most messages'
  - 'aria-live assertive: interrupts, use only for urgent problems'
  - role status is a ready-made polite region
  - role alert is a ready-made assertive region
- type: list
  title: Accessible Error Messages
  header: Accessible Error Messages
  items:
  - Describe the error in text, next to the field
  - aria-invalid marks the field as having an error
  - aria-describedby connects the message to the field
  - For several errors, add a summary and move focus to it
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Error summary'
  - 'Example 2: Error on the field'
  - 'Example 3: Status message'
- type: list
  title: Error and Focus Checklist
  header: Checklist
  items:
  - Focus is always visible
  - Focus moves to new content, and returns when it closes
  - Errors are described in text and connected to their field
  - Errors are announced by a screen reader
  - Status messages use a polite live region
- type: list
  title: Recap
  header: Recap
  items:
  - Pages change without reloading, so tell every user what changed
  - Manage focus so keyboard users never lose their place
  - Keep the focus indicator visible
  - Use live regions to announce updates
  - Connect every error message to its field
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - If a change is not announced, a screen reader user does not know it happened
  - If focus is not visible, a keyboard user is lost
  - A clear error, connected to its field, lets everyone fix a mistake and move on
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/how-to-test/keyboard-focus/
---

Modern pages change without reloading. A form checks an answer, a message appears, or a window pops up. A person using a screen reader may not know anything changed, and a person using only the keyboard can lose their place.

This lesson is written for staff who are new to accessibility. It explains what focus is and how to manage it, why the focus outline must stay visible, how live regions announce updates, and how to connect an error message to its field. It ends with three code examples and a short checklist.
