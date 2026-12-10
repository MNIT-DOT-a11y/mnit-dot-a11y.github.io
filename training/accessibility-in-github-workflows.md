---
layout: training-lesson
title: Accessibility in GitHub Workflows
seoTitle: Accessibility in GitHub Workflows - Accessibility training
description: How GitHub Actions can run accessibility tests automatically every time the code changes, and how to read the results.
permalink: /training/accessibility-in-github-workflows/
slug: accessibility-in-github-workflows
section: workflow
section_title: Developer Workflow Integration
lesson_number: 17
lesson_total: 20
video_embed: https://mn365.sharepoint.com/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/_layouts/15/embed.aspx?UniqueId=8e0e82e4-290d-49bd-be1c-2182c9bf4a78&embed=%7B%22ust%22%3Afalse%2C%22hv%22%3A%22CopyEmbedCode%22%7D&referrer=StreamWebApp&referrerScenario=EmbedDialog.Create
video_link: https://mn365.sharepoint.com/:v:/r/sites/MNIT_DOTAccessibility-MNITDOTAccessibilityCoach/Shared%20Documents/Accessibility%20Microtrainings/Recordings/Developer%20Trainings/Accessibility-in-GitHub-Workflows-lesson-video.mp4?d=w8e0e82e4290d49bdbe1c2182c9bf4a78&csf=1&web=1
video_duration: 5 minutes
deck: Accessibility in GitHub Workflows.pptx
prev_slug: accessibility-in-code-review
prev_title: Accessibility in Code Review
next_slug: developer-accessibility-checklist
next_title: Developer Accessibility Checklist
resources:
- title: CI/CD Implementation Guides
  url: /ci-cd/setup-ci-cd.html
objectives:
- Explain what CI/CD and GitHub Actions are
- Describe the parts of a workflow file
- Run accessibility tests automatically on every push and pull request
- Read the results and reports of a workflow run
- Check a workflow against the workflow checklist
slides:
- type: title
  title: Accessibility in GitHub Workflows
  presenters:
  - Douglas Rubio, Accessibility Coach
  - Kim Lanahan-Lahti, Digital Accessibility Coordinator
- type: agenda
  title: Agenda
  header: Accessibility in GitHub Workflows
  items:
  - What CI/CD and GitHub Actions are
  - How a workflow file is built
  - Running accessibility tests automatically
  - Reading the results
  - Three code examples
  - Workflow checklist
- type: list
  title: What Are CI/CD and GitHub Actions?
  header: What Are CI/CD and GitHub Actions?
  items:
  - 'CI/CD: continuous integration and continuous delivery'
  - An automated process that builds, tests, and releases code
  - GitHub Actions is the CI/CD tool built into GitHub
  - It runs tasks for you every time the code changes
- type: list
  title: The Workflow File
  header: The Workflow File
  items:
  - A workflow is a set of instructions for GitHub Actions
  - It is written in YAML, a plain text format
  - It lives in the .github/workflows folder
  - 'on: when the workflow runs'
  - 'jobs and steps: what it does, in order'
- type: list
  title: Running Accessibility Tests
  header: Running Accessibility Tests
  items:
  - The workflow sets up the tools your project needs
  - It runs the same accessibility tests you run on your own computer
  - Tests run on every push and every pull request
  - Nobody has to remember to run them
- type: list
  title: Results and Reports
  header: Results and Reports
  items:
  - A green check means the tests passed
  - A red X means a test failed, so do not merge yet
  - Reports are saved as artifacts you can download
  - Fail the build on critical or serious issues
- type: list
  title: Code Examples
  header: Code Examples
  items:
  - 'Example 1: When the workflow runs'
  - 'Example 2: Set up and test'
  - 'Example 3: Save the report'
- type: list
  title: Workflow Checklist
  header: Checklist
  items:
  - A workflow file exists in .github/workflows
  - It runs on push and on pull requests
  - It runs the accessibility tests
  - The build fails on critical or serious issues
  - Reports are saved and reviewed
- type: list
  title: Recap
  header: Recap
  items:
  - GitHub Actions runs accessibility tests every time the code changes
  - A workflow file says when to run and what to do
  - A failed check stops a problem before it is merged
- type: list
  title: Key Takeaways
  header: Key Takeaways
  items:
  - Automation means accessibility checks are never forgotten
  - A failing build is a helpful warning, not a nuisance
  - Automated tests do not catch everything, so manual testing is still needed
- type: resources
  title: Resources
  header: Where to Learn More
  url: https://mnit-dot-a11y.github.io/ci-cd/setup-ci-cd.html
---

CI/CD stands for continuous integration and continuous delivery. It is an automated process that builds, tests, and releases code. GitHub Actions is the CI/CD tool built into GitHub, and it can run accessibility tests every time the code changes.

This lesson is written for staff who are new to accessibility. It explains how a workflow file is built, how it runs accessibility tests, and how to read the results. It ends with three code examples and a short checklist.
