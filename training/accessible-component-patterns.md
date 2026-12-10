---
layout: training-lesson
title: Accessible Component Patterns
seoTitle: Accessible Component Patterns - Accessibility training
description: The agreed patterns for menus, accordions, dialogs, and tabs, and the roles, states, and keyboard support every custom component needs.
permalink: /training/accessible-component-patterns/
slug: accessible-component-patterns
section: patterns
section_title: Technology-Agnostic Accessibility Patterns
lesson_number: 13
lesson_total: 20
video_embed: "https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=5ec0de4e-50d3-4b17-acc6-d4ef2556c3e2&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create"
video_link: "https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Accessible-Component-Patterns-lesson-video_6.mp4?d=w5ec0de4e50d34b17acc6d4ef2556c3e2&csf=1&web=1"
video_duration: 8 minutes
deck: Accessible Component Patterns.pptx
prev_slug: java-accessibility-integration
prev_title: Java Accessibility Integration
next_slug: error-messaging-and-focus-patterns
next_title: Error Messaging & Focus Interaction Patterns
resources:
- title: UI Components
  url: /components/intro.html
objectives:
- Explain what a component pattern is and why it matters
- Apply the first rule of ARIA by using native HTML elements first
- Describe what roles, states, and properties tell assistive technology
- 'Use the standard keys: Tab, arrow keys, Enter, Space, and Escape'
- Check a component against the component checklist
slides:
- type: title
  title: Accessible Component Patterns
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Accessible Component Patterns
  items:
  - What a component pattern is
  - The first rule of ARIA
  - Roles, states, and properties
  - Keyboard interaction
  - 'Common patterns: menus, accordions, dialogs, tabs'
  - Three code examples
  - Component checklist
- type: list
  title: What Is a Component Pattern?
  header: What Is a Component Pattern?
  items:
  - 'UI means user interface: the buttons, menus, and forms people use'
  - Custom components are built with JavaScript when plain HTML is not enough
  - 'Examples: menus, modal dialogs, tabs, accordions, sliders, carousels'
  - A pattern is the agreed way a component should be built and behave
- type: list
  title: The First Rule of ARIA
  header: The First Rule of ARIA
  items:
  - 'ARIA: Accessible Rich Internet Applications'
  - If a native HTML element does the job, use it
  - Native button, checkbox, and select have keyboard support and meaning built in
  - Custom div and span elements have none of that
  - Build it yourself, and you must add it all yourself
- type: list
  title: Roles, States, and Properties
  header: Roles, States, and Properties
  items:
  - 'Role: what the component is, such as menu, dialog, or tablist'
  - 'State: its condition right now, such as aria-expanded or aria-selected'
  - 'Property: extra information or a relationship, such as aria-controls'
  - The ARIA Authoring Practices Guide (APG) documents each pattern
- type: list
  title: Keyboard Interaction
  header: Keyboard Interaction
  items:
  - Tab moves from one component to the next
  - Arrow keys move inside a component
  - Enter or Space activates the current item
  - Escape closes a menu or dialog
  - Focus must always be visible
- type: list
  title: Common Patterns
  header: Common Patterns
  items:
  - 'Menu: role menu or menubar, arrow keys move between items'
  - 'Accordion: each header is a button with aria-expanded and aria-controls'
  - 'Modal dialog: role dialog and aria-modal, focus moves in, stays in, and returns'
  - 'Tabs: tablist, tab, and tabpanel, with aria-selected on the active tab'
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Show More button'
  - 'Example 2: Tabs'
  - 'Example 3: Custom checkbox'
- type: list
  title: Component Checklist
  header: Checklist
  items:
  - A native HTML element is used wherever one exists
  - Role, name, and state are exposed to assistive technology
  - The component works with the keyboard alone
  - Focus is visible and moves in a logical order
  - State changes are announced
- type: list
  title: Recap
  header: Recap
  items:
  - Component patterns are the agreed way to build menus, dialogs, tabs, and accordions
  - Use native HTML first
  - Custom components need a role, a state, a name, and keyboard support
  - Follow the APG so components behave the way users expect
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Native HTML elements come with accessibility built in
  - Custom components need roles, states, properties, and keyboard support added by hand
  - Standard patterns give users a consistent, predictable experience
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/components/intro.html
---

A component pattern is the agreed way a piece of the user interface (UI), such as a menu, a dialog, a set of tabs, or an accordion, should be built and should behave. When teams follow the same patterns, people who use a keyboard or a screen reader get a consistent, predictable experience.

This lesson is written for staff who are new to accessibility. It explains the first rule of ARIA (Accessible Rich Internet Applications), which is to use a native HTML element whenever one exists. It then covers roles, states, and properties, the standard keyboard keys, and four common patterns. It ends with three code examples and a short checklist.
