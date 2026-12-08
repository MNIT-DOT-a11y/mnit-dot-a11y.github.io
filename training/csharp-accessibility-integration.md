---
layout: training-lesson
title: C# Accessibility Integration
seoTitle: C# Accessibility Integration - Accessibility training
description: Catch accessibility problems automatically in a C# project with Axe Linter in Visual Studio and accessibility unit tests.
permalink: /training/csharp-accessibility-integration/
slug: csharp-accessibility-integration
section: language-specific
section_title: Language-Specific Accessibility Integration
lesson_number: 11
lesson_total: 16
video_embed: "https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=83e35615-9695-43d8-837a-dd6e1ff56fa6&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create"
video_link: "https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/CSharp-Accessibility-Integration-lesson-video_5.mp4?d=w83e35615969543d8837add6e1ff56fa6&csf=1&web=1"
video_duration: 6 minutes
deck: C# Accessibility Integration.pptx
prev_slug: nvda-basics
prev_title: NVDA Basics
next_slug: java-accessibility-integration
next_title: Java Accessibility Integration
resources:
- title: C# axe-core setup guide
  url: /c-sharp-axe-core/setup.html
- title: CI/CD Implementation Guides
  url: /ci-cd/setup-ci-cd.html
objectives:
- Explain why accessibility checks are automated
- Describe what Axe Linter does in Visual Studio
- List what static analysis cannot find
- Read an accessibility unit test that uses Selenium
- Use the developer checklist before you commit
slides:
- type: title
  title: C# Accessibility Integration
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: C# Accessibility Integration
  items:
  - Why we automate accessibility checks
  - Axe Linter in Visual Studio
  - What a linter cannot find
  - Accessibility unit tests with Selenium
  - Three code examples
  - Developer checklist
- type: list
  title: Why Automate Accessibility Checks
  header: Why Automate Accessibility Checks
  items:
  - 'Accessibility: software that people with disabilities can use'
  - Automated tools compare your code against accessibility rules
  - They catch common problems early, when a fix takes minutes
  - They run the same way every time
  - They do not replace manual testing
- type: list
  title: Axe Linter for Visual Studio
  header: Axe Linter for Visual Studio
  items:
  - A linter checks your code as you type
  - 'Visual Studio is the IDE: integrated development environment'
  - Built on axe-core, a widely used accessibility rules engine
  - 'Works on web views: Razor Pages and Blazor components'
  - Problems show as squiggly lines and in the Error List
  - Each one links to how to fix it
- type: list
  title: What a Linter Cannot Find
  header: What a Linter Cannot Find
  items:
  - 'Static analysis: it reads code without running it'
  - It cannot test keyboard movement through a page
  - It cannot see content that changes while the page runs
  - It is a first line of defense
  - Use the Axe DevTools browser extension for a full check
- type: list
  title: Accessibility Unit Tests
  header: Accessibility Unit Tests
  items:
  - A unit test is code that checks other code
  - Selenium opens a real browser and controls it
  - An accessibility library scans the page for violations
  - The test fails if any are found
  - Run with dotnet test, and in the CI/CD pipeline
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Test setup'
  - 'Example 2: Scan the page'
  - 'Example 3: Check and report'
- type: list
  title: Developer Checklist
  header: Checklist
  items:
  - Axe Linter is installed, and its warnings are fixed
  - An accessibility test exists for each key page
  - Tests run with dotnet test before you commit
  - Tests run in the CI/CD pipeline
  - Manual keyboard and screen reader testing still happens
- type: list
  title: Recap
  header: Recap
  items:
  - Axe Linter catches common problems as you type
  - Accessibility unit tests scan the running page
  - A test fails when it finds a violation
  - Manual testing covers what the tools cannot see
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Automated checks are an early warning system, not a full audit
  - Keep accessibility tests beside your other tests, so they run every time
  - Treat a failed accessibility test like any other failed test
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/c-sharp-axe-core/setup.html
---

Automated tools compare your code against accessibility rules. They catch common problems early, when a fix takes minutes, and they run the same way every time.

This lesson is written for staff who are new to accessibility. It introduces Axe Linter for Visual Studio, explains what a linter can and cannot find, and shows how an accessibility unit test uses Selenium to open a page and scan it. It ends with three code examples and a developer checklist. Automated checks do not replace manual testing with the keyboard and a screen reader.
