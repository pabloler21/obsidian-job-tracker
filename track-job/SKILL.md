---
name: track-job
description: Use when you want to save a job posting to your Obsidian vault, including role details, company and contact notes, and an automatic CV gap analysis.
---

Save a job posting to Obsidian by extracting info from the post and asking the user for details.

## Steps

### 1. Extract post content

Run defuddle to get the clean content from the job post:

```bash
defuddle parse $ARGUMENTS --md
```

From the output, extract:
- **company**: name of the hiring company
- **role**: job title
- **tech_stack**: list of technologies mentioned as required or nice-to-have
- **role_description**: brief summary of the role (2-4 sentences)
- **post_date**: publication date if present; otherwise use today's date

### 2. Show summary to the user

Before asking questions, display what you found:

```
Company:    <company>
Role:       <role>
Tech stack: <tech1>, <tech2>, ...
Date:       <post_date>
```

### 3. Interactive questions

Ask one at a time:

1. **Have you already applied to this position?** (yes / no)
2. **Do you have a referral at <company>?** (full name, or type "none")
3. **Do you know who posted the job?** (name, or type "don't know")

### 4. Save files to Obsidian

Base path: `C:\Users\pablo\Desktop\obsidian_notes\Job Search\`

---

#### 4a. Applications/<company> - <role>.md

Always create this file. If it already exists, warn the user and ask whether to overwrite.

Use this frontmatter and structure:

```markdown
---
company: <company>
role: <role>
post_date: <post_date>
application_date: <today's date if applied, null if not>
status: <"Applied" if applied, "Saved" if not>
tech_stack:
  - <tech1>
  - <tech2>
referral: <name or null>
posted_by: <name or null>
post_url: <$ARGUMENTS>
---

# <role> — <company>

## Role description

<role_description>

## Tech stack

<bulleted list of tech stack>

## Notes

<!-- Space for personal notes -->

## CV Match Analysis

**Match:** <X>%

### Gaps to close

| Skill | Priority | Resource |
|---|---|---|
| <gap 1> | High/Med | <link or resource name> |
| <gap 2> | High/Med | <link or resource name> |
| <gap 3> | High/Med | <link or resource name> |
```

---

#### 4b. Companies/<company>.md

Only create this file if it **does not exist**. If it already exists, leave it untouched.

```markdown
---
company: <company>
tags:
  - company
---

# <company>

## Positions

- [[Applications/<company> - <role>]]

## Contacts

<if referral: - [[Contacts/<referral>]], otherwise: <!-- No contacts on record -->

## Notes

<!-- Notes about the company, culture, hiring process, etc. -->
```

---

#### 4c. Contacts/<referral>.md

Only create this file if the user mentioned a referral **and the file does not exist**. If it already exists, append the company as a reference at the bottom without overwriting.

```markdown
---
name: <referral>
company: <company>
tags:
  - contact
---

# <referral>

## Current company

[[Companies/<company>]]

## How we connected

<!-- Fill in manually -->

## Notes

<!-- Notes about this person -->
```

---

### 5. Confirm to the user

When done, show a summary of files created or modified:

```
✓ Applications/<company> - <role>.md  →  created
✓ Companies/<company>.md              →  created / already existed (not modified)
✓ Contacts/<referral>.md              →  created / already existed (unchanged)
```

---

### 6. CV match analysis

Read the file `C:\Users\pablo\Desktop\obsidian_notes\CV.md` and compare the candidate's profile against the job post extracted in step 1.

Produce the following analysis:

#### 6a. Match percentage

Estimate an overall match percentage (0–100%) based on how well the skills, experience, and background in the CV align with what the job post requires. Be honest and realistic — do not inflate the score.

#### 6b. Top gaps (maximum 5)

Identify the most important missing or underdeveloped skills from the job post. Only include required skills or high-value desirables — skip minor gaps. For each gap, find one concrete resource: a specific documentation page, a free course, a GitHub repo, or a practice project type. Not a generic suggestion — something actionable.

#### 6c. Write the analysis into the saved note

Go back to the `Applications/<company> - <role>.md` file created in step 4a and replace the placeholder `## CV Match Analysis` section with the real content:

```markdown
## CV Match Analysis

**Match:** <X>%

### Gaps to close

| Skill | Priority | Resource |
|---|---|---|
| <gap 1> | High | [<resource name>](<url>) |
| <gap 2> | High | [<resource name>](<url>) |
| <gap 3> | Med  | [<resource name>](<url>) |
```

Use real URLs for the resource links whenever possible. Limit to 5 rows maximum.

Also display the match percentage and gaps table in the terminal.
