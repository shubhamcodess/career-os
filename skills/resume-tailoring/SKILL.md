---
name: resume-tailoring
description: >
  Invoke when tailoring a resume to a specific job description and company.
  Handles the pre-draft intake, JD keyword map, evidence mapping, experience reframing and
  keyword matching. Triggered by: "make resume for [Company/Role]" + JD.
  Always reads master-experience.md, data/resume-preferences.md and the job description first.
---

# Resume Tailoring

The goal is a resume the user accepts on the **first or second version**. Almost every extra
iteration comes from something that could have been settled before writing: a missing contact
detail, a preference the user already stated once, a keyword that was never mapped, a number
nobody had. This skill front-loads all of that.

## Company-specific skills — check first

If the target company has its own skill, read it before this one. It overrides the
generic rules below where they conflict.

| Company | Skill |
|---|---|
| Google | `skills/google-resume/SKILL.md`: MQ gate, 3-applications-per-30-days budget, X-Y-Z bullets |

## Output layout and token budget — read first

One folder per job, never one per version. Only the PDF is a deliverable.

```
resumes/[Company]_[Role]/
├── jd-keywords.json                 ← the job's terms, written once
├── resume.md                        ← the ONE working file: resume source on top,
│                                      then `<!-- NOTES -->` and the brief, decisions, overflow, change log
├── v1/ShubhamPrakash_[Position].pdf
└── v2/ShubhamPrakash_[Position].pdf
```

- **No per-version `.md` or `.html`.** The renderer builds HTML in a temp dir and keeps only the PDF.
  A new version = edit `resume.md` in place, then `render-resume.py` (next `vN`). Render-only fixes
  use `--redo` (rebuilds the latest `vN`, no new version).
- **Confirm the position name once**, with the brief, and store it in the notes block as
  `PDF-name: ShubhamPrakash_Backend_Engineer`. The PDF is always named from it, never `resume.pdf`.
- **Token discipline:** read the master doc by grep or Project Selection Index plus the sections
  needed, not whole. Change `resume.md` with small `Edit` calls, never rewrite it. Do not re-read a
  file after editing it, do not print the PDF text, and look at the PDF image once per version at most.
  Run render and ats-check in one command and show only the tail.

## Step 0 — Load what is already decided

Read these before anything else. Never re-ask what they answer.

1. `data/resume-preferences.md` — the user's standing resume decisions (layout, wording they
   reject, how they want titles, links, locations and numbers shown). **These are rules, not
   suggestions.** If the file is missing, create it from the template at the end of this skill
   the first time the user corrects a draft.
2. `config/user.json` → `profile` — name, email, phone, location, links.
3. The closest existing job folder in `resumes/` — its `resume.md` is the best starting
   structure (copy it into the new folder), and its notes block says what changed and why.
4. `data/master-experience.md` — the only source of facts. Read the Project Selection Index
   and its rules before choosing projects.

## Step 1 — Parse the JD into `jd-keywords.json`

Fetch the posting (see `skills/jd-analyzer/SKILL.md` for the fetch ladder), then write
`resumes/[folder]/jd-keywords.json` **before drafting**. It is the fixed yardstick for every
version of this resume, so the score cannot drift between iterations.

```json
{
  "required":  {"Term as the JD says it": ["spelling that counts", "another"]},
  "preferred": {"Term": ["spelling"]},
  "gaps":      ["Things the JD wants that the user has genuinely not done"]
}
```

- One entry per distinct requirement: tools, methods, and the JD's own nouns
  ("observability", "responsible AI", "prototype", "cross-functional"). Typically 25–50 terms.
- Use the JD's **exact wording** as a match spelling. Checkers and recruiters search for the
  literal phrase: "responsible AI" does not match "responsible-AI", and a tool name does not
  match the category it belongs to ("monitoring" is not matched by naming a monitoring tool).
- Spellings are case-insensitive regular expressions; plain words work as they are.
- Put a term under `gaps` only after checking the master doc. Gaps are reported to the user
  and never worded around.

Also note: seniority signals, the two or three things the role is really about, and red flags.

## Step 2 — Research the company

**This step is always deep research** — run multiple queries, fetch from multiple sources,
synthesize. Use built-in `WebSearch` and `WebFetch`; the browser only for client-rendered pages.
Check `data/market/company-intel/[company-slug].md` first and offer a refresh if it is missing
or older than 14 days (ask once, do not block on it).

Find: what they build, stage, recent news, the real tech stack, how they talk about engineering.

## Step 3 — Evidence map (before any bullet is written)

For **every** term in `jd-keywords.json`, find the evidence in the master doc:

| JD term | Evidence in master doc | Strength | Where it will appear |
|---|---|---|---|
| [term] | [project / phase + the fact] | Strong / Partial / None | Bullet in role X / project Y / skills only |

Rules:

- **Search the whole master doc, including the oldest roles.** Early-career and "maintenance"
  phases often hold the exact evidence a JD asks for (a platform migration, on-call ownership,
  a compliance process). A term is a gap only after every phase and project has been checked.
- A term with evidence must appear **in a bullet**, in the JD's wording, not only in the skills
  list. `ats-check.py` reports list-only terms as thin evidence.
- A term with no evidence goes to `gaps`. Tell the user plainly and, where realistic, say what
  small real piece of work would close it before the deadline.
- Never fabricate: not experience, not tools, not numbers. If the user asks for an invented
  number, decline, and offer the nearest real countable fact from the master doc instead
  ("one class per new integration", "6 flows", "10+ repositories").

## Step 4 — The brief: ask everything in one round

Collect the open questions and ask them **together, once**, before drafting. Skip anything the
preferences file, config or master doc already answers. Typical gaps:

- Contact details missing from config (phone, postal code, country).
- Verification links for certifications that will be listed.
- Real numbers behind bullets that have none (team size, volumes, before/after timings).
  Offer "skip the number" as an option; then name the design instead of inventing a figure.
- Which of two equally strong projects to feature, when space allows only one.

These six decisions caused most re-versions in past runs. Settle each before the first draft,
and when the answer is not obvious, **propose** rather than ask open-ended:

1. **Audience.** Internal posting (the reader knows the client's systems and codenames) or
   external (they do not)? This flips several standing rules: codenames, client name in the
   summary, which email, which GitHub accounts. Standing rules about codenames and client
   names apply to external readers; for an internal reader, use the real system names.
2. **Page target.** One page, or more for this application? If more, say how full. Do not
   discover this halfway; a 1 → 2 → 1 page swing costs three versions.
3. **Headline.** Offer three options with a one-line reason each, in the JD's role wording but
   truthful to the user's real level and discipline. Record what they refuse. If the JD says
   "ML engineer" and the user is not one, agree the positioning now, and keep ML wording out of
   headline and summary unless the master doc has real ML work.
4. **Header.** Which email (personal or company), which links (portfolio, client-org GitHub
   shown as `*(Client)*`, newsletter or none) for this audience.
5. **Product context.** For each role the resume will lean on, the one-paragraph "what this
   system does and why it matters" (its internal about page is ideal). Bullets that carry
   business context and architectural significance came only after the user pasted this; ask
   for it up front instead of drafting thin bullets first.
6. **Extra material.** The user's portfolio or credentials pages (awards, recognitions,
   certifications, project years). Read them once now, and ask which to include.

Use `AskUserQuestion` when the session supports it. Save every answer that will matter next
time into `data/resume-preferences.md` or `config/user.json` right away, and every new
**fact** (a tool used, an award, a project year, a team size) into `data/master-experience.md`
in the same turn, so it is never asked twice.

### Propose before big rewrites

For anything that changes positioning (headline, summary angle, which projects, new sections),
send a short numbered list of proposed changes and wait for the yes ("tell me first, we agree,
then change"). Apply the whole approved list in one version.

## Step 5 — Tailoring rules

- **Lead with what matters most to this role** — order bullets by the JD's priorities.
- **Mirror their language** — the JD's phrase, not a synonym.
- **Pick 2–3 projects** by JD signal using the Project Selection Index, and prefer the ones
  that add terms the experience section cannot cover.
- **Reframe partial matches explicitly**, and keep every claim defensible in an interview.
  When a bullet describes team work, say so in conversation so the user can prepare their part.
- **Be honest about gaps** — flag them; never write around them.
- **Write to the page target, then keep an overflow list.** Draft at the length agreed in the
  brief, choosing projects, certifications and bullets by JD relevance. List what was left out
  and why in the reply, so "bring X back" is a swap, not a rewrite.
- **Bullets carry business context and architectural weight**, not only technology. "Retired a
  recurring incident with a pre-event SOP" shows less than the same line naming the business
  event it protects. A framework bullet should say what it lets others do (pluggable tasks,
  add or remove by requirement), not only the patterns used.
- **Order projects by JD relevance**, and give each a year if the user's work spans years.
- **Awards and recognition** get a short section when the user has them and the page allows.
  Name the issuing organization on each.

## Step 6 — Hand off

Write `resume.md` following `skills/resume-builder/SKILL.md` (structure and writing rules), then:

```bash
python3 scripts/render-resume.py resumes/[folder] && python3 scripts/ats-check.py resumes/[folder] | tail -25
# --redo rebuilds the latest vN in place; --name overrides the PDF name; --version N targets a folder
```
(Set `PUPPETEER_EXECUTABLE_PATH` to the system Chrome if Puppeteer cannot find a browser.)
The checker reads the latest `vN` PDF; it must end with 0 fails, 0 warnings.

Fix what the checker reports, **then** show the user. See `skills/resume-ats-optimizer/SKILL.md`
and `skills/pdf-export/SKILL.md`.

## When the user corrects a draft

Every correction is one of two things. Decide which, every time:

1. **About this resume only** (a specific bullet, this JD's wording) → edit `resume.md`, build a new `vN`.
2. **A standing preference** (how they want titles, numbers, links, locations, tone, layout) →
   fix it **and append it to `data/resume-preferences.md`** in the same turn, so it is never
   raised again. When unsure, treat it as standing.

Batch the fixes: apply everything from the user's message in one new version, rebuild, run the
checker, and only then report. One version per message, not one per fix.

- **"This version only", "not as a rule", "just for this resume"** marks a one-off. Apply it
  to this resume and do not write it to the preferences file.
- **Render problems are not content changes.** Clipped corners, header insets and similar
  layout bugs are fixed in place and rebuilt with `--redo`, without a new version. Open the PDF and
  check the page edges and the last line before showing it.
- **Every version reply carries a change log:** added, removed, reworded, moved, and what
  moved off the page. The user should never need to ask "did you chop anything from page 1?".
- **Confirm facts once.** When the user adds a fact (a pipeline tool, a flow count, an award),
  write it to the master doc and use it; do not re-ask in later versions.

## `data/resume-preferences.md` — template

Personal, gitignored, backed up by `sync-vault.sh`. Create it with these headings and fill
only what the user has actually decided:

```markdown
# Resume Preferences
_Standing decisions. Read before every resume. Updated: YYYY-MM-DD_

## Layout
## Header and contact
## Titles and role lines
## Bullets and numbers
## Projects
## Skills
## Certifications and education
## Summary
## Wording to avoid
## Process
```
