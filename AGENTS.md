# Education Site — Working Instructions

## Purpose

This repository is Ronan Downes's working education and interview-preparation site. It is a professional notebook, not a public marketing site. Keep it fast to scan, easy to edit, and useful immediately before or during interview preparation.

## Information Architecture

The five permanent learning domains are the only main navigation items:

1. Teaching, Learning and Assessment — `domains/teaching.md`
2. Relationships and Communication — `domains/relationships.md`
3. Inclusion and Differentiation — `domains/inclusion.md`
4. Whole-School Contribution — `domains/school.md`
5. Professional Practice and Development — `domains/professional.md`

Each domain starts with Competency questions, followed by Themes, Professional knowledge, Practical examples and Further practice. The dropdown links to these sections directly; do not replace it with a generated list of question headings.

The five learning domains are organisational categories, not an official interview board marking scheme. Keep any ETB competency framework separately labelled. Preserve original workbook question IDs Q01–Q100; distinguish practice questions from verified interview wording. Where a question spans domains, give it a primary home and cross-link rather than duplicate it.

## Navigation Rules

- The five-dot logo opens the Well Connected Education resource menu, with the Education Manifesto homepage as its first link. Keep the main navigation to five domains only.
- Themes are the primary study entry point. Each substantial theme can acquire its own page when needed, starting with Dyslexia under Inclusion and Differentiation.
- Keep professional knowledge separate from authentic evidence and practice questions. Reuse explanations through links rather than creating competing copies.
- Use stable explicit section IDs: competencies, themes, knowledge, examples, questions. Preserve existing page URLs and content.
- Keep Stories, recording tools, Word Wall, Profiles, Plans, Subjects, Resources and Policies available through the homepage or contextual links, not as additional top-level tabs.
- The original eight domain notes are retained as linked detail pages; they are not the top-level architecture.
- Use a compact mobile-friendly menu and keep keyboard navigation accessible.
- Do not publish private interview recordings, identifiable student information, or confidential school records.

## Profiles

**Class Profiles** are practical planning documents. They should capture the learner picture that changes teaching: starting point, strengths, needs, barriers, misconceptions, support, challenge and evidence of progress. Use synthetic data only; do not publish identifiable student information.

**School Profiles** are interview-preparation documents. They should capture ethos, mission, school type, curriculum, inclusion, priorities, policies, community links and—most importantly—the connections between the school and Ronan's own experience.

A school profile is not merely a history of the school. Keep asking: **what does this tell me about the school, and what evidence from my own experience connects to it?**

## Where Content Belongs

Use the five domains as the default filing system. The older pages below remain linked source material.

**Professional Responsibility & School Community** is the home for:
- collaboration with colleagues and management
- professional conduct and contribution
- teaching experience evidence
- extracurricular contribution
- school-specific fit
- interview opener and closer
- questions to ask the school
- links to school profiles where relevant

**Up Next** is for:
- the current build/read/preparation priority
- a very short queue of what comes immediately after it
- links into the relevant working page or resource

**Resources** is for:
- authoritative or high-value source documents
- embedded document viewing where practical
- adjustable summaries for rapid recall and deeper study
- source links and brief metadata

**Profiles** is the home for:
- class profiles
- school profiles
- learner-context summaries
- school-context summaries used for interview preparation

Keep **school sector/governance** separate from **ethos/patronage**. Voluntary secondary and denominational are related concepts but are not synonyms.

**Policies** is for authoritative or frequently used documents and links. Keep it curated around practical shelves such as school-specific reports, inspection/SSE, curriculum/reform, assessment/feedback and AEN/inclusion.

## Word Walls

The existing domain notes retain their Word Walls; the five hubs organise their use. The wall should use the user's settled interview language and display useful occurrence counts where those counts are being maintained.

Word Wall terms should reinforce the answers below them. Where a wall term occurs naturally in an answer, bolding may be used to strengthen visual retrieval. Do not force vocabulary into answers merely to increase counts.

Keep Word Walls compact enough to print cleanly. Avoid wrapping a usage count onto a line by itself.

## Content Style

- Write for oral recall, not essay reading.
- Write key notes as complete, speakable sentences so sentence-by-sentence reveal supports genuine retrieval practice rather than exposing fragments.
- Prefer a strong interview question as an H2/H3 heading according to the current page pattern.
- Keep answers concise, concrete and reconstructable from headings.
- Preserve Ronan's own teaching language and examples where possible.
- Avoid generic educational jargon unless it adds precision.
- Distinguish clearly between low-level classroom practice, policy/procedure questions, safeguarding, SEN/AEN, and whole-school responsibilities.

## Interview Question Heading Syntax

Use one simple editable convention for interview questions:

`## Short handle | Concise interview question?`

Rules:

- Use the ordinary keyboard **pipe** as the structural separator: ` | `.
- Keep the short handle brief, normally **one to four words**. It is the dropdown label.
- Keep the question on the right concise and natural enough to be asked aloud in an interview.
- The live page displays the question; the dropdown displays the short handle.
- Do not use a comma, full stop or colon as the structural separator.
- Legacy headings using an em dash or spaced hyphen may still be interpreted during migration, but new and edited interview questions should use ` | `.
- Do not use `|` inside the short handle itself. Ordinary hyphens inside words such as `low-level` are fine.

Example:

`## Positive relationship | When has a positive relationship helped with classroom management?`

## Editing and Publishing

- Core content lives in Markdown under `content/` and shared interview chunks may live in `_includes/`.
- `_layouts/doc.html` controls the main site navigation and document shell.
- `assets/navigation.js` controls mobile navigation and may apply compact information-architecture corrections before dynamic menus are rebuilt.
- `assets/doc-page.js` may apply small live navigation corrections and page-specific enhancements.
- `assets/styles.css` controls the desktop/mobile navigation and document appearance.
- `.pages.yml` supports browser-based editing through Pages CMS and should mirror the current content architecture when material editing collections change.
- GitHub Pages publishes from `main` at the repository root.
- Preserve the `noindex,nofollow` setting while this remains a working preparation site.
- Do not add student names, confidential student information, or sensitive school records to the public repository.

## Change Discipline

When reorganising navigation, do not delete useful content merely because a top-level tab disappears. Re-link it from the appropriate interview area, Up Next, Resources, Profiles shelf or homepage launchpad. Prefer a small number of durable categories over creating new categories for individual interview questions or schools.

## Scope discipline

Maintain a balanced professional manifesto. New interview questions supplement the existing banks; do not allow recency alone to change the relative importance of domains. Preserve source distinctions and question IDs. Never publish confidential recruitment material or private recordings.
