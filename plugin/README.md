# Resume Job Sync

Matches your resume to target jobs and LinkedIn, then tells you exactly which skills, projects and certifications to surface or add.

Version 1.0.1 · MIT · https://github.com/jaikushwaha7/resume-job-sync

## What it does

Turns 'what should I add to my resume?' into an evidence-based sync report. It extracts every requirement from one or more postings, maps each to your resume and other evidence (shown, hidden, partial, missing, gate), and recommends changes in four buckets: surface what's already true, feature or build projects, certifications worth the time, and better framing of your work. It then lines up your LinkedIn profile with the CV, handing off to the linkedin-skills plugin when installed.

## Benefits

- **Quick wins first**: Finds things that are true but hidden from your CV and gives exact wording in the employer's vocabulary, with no new work needed.
- **Reads the market, not one ad**: With several postings it counts what employers actually ask for, so you invest in skills that recur.
- **Honest by design**: It never adds an unproven claim; gaps become projects or named gaps, and uncertain facts get a Confirm placeholder.
- **Certifications only when they pay**: Recommends a certification only when postings ask for it or it cheaply proves a missing skill, and checks current price and duration.
- **Consistent LinkedIn**: Field-by-field comparison of headline, titles, dates and top skills, because recruiters check both.
- **A measurable result**: Must-have coverage now versus after surfacing, plus the top three changes ranked by impact and effort.

## How to use it

- How should I improve my resume for this job? <URL>
- What skills or certifications should I add for data analyst roles?
- Sync my resume with my LinkedIn
- Here are 4 postings, what am I missing?

## Requirements

- Your resume (file or text)
- One or more job postings (URL or text)
- Optional: LinkedIn profile text or PDF export; the linkedin-skills plugin for profile rewrites

## Install (Claude Code)

```
/plugin install resume-job-sync --marketplace jaikushwaha7/resume-job-sync
```
