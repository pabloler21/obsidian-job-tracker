---
name: apply-job
description: Use when you want step-by-step guidance to fill out a job application form, with values drawn from your saved user profile and a tailored cover letter if needed.
---

Step-by-step guide to apply for a job posting. Usage: `/apply-job <url>`

## Steps

### 1. Extract job post content

Run defuddle to get clean content from the provided URL:

```bash
defuddle parse $ARGUMENTS --md
```

From the output, extract:
- **company**: name of the hiring company
- **role**: job title
- **application_url**: direct link to the application form (if different from the post URL)
- **tech_stack**: list of technologies mentioned
- **role_description**: brief summary of the role (2–4 sentences)
- **posted_by**: name of the person who posted the job, if visible

### 2. Check for an existing application note

Look for a file matching `<company> - <role>.md` (case-insensitive, partial match is fine) inside:

```
C:\Users\pablo\Desktop\obsidian_notes\Job Search\Applications\
```

If a match is found, ask:

```
A note for this job already exists: <filename>
Do you want to:
  1. Update the existing note
  2. Create a new entry
```

Wait for the answer and act accordingly throughout the rest of the steps.

### 3. Load or create the user profile

Check if the file `C:\Users\pablo\Desktop\obsidian_notes\Job Search\user-profile.md` exists.

**If it exists:** read it and use its data for all subsequent steps. Do not ask for any of these fields again.

**If it does not exist:** ask the user for the following information, **one field at a time**, waiting for each answer before asking the next:

1. **Full name**
2. **Email**
3. **Phone number**
4. **LinkedIn URL**
5. **GitHub URL**
6. **Portfolio URL** (optional — press Enter to skip)
7. **CV file path** (e.g. `C:\Users\pablo\Documents\CV.pdf`)
8. **Cover letter base** — a few sentences you reuse as a starting point (optional — press Enter to skip)

Once all fields are collected, save the profile to `C:\Users\pablo\Desktop\obsidian_notes\Job Search\user-profile.md` using this format:

```markdown
---
name: <full name>
email: <email>
phone: <phone>
linkedin: <url or null>
github: <url or null>
portfolio: <url or null>
cv_path: <path or null>
---

# User Profile

## Contact

- **Name:** <full name>
- **Email:** <email>
- **Phone:** <phone>
- **LinkedIn:** <url>
- **GitHub:** <url>
- **Portfolio:** <url>

## CV

<cv_path>

## Cover Letter Base

<cover letter base text, or "— none provided —">

## Additional fields

<!-- Values collected during job applications are appended here -->
```

### 4. Guide the application form step by step

Open the application URL in the default browser:

```bash
start "" "<application_url>"
```

Then guide the user through the form **field by field**. For each field:

- State clearly which field to fill and the exact value to enter (drawn from the user profile).
- If a required field cannot be resolved from the profile, ask the user for the value. If the answer is likely reusable (e.g. years of experience, work authorization status), offer to save it to `user-profile.md` under `## Additional fields`.
- If there is a **cover letter field**, generate a tailored version by combining the cover letter base from the profile with the company name, role, and key points from the job description. Present the full text for the user to review before they paste it.

Format each field instruction as:

```
Field: <field label>
Value: <value to enter>
```

Once all fields have been covered, show a full summary:

```
--- Form Summary ---
Field: Full name        → <value>
Field: Email            → <value>
Field: Phone            → <value>
...
Field: Cover letter     → [generated — see above]
---
Ready to submit? Review the form and confirm when you want to proceed.
```

**Do NOT submit the form.** The user clicks Submit manually after reviewing.

### 5. Save or update the application note in Obsidian

Create or update `C:\Users\pablo\Desktop\obsidian_notes\Job Search\Applications\<company> - <role>.md`.

**If creating a new note**, use this structure:

```markdown
---
company: <company>
role: <role>
post_url: <$ARGUMENTS>
application_date: <today's date YYYY-MM-DD>
status: applied
tech_stack:
  - <tech1>
  - <tech2>
posted_by: <name or null>
---

# <role> — <company>

## Role description

<role_description>

## Tech stack

<bulleted list>

## Notes

<!-- Space for personal notes -->
```

**If updating an existing note**, only update these frontmatter fields (leave all other content intact):
- Set `status: applied` (unless already at a later stage such as `interviewed`, `offer`, `accepted`, `rejected`)
- Set `application_date` to today if not already set
- Add any missing `tech_stack` entries

Do not delete or overwrite any existing sections.

### 6. Confirm

Display:

```
Application guide complete.
Note saved to: Job Search/Applications/<company> - <role>.md
```
