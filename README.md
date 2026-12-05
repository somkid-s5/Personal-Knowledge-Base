<div align="center">

# Personal Knowledge Base

**Structured learning systems for cloud, infrastructure, security and databases**

![SMART Learning Hub product cover](assets/readme/cover.svg)

[Learning website](https://somkid-s5.github.io/Personal-Knowledge-Base/) · [Thai documentation](README.th.md)

</div>

## Overview

A curated knowledge base with five learning tracks, visual explanations, guided labs, practical troubleshooting and source-backed review. The learning material is primarily Thai, with official English technical terminology. The V2 learning website organizes chapters, labs and summaries through course-specific manifests.

> **Repository architecture:** learning system → learning layers → modules/labs/practice/QA  
> **Default explanation language:** Thai, while preserving official English technical terminology  
> **Quality model:** source-of-truth → teachable content → visual learning → practice/troubleshooting → QA

---

## Product preview

![Existing learning hub screenshot](https://raw.githubusercontent.com/somkid-s5/portfolio-site/07f798eae932ed1cb2163a86c2191651b59287e2/public/work/personal-knowledge-base.png)

## Visual learning

[Learning systems overview](./assets/visual-memory/learning-map.svg)

Start with visual explanations, read the notes, then practice and troubleshoot. Browse the [Icon-First Visual Gallery](./VISUAL-GALLERY.md) alongside the original notes and source material.

## Features and learning tracks

| Learning system | Goal | Status |
|---|---|---|
| [AWS-SAA-C03](./AWS-SAA-C03/) | AWS architecture + AWS Certified Solutions Architect – Associate | Documented learning baseline |
| [Azure-AZ-104](./Azure-AZ-104/) | Microsoft Azure Administrator | Mapped objective baseline |
| [GCP-ACE](./GCP-ACE/) | Google Cloud Associate Cloud Engineer | Mapped non-lab objectives; chapter drafts in progress |
| [ISC2-CC](./ISC2-CC/) | ISC2 Certified in Cybersecurity — current 2026 outline | Documented teaching scope: 19/19 |
| [Oracle-Database](./Oracle-Database/) | Oracle Database administration — 19c foundation + current 26ai layer | In progress: foundation mapped, newer version layer established |

![Existing learning systems visual map](assets/visual-memory/learning-map.svg)

### AWS is intentionally one system

AWS-SAA-C03/ contains all AWS learning material needed by this repository:

- 01-Certification-Core/ — current SAA-C03 scope and exam-oriented learning
- 02-Architecture-Foundation/ — Architecting on AWS 7.12.4 long-form theory
- 03-Hands-On-Projects/ — Cloud Engineer Lab Project 00–34

These are **layers of one system**, not separate AWS products in the root catalog.

---

## Repository standards

- [AGENTS.md](./AGENTS.md) — mandatory rules for humans and AI agents
- [SKILL.md](./SKILL.md) — authoring router
- [Authoring Skills](./skills/) — Internet-first and Source-ingestion workflows
- [Repository Architecture](./docs/REPOSITORY-ARCHITECTURE.md)
- [Content Standard](./docs/CONTENT-STANDARD.md)
- [Source & Fact-Checking Policy](./docs/SOURCE-POLICY.md)
- [Visual Learning Standard](./docs/VISUAL-STANDARD.md)
- [Icon-First Learning Standard](./docs/ICON-FIRST-LEARNING-STANDARD.md)
- [Visual Gallery](./VISUAL-GALLERY.md)
- [Quality Gate](./docs/QUALITY-GATE.md)
- [Current Repository Baseline Audit — 2026-10-07](./docs/REPOSITORY-AUDIT-2026-10-07.md)
- [Templates](./templates/)

Historical migration records remain under [docs/](./docs/) but are not the current architecture authority.

---

## Project structure

~~~text
<repository-root>/
├─ README.md
├─ AGENTS.md
├─ SKILL.md
├─ docs/
├─ skills/
├─ templates/
│
├─ AWS-SAA-C03/
│  ├─ README.md
│  ├─ SOURCE-MANIFEST.md
│  ├─ SYSTEM-QA.md
│  ├─ 01-Certification-Core/
│  ├─ 02-Architecture-Foundation/
│  └─ 03-Hands-On-Projects/
│
├─ Azure-AZ-104/
│  ├─ README.md
│  ├─ SOURCE-MANIFEST.md
│  ├─ AZ104-QA-MATRIX.md
│  ├─ CURRENTNESS-2026.md
│  └─ interactive/
│
├─ GCP-ACE/
│  ├─ README.md
│  ├─ SOURCE-MANIFEST.md
│  ├─ ACE-100-PERCENT-QA-MATRIX.md
│  ├─ Module-01-...
│  └─ Lab-Guide-TH/
│
├─ ISC2-CC/
│  ├─ README.md
│  ├─ SOURCE-MANIFEST.md
│  ├─ SOURCE-COVERAGE.md
│  ├─ CURRENT-EXAM-MAP.md
│  └─ SYSTEM-QA.md
│
└─ Oracle-Database/
   ├─ README.md
   ├─ SOURCE-MANIFEST.md
   ├─ SOURCE-COVERAGE.md
   ├─ VERSION-MAP.md
   ├─ 19c-to-26ai-DELTA.md
   ├─ 01-Core-Architecture/
   ├─ ...
   ├─ 09-Oracle-26ai-Current/
   ├─ 10-Labs/
   └─ SYSTEM-QA.md
~~~

## Why Learning-System First

The old provider-first model (AWS/Courses, AWS/Certifications, AWS/Projects) was technically tidy but poor for learner navigation: one cloud appeared as several unrelated products.

The current rule is:

> **One learner goal = one top-level learning system.**

A system may contain multiple source layers internally. For example, a current certification can use a historical course for deep theory and a project track for hands-on practice without exposing three separate root packages.

If a future topic or certification becomes a real learning goal, create another explicit system such as `Linux-Administration` or `ISC2-CISSP`. Do not add a top-level folder merely because a PDF, ebook or course exists in Drive.

---

## Two ways to build new content

1. **Internet-first** — build from the current official exam guide, learning path, syllabus and product documentation.
2. **Source-ingestion** — start from user-supplied PDFs/slides/docs/course files, reconstruct the learning material faithfully, then add clearly separated current verification where needed.

See [SKILL.md](./SKILL.md).

## Content quality expectations

A strong learning system should answer:

1. What problem does this solve?
2. How does it work?
3. When should I choose it — and when not?
4. What are the tradeoffs?
5. What does the request/data/identity path look like?
6. What commonly fails and where should I check first?
7. What security, availability and cost implications matter?
8. What should I be able to explain or do after learning it?

Diagrams are part of the explanation when relationships or flows matter.

## Accuracy and maintenance

- Prefer current official vendor documentation for changing technical facts.
- Record exam/course verification dates.
- Keep historical/versioned sources identifiable instead of silently rewriting history.
- Do not store secrets, exam dumps, hidden grader logic or unlicensed proprietary figures.
- Treat Verified as a scope/date claim backed by source and QA evidence, never as permanent truth.

---

> Open the repo → choose one active learning goal → follow one coherent path. Google Drive remains the broader source library; GitHub contains the curated knowledge systems.

## Verification and current work

The October 30 GCP ACE updates add draft compute-resources content and register open QA gaps. These are drafts, not a claim of complete or cloud-verified training. The [Full Content QA report](docs/FULL-CONTENT-QA-2026-10-21.md) distinguishes vendor-confirmed facts, automated checks and sandbox work still required. Review the individual track manifests and QA records before relying on a scope claim.

## Learning website V2

Open the [Smart Learning Hub](https://somkid-s5.github.io/Personal-Knowledge-Base/) and follow the course-specific `course.yaml` learning paths. See [V2 organization](docs/KNOWLEDGE-BASE-V2.md) and the [content duplication audit](docs/CONTENT-AUDIT-V2.md) for maintenance context.


<!-- readme-gallery:start -->
## Live website screenshots

Captured from the public website by the repository screenshot workflow.

### Learning dashboard

![Learning dashboard](assets/readme/screenshots/home.png)

<!-- readme-gallery:end -->

## Tech stack and verification

Markdown, SVG learning visuals, course manifests, a GitHub Pages learning website and GitHub Actions quality workflows. See [current CI](https://github.com/somkid-s5/Personal-Knowledge-Base/actions) for run results; successful builds do not prove factual accuracy or lab execution.
