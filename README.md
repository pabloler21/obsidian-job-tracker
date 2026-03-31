---
title: obsidian-job-tracker
tags:
  - claude-code
  - slash-commands
  - obsidian
---

# obsidian-job-tracker

A set of Claude Code slash commands that turn your Obsidian vault into a structured job search system. Track job postings, guide application form fills, log interviews, and run CV gap analysis — all from the terminal, with notes saved automatically in Obsidian-flavored Markdown.

---

## Overview

Job searching involves a lot of repetitive data entry across browser tabs, spreadsheets, and documents. This project replaces that friction with three slash commands that Claude Code executes conversationally:

| Command | Purpose |
|---|---|
| `/track-job <url>` | Save a job posting to your vault with CV match analysis |
| `/apply-job <url>` | Walk through the application form field by field |
| `/interview` | Log a completed interview into the relevant application note |

Each command reads and writes structured Markdown files directly into an Obsidian vault, so your notes stay queryable, linkable, and version-controllable.

---

## Requirements

- [Claude Code](https://claude.ai/code) installed and authenticated
- [Obsidian](https://obsidian.md/) with a vault at `C:\Users\<you>\Desktop\obsidian_notes\`
- [Defuddle CLI](https://github.com/kepano/defuddle) — used to extract clean Markdown from job post URLs

---

## Repository structure

```
obsidian-job-tracker/
├── commands/               # Original flat command files (legacy)
│   ├── apply-job.md
│   ├── interview.md
│   └── track-job.md
├── apply-job/
│   └── SKILL.md            # apply-job with YAML frontmatter wrapper
├── interview/
│   └── SKILL.md            # interview with YAML frontmatter wrapper
├── track-job/
│   └── SKILL.md            # track-job with YAML frontmatter wrapper
└── README.md
```

Each `SKILL.md` contains a YAML frontmatter block (`name` + `description`) followed by the full command content. This format is required by the Claude Code Superpowers skill loader, which uses the frontmatter to index and describe skills before loading them on demand.

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/pabloler21/obsidian-job-tracker
   cd obsidian-job-tracker
   ```

2. Copy the skill folders to your Claude Code skills directory:
   ```bash
   cp -r apply-job interview track-job ~/.claude/commands/
   ```

3. Restart Claude Code. The three commands will be available immediately.

> **Vault path:** The commands are currently hardcoded to `C:\Users\pablo\Desktop\obsidian_notes\Job Search\`. If your vault lives elsewhere, update the path in each `SKILL.md`.

---

## Commands

### `/track-job <url>`

Saves a job posting as a structured note in your vault and runs a CV gap analysis against it.

**What it does:**

1. Runs `defuddle` on the URL to extract clean content — company, role, tech stack, description, post date.
2. Asks three follow-up questions: whether you've already applied, whether you have a referral, and who posted the job.
3. Creates or updates three Obsidian notes:
   - `Applications/<company> - <role>.md` — the main application note with frontmatter, role description, tech stack, and a CV match analysis section.
   - `Companies/<company>.md` — a company profile note (created only if it doesn't exist).
   - `Contacts/<referral>.md` — a contact note for the referral (created only if provided and doesn't exist).
4. Reads `CV.md` from your vault and estimates a match percentage against the job post, then identifies up to five skill gaps with concrete, actionable learning resources.

**Application note structure:**

```markdown
---
company: Acme Corp
role: Data Engineer
post_date: 2026-03-31
application_date: null
status: Saved
tech_stack:
  - Python
  - Spark
referral: null
posted_by: null
post_url: https://...
---

## Role description
## Tech stack
## Notes
## CV Match Analysis
```

---

### `/apply-job <url>`

Guides you through filling out a job application form, field by field, using a persistent user profile.

**What it does:**

1. Extracts job details from the URL using `defuddle`.
2. Checks `Applications/` for an existing note for this job. If one exists, asks whether to update or create a new entry.
3. Loads `user-profile.md` from your vault. If it doesn't exist, collects your contact details interactively (name, email, phone, LinkedIn, GitHub, portfolio, CV path, cover letter base) and saves them — so you're never asked twice.
4. Opens the application URL in your default browser, then walks through each form field with the exact value to enter.
5. For fields not covered by your profile (e.g. years of experience, work authorization), it asks once and offers to save the answer to your profile under `## Additional fields`.
6. If the form has a cover letter field, it generates a tailored version combining your cover letter base with the company name, role, and job description highlights — presented for review before you paste it.
7. Prints a full form summary before you submit. **You click Submit manually.**
8. Creates or updates the application note in `Applications/`.

**User profile location:** `Job Search/user-profile.md`

---

### `/interview`

Logs a completed interview into the corresponding application note.

**What it does:**

1. Lists all `.md` files in `Applications/` and asks which one the interview belongs to.
2. Collects interview details one at a time: type (HR / Technical / Case / Final Round), duration, interviewer name and role, questions asked, moments where you stumbled, follow-up commitments, next steps mentioned, and a self-rating out of 5.
3. Updates the application note:
   - Sets `status: interviewed` in frontmatter (only if not already at a later stage like `offer` or `accepted`).
   - Sets `last_interview_date` to today.
   - Appends a dated entry to an `## Interview Log` section at the bottom of the file.

**Interview log entry format:**

```markdown
### 2026-03-31 — Technical

- **Duration:** 45 min
- **Interviewer:** Jane Doe — Engineering Manager
- **Questions asked:**
  - Explain how you'd design a data pipeline for X
  - ...
- **Where I stumbled:** Couldn't recall CAP theorem details
- **Things to follow up on:** Read up on distributed consistency models
- **Next steps:** Second round in two weeks
- **Self-rating:** 3/5
```

---

## Vault structure

After using the commands, your vault will look like this:

```
Job Search/
├── user-profile.md
├── Applications/
│   ├── Acme Corp - Data Engineer.md
│   └── Globex - Backend Engineer.md
├── Companies/
│   ├── Acme Corp.md
│   └── Globex.md
└── Contacts/
    └── Jane Doe.md
```

All notes use YAML frontmatter, making them compatible with Obsidian's **Bases** plugin or **Dataview** for building dashboards and filtered views over your application pipeline.

---

## How the CV analysis works

`/track-job` reads `CV.md` from your vault root and compares it against the extracted job description. It estimates an overall match percentage and surfaces up to five high-priority skill gaps, each paired with a specific learning resource (docs page, course, or project type). The analysis is written directly into the application note so it's available every time you revisit it.

---

## SKILL.md format

Each command is packaged as a `SKILL.md` file inside its own folder. The format looks like this:

```markdown
---
name: track-job
description: Use when you want to save a job posting to your Obsidian vault, including role details, company and contact notes, and an automatic CV gap analysis.
---

<full command content here>
```

The YAML frontmatter serves two purposes:
- **`name`** — the slash command identifier (e.g. `/track-job`)
- **`description`** — a one-sentence summary used by the skill loader to decide relevance before loading the full content

The body after the frontmatter is the exact instruction set that Claude Code follows when the command is invoked.

---

## Changelog

### SKILL.md wrappers added

Each command in `commands/` was wrapped into its own folder with a `SKILL.md` file:

| Folder | Frontmatter `name` | Frontmatter `description` |
|---|---|---|
| `apply-job/` | `apply-job` | Use when you want step-by-step guidance to fill out a job application form, with values drawn from your saved user profile and a tailored cover letter if needed. |
| `interview/` | `interview` | Use when you have completed a job interview and want to log the details into the relevant application note in Obsidian. |
| `track-job/` | `track-job` | Use when you want to save a job posting to your Obsidian vault, including role details, company and contact notes, and an automatic CV gap analysis. |

**Step by step:**

1. Read the content of each file in `commands/` (`apply-job.md`, `interview.md`, `track-job.md`).
2. For each command, create a new folder at the project root with the same name as the file (without `.md`): `apply-job/`, `interview/`, `track-job/`.
3. Inside each folder, create a `SKILL.md` file structured as:
   - A YAML frontmatter block with `name` (the command name) and `description` (a one-sentence English description of when to use it).
   - The full original content of the corresponding `commands/*.md` file, appended after the frontmatter.
4. Stage the three new files: `git add apply-job/SKILL.md interview/SKILL.md track-job/SKILL.md`.
5. Commit with a descriptive message.
6. Push to `origin main`.

---

## Limitations

- **JavaScript-rendered pages** (LinkedIn, Greenhouse, Lever): `defuddle` cannot extract content from pages that require authentication or heavy client-side rendering. For those, paste the job description directly into the chat when prompted.
- **Vault path**: Currently hardcoded. A future improvement would read it from an environment variable or a config file.
- **Form automation**: `/apply-job` guides you through the form conversationally but does not automate browser interaction. You fill each field manually based on the instructions provided.
