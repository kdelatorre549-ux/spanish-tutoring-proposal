# Project Plan: Hablemos con Karen

This plan follows the "Plan" phase of *Project Management for the Unofficial Project Manager* (Chapter 4): break the work into manageable pieces, put the pieces on a schedule, and decide ahead of time how to handle the risks most likely to knock the project off course.

---

## 1. Work Breakdown Structure (WBS)

The project is broken into five work packages. Each task is small enough to finish in one sitting.

### 1.0 Initiate
- 1.1 Define the project's purpose and audience
- 1.2 Write the Project Scope Statement (Assignment 03)
- 1.3 Revise the scope after peer review (Assignment 04)

### 2.0 Plan
- 2.1 Build this Work Breakdown Structure
- 2.2 Create the task schedule
- 2.3 Complete the TAME risk analysis

### 3.0 Build the Website
- 3.1 Create the GitHub repository and clone it with GitHub Desktop
- 3.2 Sketch the layout for both pages on paper
- 3.3 Write the content (lessons, how it works, biography, approach)
- 3.4 Code `index.html` with semantic HTML
- 3.5 Code `about.html` using the same header, navigation and footer
- 3.6 Write `style.css` (colors, fonts, layout, mobile breakpoint)

### 4.0 Test and Launch
- 4.1 Check every link on both pages
- 4.2 Test on a phone-sized and a laptop-sized screen
- 4.3 Test keyboard navigation (Tab, the skip link, focus outlines)
- 4.4 Turn on GitHub Pages and confirm the live URL works

### 5.0 Document and Close
- 5.1 Write `README.md` with links to the live site and the docs
- 5.2 Write the project retrospective
- 5.3 Submit the repository link in Canvas

## 2. Task Schedule

| WBS | Task | Estimated time | Depends on | Status |
|-----|------|----------------|------------|--------|
| 1.1–1.2 | Purpose and scope statement | 3 hrs | — | Done |
| 1.3 | Scope revision after peer review | 1 hr | 1.2 | Done |
| 2.1–2.3 | WBS, schedule and risk analysis | 2 hrs | 1.3 | Done |
| 3.1 | Repository setup | 0.5 hr | 2.1 | Done |
| 3.2–3.3 | Layout sketch and content writing | 2 hrs | 1.3 | Done |
| 3.4–3.5 | HTML for both pages | 3 hrs | 3.3 | Done |
| 3.6 | Stylesheet | 2.5 hrs | 3.4 | Done |
| 4.1–4.3 | Testing | 1 hr | 3.6 | Done |
| 4.4 | GitHub Pages launch | 0.5 hr | 4.1 | Done |
| 5.1–5.2 | README and retrospective | 2 hrs | 4.4 | Done |
| 5.3 | Submit in Canvas | 0.25 hr | 5.1 | Done |
| | **Total** | **≈ 17.75 hrs** | | |

**Critical path:** scope → content → HTML → CSS → testing → launch → submission. A delay in any of these delays the whole project, so they get scheduled first; the documentation can overlap with them.

## 3. Risk Analysis (TAME)

For each risk, the TAME framework picks one of four responses:

- **T**ransfer: hand the risk to someone (or something) better able to handle it
- **A**ccept: acknowledge the risk and live with it if it happens
- **M**itigate: lower the chance of the risk or the damage it would do
- **E**liminate: change the plan so the risk can't happen

| # | Risk | Likelihood | Impact | Response | Action |
|---|------|------------|--------|----------|--------|
| 1 | Not enough time because of work, other classes and app projects | High | High | **Mitigate** | Break the work into one-sitting tasks (see WBS) and finish the critical path first |
| 2 | Scope creep: adding booking, payments or a contact form | Medium | High | **Eliminate** | Moved these features to *Out of Scope* in the scope statement |
| 3 | Losing work or breaking a working page | Medium | Medium | **Mitigate** | Commit with GitHub Desktop after every finished task, so any version can be restored |
| 4 | Site hosting goes down or costs money | Low | Medium | **Transfer** | Host on GitHub Pages, so GitHub is responsible for uptime and serving the site |
| 5 | Design looks different between the two pages | Medium | Medium | **Eliminate** | Use one external `style.css` file and the same header and footer on both pages |
| 6 | Site is hard to use with a keyboard or on a phone | Medium | Medium | **Mitigate** | Semantic HTML, a skip link, focus outlines and a mobile breakpoint, checked in task 4.3 |
| 7 | Small visual quirks on older browsers | Low | Low | **Accept** | Test in current Chrome and Safari; older browsers still get readable content |
| 8 | Collecting student contact details creates privacy obligations | Low | High | **Eliminate** | No forms on the site; any sign-ups are handled in a later phase |

## 4. Communication and Check-ins

As a one-person project, the "team meeting" is a weekly check: compare the schedule above to what's actually done, and write down any changes in the commit history. Course feedback from peers and the instructor counts as the stakeholder review.
