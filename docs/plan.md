---
title: Portfolio Plan
description: Design and usability plan for The Future of AI Careers.
---

# Portfolio Plan

## Target role, reader, and goal

**Target roles:** AI Engineer and AI Forward Deployed Engineer.

**Primary reader:** A student, early-career applicant, or career explorer who wants to understand what these roles involve and how to prepare for them.

**Goal:** Help readers compare the two roles, understand the skills they share and the skills that differ, and identify a realistic next step they can take to build relevant experience. The site should feel clear, credible, and practical rather than like a collection of technical buzzwords.

## Layout options considered

| Option | What it looks like | Strengths | Trade-offs |
| --- | --- | --- | --- |
| Editorial role cards | Separate role pages with short sections, clear headings, and cards for responsibilities and skills | Easy to scan, visually consistent, and works well on phones | Readers must move between pages to compare details |
| Side-by-side comparison | A table with role columns and rows for focus, daily work, skills, and pathways | Makes similarities and differences visible in one place | Wide tables can be difficult to read on small screens |

**Decision:** Keep the editorial role cards as the main way to explore each career, and use the existing side-by-side comparison tool when readers want to compare roles. This combination supports two different reading needs: exploring one career in detail and making a direct comparison. The restrained neutral palette, strong headings, and consistent spacing should make the site feel organized, modern, and research-focused.

## Tools and why they fit

- **VitePress and Markdown:** Keep research pages readable, organized, and easy to update.
- **Vue:** Power the reusable interactive comparison component.
- **GitHub and GitHub Pages:** Track changes, review issues, and publish the documentation site.
- **Browser keyboard and responsive checks:** Test navigation, selection controls, and layouts without assuming every visitor uses a mouse or a large screen.

## User stories and checks

1. **As a career explorer,** I want to compare AI Engineer and AI Forward Deployed Engineer so I can understand how their responsibilities and skills differ.
   - Check: The comparison page lets me select both roles and shows their focus, typical work, and key skills in separate columns.
   - Check: The page explains that salary and occupational statistics are broad references, not guaranteed pay for either job title.

2. **As a student,** I want to see the skills shared by the two roles so I can decide what to learn first.
   - Check: The role pages identify common foundations such as programming, APIs, testing, and problem-solving.
   - Check: The comparison makes role-specific emphasis visible, including customer collaboration and deployment for Forward Deployed Engineering.

3. **As a first-time visitor,** I want clear navigation and page headings so I can find a role without guessing where information is located.
   - Check: The main navigation links to AI Careers, Skills, Industry Trends, Resources, and Career Insights.
   - Check: Each page has a descriptive title and links back to related sections.

4. **As a phone user,** I want the site to remain readable without horizontal page scrolling so I can use it on a small screen.
   - Check: At a narrow viewport, career cards and content sections stack into one column.
   - Check: Comparison tables remain usable inside their own horizontally scrollable area, and controls remain visible and operable.

5. **As a reader using only a keyboard,** I want to reach and operate the comparison controls without a mouse.
   - Check: I can use Tab and Shift+Tab to reach each career choice.
   - Check: Enter or Space changes a choice, and the selected state is communicated with an accessible pressed state.
   - Check: Focus remains visible and the table updates after each selection.

## One site idea explained: reusable component and state

The Career Comparison page uses a reusable Vue component named `CareerCompare`. A component is a self-contained piece of the page that can be maintained separately from the Markdown content. The component stores the selected career IDs in Vue state. When a reader selects or deselects a career, the state changes and the comparison table updates to show the selected roles. The component limits the comparison to two or three roles, which keeps the table focused. The current default selection is AI Engineer and AI Forward Deployed Engineer.

## AI-assisted review and decisions

AI can help review the plan one decision at a time, but suggestions should be checked before implementation.

- **Layout decision:** Keep role cards plus a comparison table. Check that the cards are easy to scan and that the comparison actually reduces the effort needed to compare two roles.
- **Keyboard decision:** Test the buttons with Tab, Shift+Tab, Enter, and Space. Confirm that the selected state is announced and focus is visible.
- **Phone decision:** Test a narrow screen and a larger screen. Check that cards stack, text remains readable, and the comparison table can scroll within its container.
- **Privacy decision:** Do not collect names, email addresses, or personal career selections just to measure page use. If analytics are added, use an approved privacy-conscious tool, disclose the measurement, and collect only aggregate events such as visits to the comparison page.
- **Code decision:** Review any AI-suggested code, run the site build, and test the changed behavior in a browser before accepting it.

## Measurement

The main success measure is whether visitors can complete the comparison task. A simple usability check is to ask a few classmates to find both roles, compare their skills, and identify one next learning step. Record whether they complete each task and where they hesitate. If approved analytics are available, an aggregate count of visits to the comparison page can provide additional context; it should not replace direct usability testing.

## Peer feedback and revision record

**Status: Awaiting classmate feedback.** The assignment asks a classmate to explain one user story and how they would test it. Do not treat this section as completed until a real classmate has reviewed the plan.

- Reviewer: To be added after the classmate review.
- Story discussed: To be added.
- How the classmate would test it: To be added.
- Change made to this plan or site after the feedback: To be added.
- If no change is made, explain why: To be added.

## Existing project links

- [Project repository](https://github.com/GuilbertH19/ai-career-research)
- [Published documentation site](https://guilberth19.github.io/ai-career-research/)
- [Career comparison page](https://guilberth19.github.io/ai-career-research/career-insights/compare)
