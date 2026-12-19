---
name: lynx-archive-design
description: Project-specific design and quality rules for the LYNX Archive website. Use whenever changing its HTML, CSS, layout, copy, navigation, or interactions.
---

# LYNX Archive Design Skill

This project is a fictional public archive catalogue, not a SaaS landing page, portfolio, game HUD, or marketing dashboard.

## Direction

Design it as a credible records-office interface from the late 2000s / early 2010s: practical, quiet, information-dense, and slightly institutional. The interface should feel like a maintained public index, not a themed escape-room prop.

Current approved direction:
- cool mineral grey and blue-grey surfaces;
- dark navy text and header;
- one restrained oxide-red accent for selected states and important references;
- compact, legible sans-serif interface typography; monospaced text only for IDs, filenames, dates, and technical metadata;
- square or minimally rounded geometry, fine rules, strong alignment;
- lists and real tables where the content is a catalogue.

Do not repeat the previous cream-paper / oversized-serif editorial design. Do not switch to a black neon terminal. Do not imitate a contemporary SaaS landing page.

## Non-negotiable content rules

- Preserve all existing public record links, labels, descriptions, and category assignments unless the source files prove a correction is needed.
- Never invent evidence, file counts, dates, status values, people, testimonials, metrics, or archive events.
- Keep the ARG fictional and preserve the author's mystery. The page may catalogue evidence but must not explain its solution.
- Never expose material from the private author repository.
- No visitor tracking, analytics, remote fonts, or third-party scripts.

## Anti-template rules

- No repeated card grid for a document register.
- No decorative pill badges, icon tiles, gradients, glass panels, glows, fake metrics, giant ornamental numerals, or generic feature sections.
- Do not use a dark terminal aesthetic by reflex.
- Avoid putting an uppercase eyebrow above every heading.
- Decoration must communicate real metadata or state. Remove anything that does not help locate, compare, or understand a record.
- Avoid generic marketing copy and exaggerated claims.

## Implementation and review

1. Inspect the existing HTML, links, content, and workflow before editing.
2. Decide the visual direction from the archive's purpose and record content before writing CSS.
3. Keep the implementation static and dependency-free unless a real requirement justifies a dependency.
4. Use semantic headings, native links and buttons, visible keyboard focus, readable contrast, and touch targets of at least 44px on mobile.
5. Keep the catalogue usable at narrow mobile widths. No horizontal page overflow.
6. Search and filters must work; result counts must match visible records. Preserve filter state in the URL when practical.
7. Respect prefers-reduced-motion. Never use transition: all.
8. Verify record count, every href, search, filters, keyboard access, and mobile layout after changes. Do not claim a visual browser review unless a rendered page was actually inspected.

## Design-method reference

This project-specific skill uses the decision-first audit approach described by [Frontend Craft](https://github.com/nattergabriel/frontend-craft). This file is a project-specific adaptation, not a copy of that repository.
