# A portfolio built as a product

**Public case study · Source code remains private · Last reviewed December 19, 2026.**

My work spans brand design, product design, design systems, and building software. The portfolio needed to make my current product and engineering work easy to find while retaining the design-systems experience behind it.

This case study documents the portfolio itself: the reusable presentation system behind the work, and the boundaries that make selected evidence shareable. It is an implementation retrospective, not a claim of improved hiring outcomes.

## My role

I own the visual design and editorial direction. I use AI-assisted development to help implement and review the experience. The portfolio is an evolving React and TypeScript application, rather than a collection of disconnected project pages.

## Change the hierarchy, preserve the visual language

I chose to reorganize the work around what I build now, while preserving the portfolio’s existing visual language. The restructuring plan made the priority explicit: current engineering work should lead, working methods should demonstrate seniority, and design systems should provide depth.

That meant changing the information architecture without starting a visual redesign. The plan called for moving and reusing existing content, retaining the interactive token demo and button playground, and building shared page and project patterns.

The archived desktop capture shows the resulting emphasis: “I design and ship products” introduces the work, and High Loper leads the selected projects. Each project pairs its name with a short explanation of the work and my contribution. On mobile, those explanations stack below the project names.

![Archived desktop portfolio homepage with product-building headline and High Loper first in selected work.](media/home-desktop-archive.jpg)

*Archived review capture, not a fresh production screenshot. The hierarchy foregrounds current product work. The High Loper 1.0.0 label records the portfolio state shown here; it is not the app’s current version.*

![Archived mobile portfolio homepage with navigation, product-building headline, and stacked High Loper project description.](media/home-mobile-archive.jpg)

*Archived mobile review capture. The project’s contribution text moves below its title. This image documents that review state, not a physical-device test or a matched capture of the desktop revision.*

The tradeoff was continuity versus repositioning: the work needed a different order and clearer framing, while familiar typography, themes, and interactive examples remained part of the plan. These captures support the hierarchy decision; they do not establish improved hiring outcomes.

## A consistent structure, with room for each story

Case studies need familiar entry points: what the project was, what I contributed, what changed, and what evidence supports it. But giving every project identical content would hide the decisions that make each one worth reading.

The implementation has a shared case-study shell with configurable headlines, introductory copy, project facts, actions, and content sections. Shared page-intro, width, spacing, and link components provide a common foundation while individual stories supply their own evidence.

That creates a practical editorial boundary: the layout can be consistent without turning every project into the same narrative.

The homepage captures illustrate the project hierarchy. The example below renders the existing **CaseStudyShell**, **PageIntro**, **CaseStudyFacts**, and **CaseStudySection** components with draft High Loper content. The title, status, lead, and facts use the shared structure; the “Capture first, complete later” section supplies project-specific content.

![Local shared-component specimen showing a High Loper title and status badge, introductory copy, a two-column role and implementation facts list, and a project-specific content section.](media/shared-case-study-specimen.png)

*Actual shared components, rendered locally with draft content. This is a component demonstration, not a screenshot of the deployed portfolio or a proposed visual redesign.*

![Mobile-width rendering of the same shared case-study components, with role and implementation facts stacked in a single column.](media/shared-case-study-mobile.png)

*The same component fixture at 390 pixels wide. The facts change from two columns to one while the reading order stays the same. Headless Chromium emulation, not physical-device testing.*

## Label the evidence honestly

The media component explicitly supports “Prototype” and “Reconstructed” labels, with an instruction to use actual designed content rather than empty instruction boxes. That distinction matters: a reconstruction can explain a decision, but it should not pass as an original production capture.

The specimen above demonstrates the shared structure with project-specific content. It shows how the system supports a story without publishing the private implementation.

The information-architecture decision above is documented in the restructuring plan. No before-state image is included, so the archived homepages are not presented as a before-and-after comparison. The component demonstration is a separate, fresh local rendering.

The portfolio source stays private. This showcase contains approved writing and selected screenshots; it does not include application source code.

## What the work demonstrates

The source shows a reusable case-study system. Its release workflow is configured to build and verify the exact GitHub revision before deployment. Those are concrete implementation decisions; a fresh deployment was not run for this retrospective. Whether the portfolio helps reviewers understand my work better still needs evaluation.

I would ask a hiring reviewer to identify my role, explain a key decision, and locate supporting evidence in one project. Their answers would be more useful than assuming that a polished page communicates clearly.

For me, the portfolio is another design-engineering problem: build reusable foundations, keep the story specific, and make the evidence easy to inspect. After meaningful releases, the writing and screenshots need an editorial check before updates are published.

**Evidence baseline:** local portfolio implementation and restructuring plan, archived homepage review captures, and fresh local shared-component specimens. No application source code is included. No hiring, conversion, accessibility-conformance, or performance outcomes are claimed.

## Related showcase

[High Loper case study](https://github.com/yennie-dee/high-loper-case-study)
