---
layout: training-lesson
title: Keyboard Testing
seoTitle: Keyboard Testing - Accessibility training
description: 'How to test a page with only the keyboard: the keys to use, what to check, and the common problems to report.'
permalink: /training/keyboard-testing/
slug: keyboard-testing
section: core-testing
section_title: Accessibility Testing
lesson_number: 5
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=bab333a9-0807-41d7-8bec-6af8c8189164&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Keyboard-Testing-lesson-video.mp4?d=wbab333a9080741d78bec6af8c8189164&csf=1&web=1
video_duration: 5 minutes
deck: Keyboard Testing.pptx
prev_slug: forms-and-error-messages
prev_title: Forms & Error Messages
next_slug: color-alone-and-contrast
next_title: Color Alone & Color Contrast
resources:
- title: Keyboard and Focus
  url: /how-to-test/keyboard-focus/
objectives:
- Explain why keyboard testing matters
- Use Tab, Shift + Tab, Enter, Space, arrow keys, and Escape to test a page
- Check that every interactive element can be reached and operated
- Check that focus is visible and moves in a logical order
- Recognize common keyboard problems
- Use the keyboard testing checklist
slides:
- type: title
  title: Keyboard Testing
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Keyboard Testing
  items:
  - Why we test with the keyboard
  - The keys to use
  - What to check
  - Common problems
  - Three code examples
  - Keyboard testing checklist
- type: list
  title: Why Test with the Keyboard?
  header: Why Test with the Keyboard?
  items:
  - Many people cannot use a mouse
  - Screen readers and other tools depend on keyboard access
  - It needs no special software
  - Supports WCAG 2.1.1 Keyboard and 2.1.2 No Keyboard Trap
- type: list
  title: The Keys to Use
  header: The Keys to Use
  items:
  - 'Tab: move forward'
  - 'Shift + Tab: move backward'
  - 'Enter: activate links and buttons'
  - 'Space: activate buttons and tick checkboxes'
  - 'Arrow keys: move within menus, tabs, and radio buttons'
  - 'Escape: close menus and pop-up windows'
- type: list
  title: What to Check
  header: What to Check
  items:
  - You can reach every interactive element
  - You can always see where focus is (WCAG 2.4.7)
  - Focus moves in a logical order (WCAG 2.4.3)
  - You can operate everything you reach
  - You never get stuck
- type: list
  title: Common Problems
  header: Common Problems
  items:
  - A custom control that the Tab key skips
  - A focus outline that has been removed
  - Focus that jumps around the page
  - A pop-up window you cannot close
  - Menus that open only on mouse hover
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: A control you cannot reach'
  - 'Example 2: Hidden focus'
  - 'Example 3: Skip link'
- type: list
  title: Keyboard Testing Checklist
  header: Checklist
  items:
  - Every link, button, and field can be reached with Tab
  - Focus is always visible
  - Focus order follows the page
  - Everything can be operated with the keyboard
  - Focus is never trapped
  - Menus and pop-ups close with Escape
- type: list
  title: Recap
  header: Recap
  items:
  - Put the mouse aside and use the Tab key
  - Check that you can reach, see, and operate everything
  - Report anything that traps focus or hides it
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Keyboard testing is quick, free, and finds serious problems
  - If it does not work with the keyboard, it does not work for many users
  - Anyone on the team can do it
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/how-to-test/keyboard-focus/
---

Many people cannot use a mouse. Screen readers and other assistive technology also depend on keyboard access. Keyboard testing needs no special software, and anyone on the team can do it.

This lesson is written for staff who are new to accessibility. It covers the keys to use, what to check, and the most common problems. It supports WCAG (Web Content Accessibility Guidelines) 2.1.1 Keyboard, 2.1.2 No Keyboard Trap, 2.4.3 Focus Order, and 2.4.7 Focus Visible. It ends with three code examples and a short checklist.
