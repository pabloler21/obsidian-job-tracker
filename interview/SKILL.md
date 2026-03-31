---
name: interview
description: Use when you have completed a job interview and want to log the details into the relevant application note in Obsidian.
---

Register a completed job interview by updating the relevant application note in Obsidian.

## Steps

### 1. List existing applications

Read the directory `C:\Users\pablo\Desktop\obsidian_notes\Job Search\Applications\` and list all `.md` files found there.

If the directory does not exist or contains no `.md` files, stop immediately and tell the user:

```
No applications found. Please run /track-job first.
```

Otherwise, display the files numbered, stripping the `.md` extension:

```
Existing applications:
  1. Acme Corp - Backend Engineer
  2. Globex - Senior Developer
  3. ...

Which application does this interview belong to? (enter number)
```

Wait for the user's answer before continuing.

### 2. Interactive questions

Ask each question **one at a time**, waiting for the answer before moving to the next.

1. **Interview type** — HR / Technical / Case Study / Final Round / Other
2. **Duration** — e.g. "45 min"
3. **Interviewer name and role** — (optional, press Enter to skip)
4. **Questions you were asked** — list them as best you can recall
5. **Where did you stumble?** — moments or topics where you felt less confident
6. **Did you promise to research or prepare anything?** — (optional, press Enter to skip)
7. **Next steps mentioned by the interviewer** — (optional, press Enter to skip)
8. **Self-rating from 1 to 5** — how do you think it went overall?

### 3. Update the application note

Open the file selected in step 1 from `C:\Users\pablo\Desktop\obsidian_notes\Job Search\Applications\`.

#### 3a. Update frontmatter

In the YAML frontmatter block:

- Set `status: interviewed` **only if** the current value is not already a later stage (e.g. `offer`, `rejected`, `accepted`). If it is a later stage, leave `status` unchanged.
- Add or update `last_interview_date` with today's date in `YYYY-MM-DD` format.

#### 3b. Append to Interview Log

At the end of the file, maintain a `## Interview Log` section.

- If the section **does not exist**, append it with a dated subsection.
- If the section **already exists**, add the new entry inside it without duplicating the `## Interview Log` heading.

Use this format for each entry:

```markdown
## Interview Log

### <YYYY-MM-DD> — <Interview Type>

- **Duration:** <duration>
- **Interviewer:** <name and role, or "—" if skipped>
- **Questions asked:**
  - <question 1>
  - <question 2>
  - ...
- **Where I stumbled:** <answer>
- **Things to follow up on:** <answer, or "—" if skipped>
- **Next steps:** <answer, or "—" if skipped>
- **Self-rating:** <X>/5
```

### 4. Confirm to the user

Show a summary of what was done:

```
✓ Updated: Applications/<filename>.md
  — status: interviewed
  — last_interview_date: <YYYY-MM-DD>
  — Interview log entry added

Next steps: <next steps mentioned by the interviewer, or "None recorded" if skipped>
```
