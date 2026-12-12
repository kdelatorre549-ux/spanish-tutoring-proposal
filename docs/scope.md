# Project Scope Statement: Hablemos con Karen

**Project manager:** Karen De La Torre
**Course:** CMPA 3301, Texas Tech University (Late Fall 2026)
**Version:** 2.0, revised for Project 03

---

## 1. Project Purpose

Hablemos con Karen is a small online Spanish tutoring business. Right now, new students find it only through word of mouth, and there is no single place to send someone who asks, "What do your lessons look like?"

This project creates a simple two-page website that explains the lessons, introduces the tutor and gives the business a professional link to share. In the language of *Project Management for the Unofficial Project Manager*, the **"why"** of this project is trust: a prospective student should be able to decide in under two minutes whether these lessons fit them.

## 2. Objectives

The project is done when it meets these SMART objectives:

| # | Objective | Measure |
|---|-----------|---------|
| 1 | Publish a two-page website (Home and About) | Both pages are live on GitHub Pages by the end of the term |
| 2 | Explain the three lesson types clearly | A first-time visitor can name the three lesson types after one visit to the homepage |
| 3 | Use one consistent visual design | Both pages are styled by a single external `style.css` file |
| 4 | Meet basic accessibility standards | Semantic HTML landmarks, a skip link, visible focus styles, and text that keeps readable contrast |
| 5 | Document the project like a professional | The repository includes a README plus scope, plan and retrospective documents |

## 3. Stakeholders

| Stakeholder | Role | What they need |
|-------------|------|----------------|
| Karen De La Torre | Project manager, developer, tutor | A site she can share with students and show in her portfolio |
| Prospective students | Primary audience | A quick, clear picture of the lessons and the tutor |
| Current students | Secondary audience | A link to share with friends and coworkers |
| Course instructor | Reviewer | Evidence of project management and web skills from the course |

## 4. Deliverables

1. `index.html` — homepage with a hero message, the three lesson types and a "how it works" section
2. `about.html` — tutor biography, teaching approach and a link back to the lessons
3. `style.css` — one external stylesheet shared by both pages
4. `README.md` — the repository's front page, linking to the live site and the `docs/` folder
5. `docs/scope.md`, `docs/plan.md`, `docs/retrospective.md` — project management documentation
6. A live site published with GitHub Pages

## 5. In Scope

- Two static HTML pages connected by a shared navigation bar
- A responsive layout that works on phones and laptops
- Written content for lessons, the teaching approach and the tutor's background
- Hosting on GitHub Pages and version control with Git and GitHub Desktop

## 6. Out of Scope

These items were deliberately left out so the project could finish on time. They are listed as future phases instead:

- Online booking or a scheduling calendar
- Payments, pricing pages or invoices
- A contact form or anything that collects personal information
- Student accounts, logins or a lesson library
- A custom domain name
- Content in Spanish (a bilingual version is a strong idea for Phase 2)

## 7. Assumptions

- GitHub Pages stays free for public repositories.
- The site needs no server-side code; HTML and CSS are enough.
- Karen writes all of the content herself and uses no photos she doesn't own.

## 8. Constraints

- **Time:** the project shares a busy schedule with work, other classes and app development, and was finished after the original due date.
- **Budget:** $0. Only free tools are used (VS Code, GitHub Desktop, GitHub Pages).
- **Skills:** HTML and CSS only, with no JavaScript frameworks, to match the course's scope.

## 9. Success Criteria

- Both pages load from the live GitHub Pages URL with no broken links.
- Navigation works in both directions between Home and About.
- Both pages share one stylesheet and look like the same site.
- The repository is public and its README explains the project to a stranger.

## 10. Revision Notes (from Assignment 03 to this version)

- **Narrowed the scope.** Booking, payments and a contact form moved from "maybe" to **Out of Scope**, so the core deliverables could actually ship.
- **Made the objectives measurable.** Each objective now has a measure in the table above, instead of general goals like "look professional."
- **Added accessibility** as an explicit objective rather than an afterthought.
- **Named the audiences** separately (prospective students, current students, instructor) because each one needs something different from the site.
