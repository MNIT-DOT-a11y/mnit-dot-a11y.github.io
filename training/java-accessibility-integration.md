---
layout: training-lesson
title: Java Accessibility Integration
seoTitle: Java Accessibility Integration - Accessibility training
description: Test accessibility automatically in a Java project with Selenium and axe-core, and read the results by impact.
permalink: /training/java-accessibility-integration/
slug: java-accessibility-integration
section: language-specific
section_title: Language-Specific Accessibility Integration
lesson_number: 12
lesson_total: 20
video_embed: "https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=8e8cb801-5a10-4c3a-aff2-beec6c15a012&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create"
video_link: "https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Java-Accessibility-Integration-lesson-video_5.mp4?d=w8e8cb8015a104c3aaff2beec6c15a012&csf=1&web=1"
video_duration: 6 minutes
deck: Java Accessibility Integration.pptx
prev_slug: csharp-accessibility-integration
prev_title: C# Accessibility Integration
next_section: patterns
next_section_title: Technology-Agnostic Accessibility Patterns
resources:
- title: Java axe-core setup guide
  url: /java-axe-core/setup.html
- title: CI/CD Implementation Guides
  url: /ci-cd/setup-ci-cd.html
objectives:
- Explain what Selenium and axe-core each do
- Check attributes with getAttribute, getProperty, and getText
- Read violations, passes, and incomplete results
- Fix issues in order of impact
- Organize tests with the Page Object Model
slides:
- type: title
  title: Java Accessibility Integration
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Java Accessibility Integration
  items:
  - What Selenium is
  - What axe-core is
  - Checking attributes with Selenium
  - Understanding scan results
  - Organizing your tests
  - Three code examples
  - Developer checklist
- type: list
  title: What Is Selenium?
  header: What Is Selenium?
  items:
  - A free, open source framework that controls a web browser with code
  - It opens pages, clicks, types, and navigates like a person
  - It has no accessibility checks of its own
  - It drives the page into the state you want to test
- type: list
  title: What Is Axe-core?
  header: What Is Axe-core?
  items:
  - A free, open source accessibility rules engine
  - Its rules are based on WCAG, the Web Content Accessibility Guidelines
  - It scans a page and lists every rule the page breaks
  - Each problem has a rule, a description, and a help link
  - Selenium plus axe-core gives automated accessibility tests
- type: list
  title: Checking Attributes
  header: Checking Attributes
  items:
  - getAttribute reads a value from the HTML, such as alt text
  - getProperty reads the current value while the page runs
  - getText reads the visible text
  - Use them to confirm a name, a role, and the right state
- type: list
  title: Understanding Results
  header: Understanding Results
  items:
  - 'Violations: rules the page failed'
  - 'Passes: rules the page met'
  - 'Incomplete: a person needs to check'
  - 'Fix by impact: critical, serious, moderate, then minor'
  - Automated tests do not catch everything
- type: list
  title: Organizing Your Tests
  header: Organizing Your Tests
  items:
  - 'Page Object Model: one class for each page'
  - The class holds locators and actions
  - including() scans only part of a page
  - excluding() skips part of a page
  - Save reports and screenshots for the team
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: Start the browser'
  - 'Example 2: Run the scan'
  - 'Example 3: Report and check'
- type: list
  title: Developer Checklist
  header: Checklist
  items:
  - Selenium and axe-core are added to the project
  - A scan runs on each key page and each key state
  - The test fails when violations are found
  - Reports are saved and shared
  - Critical and serious issues are fixed first
  - Manual testing still happens
- type: list
  title: Recap
  header: Recap
  items:
  - Selenium drives the browser
  - Axe-core checks the page
  - Together they give repeatable accessibility tests in Java
  - Read results by impact, and fix the worst problems first
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Selenium controls the browser, but does not check accessibility by itself
  - Axe-core supplies the rules and the results
  - Automated tests are one layer. Manual keyboard and screen reader testing is still needed
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/java-axe-core/setup.html
---

Selenium is a framework that controls a web browser with code. Axe-core is an accessibility rules engine that scans a page and lists the rules it breaks. Together they give you automated accessibility tests.

This lesson is written for staff who are new to accessibility. It explains what each tool does, how to check attributes with Selenium, how to read scan results, and how to organize tests with the Page Object Model. It ends with three code examples and a developer checklist. Automated tests do not catch everything, so manual testing is still required.
