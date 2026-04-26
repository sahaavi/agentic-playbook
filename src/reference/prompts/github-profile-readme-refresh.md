---
title: GitHub Profile README Refresh
tested_with:
  claude-code: "1.0.x"
  codex-cli: "0.2.x"
last_updated: 2026-04-26
status: experimental
difficulty: beginner
prerequisites: []
---

# GitHub Profile README Refresh

Use this prompt when updating a GitHub profile README so it feels like a
living technical presence, not a public resume.

## When to Use This Prompt

Use this when the user asks to update a personal GitHub profile repository,
especially `sahaavi/sahaavi`, based on new projects, writing, or current work.

Do not use this as a generic resume rewrite prompt. The goal is a profile that
is current, personal, understated, and proof-led.

## Style Anchors

Blend these three reference styles:

- [Chip Huyen](https://github.com/chiphuyen/chiphuyen) - human, memorable,
  first-person, technically credible without sounding corporate.
- [Eugene Yan](https://github.com/eugeneyan/eugeneyan) - current-work oriented,
  with writing, learning, and practical applied ML themes.
- [Sebastian Raschka](https://github.com/rasbt/rasbt) - clean, short,
  expertise-led, with links doing most of the credibility work.

The final README should feel like a working notebook and project index. It
should not feel like a LinkedIn headline, a resume summary, or a portfolio page
duplicated inside GitHub.

## The Prompt

```text
You are updating my GitHub profile README.

First inspect the existing profile README and any relevant current public
sources I point you to: my portfolio, pinned repositories, active project repos,
recent commits, and project READMEs. Use evidence from those sources. Do not
invent claims, titles, metrics, employers, production usage, or project status.

Style target:
- Blend Chip Huyen, Eugene Yan, and Sebastian Raschka.
- Keep it first-person, human, concise, and current.
- Lead with what I am exploring or building now, not a job title.
- Let links and pinned repositories carry most of the proof.
- Prefer concrete current work over broad skill lists.
- Keep unfinished projects clearly marked as in progress.
- Make the page feel like a technical working notebook, not a public resume.

Avoid:
- Resume sections such as Background, Education, Core Stack, Work Experience,
  Flagship Project, Current Build, or Earlier Proof unless I explicitly ask.
- Employer details or education details unless there is a specific reason.
- Badge walls, stats cards, long skill inventories, and generic AI buzzwords.
- Direct email exposure unless I ask for it.
- Overclaiming that a demo is production software or that an in-progress RAG
  system has completed evaluation.
- This kind of wording: "camera input, speech, retrieval, tools, confirmations,
  and backend pieces" or "boring-but-important parts." Do not reuse that framing.

Preferred structure:
1. H1 with my name.
2. Two short first-person paragraphs:
   - what kinds of systems I am interested in building;
   - what I am currently exploring or learning.
3. "Now" section with 2-3 bullets:
   - one sentence per active project or theme;
   - one compact line of links under each item.
4. Optional "Notes" or "Writing" section if there is real public writing.
5. Minimal "Elsewhere" section with portfolio and LinkedIn.

Tone rules:
- Use plain language.
- Sound curious and technically serious, not salesy.
- Use specific project names where useful.
- Cut anything that could be pasted unchanged into a resume.
- If a claim needs nuance, add the nuance.

Before editing files, show me a draft README and briefly explain how it follows
the three reference styles. Only write the file after I approve the draft.
After editing, verify Markdown rendering and links before committing.
```

## Why It Works

This prompt creates a stable style contract for future profile updates. It
separates the profile README from a resume, forces evidence-based claims, and
keeps future agents from reintroducing employer, education, stack inventory, or
sales-copy sections.

## Draft Direction for `sahaavi`

Use this as a starting shape, not as fixed copy:

```md
# Avishek Saha

I like building small AI systems around real tasks: the parts where a model has
to work with interfaces, data, tools, and human judgment instead of just
returning a polished answer.

Lately I am exploring multimodal agents, retrieval systems, and practical ways
to make AI workflows easier to inspect and improve.

## Now

- **Maintenance-Eye** is my main applied AI project: a maintenance copilot demo
  with live interaction, domain tools, and confirmation-gated actions.
  [Demo](https://maintenance-eye-swrz6daraq-uc.a.run.app) |
  [Repo](https://github.com/sahaavi/Maintenance-Eye) |
  [Case study](https://sahaavi.github.io/projects/maintenance-eye/)

- **GovtIntel** is an in-progress RAG project for federal procurement analysis.
  Right now it is focused on ingestion, retrieval, API, prompt, and test
  scaffolding.
  [Repo](https://github.com/sahaavi/GovtIntel)

- I keep project notes and writeups on applied AI systems as I build them.
  [Portfolio](https://sahaavi.github.io)

## Notes

I also have an older applied ML publication on SVM/CNN approaches for ASD
screening classification.
[Publication](https://www.mecs-press.org/ijitcs/ijitcs-v14-n4/v14n4-2.html)

## Elsewhere

[LinkedIn](https://linkedin.com/in/sahaavi)
```

## Variations

- **More minimal:** Keep only the opening, two Now bullets, and two links.
- **More Eugene Yan-like:** Add a "Writing / learning" section with recent posts
  if there are real public notes to link.
- **More Sebastian Raschka-like:** Use one expertise sentence and a short link
  list, with almost no narrative.
- **More Chip Huyen-like:** Add one genuine personal sentence, but do not force
  quirkiness.

## Example Output

A good output is under 80 lines, uses first person, links to real work, and
does not include a full background, education, employer, or core-stack section.
