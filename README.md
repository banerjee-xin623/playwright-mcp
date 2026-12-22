<h1 align="center">Playwright Mcp - Browser Automation Server for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-44cc11?style=flat" alt="Version 2026"></p>

<p align="center"><i>Playwright Mcp, browser automation server, AI agent tools, web navigation, form filling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Playwright Mcp on Windows, reference page banner" width="100%"></p>

<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://banerjee-xin623.github.io/playwright-mcp/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A QA automation engineer who builds agent driven test workflows, the user has run Playwright Mcp for about eight months and uses it daily to drive web navigation, form filling, and screenshot capture for review bots and reporting scripts.

## Opening question

> Q: What does a normal day with Playwright Mcp actually look like for you?

Most mornings start with the browser_navigate and browser_click tools driving a staging site while an agent walks through checkout flows. The screenshot tool fires after each step so I can eyeball what the agent saw. It replaced a pile of brittle selectors in my scripts.

## On the workflow

> Q: How do you start a new project in Playwright Mcp?

> Q: What does the middle of a working session look like?

> Q: How do you wrap up and hand things off?
​
I point the server at a clean browser profile and define the first navigation target in the agent prompt. The browser_snapshot tool gives me an accessibility tree up front, which tells me whether the page is even usable before I write any flow logic.
​
Mid session is mostly browser_type for forms and browser_wait_for when the page lags. When something breaks I call browser_snapshot again rather than guessing. Reading the tree beats staring at logs, and the agent can recover from a bad click on its own.

I capture a final screenshot per scenario and save the snapshot output alongside it as the record. The trace goes into the ticket. If a run fails, the last screenshot usually explains why without rerunning anything.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Snapshots | worth learning early |
| Selectors | overrated once snapshots work |
| Waiting | best kept explicit |
| Screenshots | cheap insurance, take more |
| Headless mode | fine until debugging starts |

## Closing question

> Q: What would you tell someone starting with Playwright Mcp today?

> Q: What would you tell someone starting with Playwright Mcp today?

Adopt browser_snapshot as your first move in every session, not your fallback. Read the accessibility tree before touching a single selector. That one habit saves hours of guessing and keeps the agent grounded in what is actually on the page.

## Notes

Playwright Mcp is an open source project built on Microsoft's Playwright. Microsoft, Playwright, and Windows are trademarks of their respective owners. This page is an independent write up and is not affiliated with or endorsed by Microsoft.

<!-- m:dfc5ab0248 -->
