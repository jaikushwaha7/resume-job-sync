<p align="center"><img src="assets/icon.png" width="128" alt="Resume Job Sync icon"></p>

<h1 align="center">Resume Job Sync</h1>

<p align="center"><b>Matches your resume to target jobs and LinkedIn, then tells you exactly which skills, projects and certifications to surface or add.</b></p>

<p align="center">A plugin for Claude and Claude Code · v1.0.1 · MIT · <a href="TEST_REPORT.md">tested 2026-12-18</a></p>

## What it does

Turns 'what should I add to my resume?' into an evidence-based sync report. It extracts every requirement from one or more postings, maps each to your resume and other evidence (shown, hidden, partial, missing, gate), and recommends changes in four buckets: surface what's already true, feature or build projects, certifications worth the time, and better framing of your work. It then lines up your LinkedIn profile with the CV, handing off to the linkedin-skills plugin when installed.

## Benefits

| Benefit | Why it matters |
|---|---|
| **Quick wins first** | Finds things that are true but hidden from your CV and gives exact wording in the employer's vocabulary, with no new work needed. |
| **Reads the market, not one ad** | With several postings it counts what employers actually ask for, so you invest in skills that recur. |
| **Honest by design** | It never adds an unproven claim; gaps become projects or named gaps, and uncertain facts get a Confirm placeholder. |
| **Certifications only when they pay** | Recommends a certification only when postings ask for it or it cheaply proves a missing skill, and checks current price and duration. |
| **Consistent LinkedIn** | Field-by-field comparison of headline, titles, dates and top skills, because recruiters check both. |
| **A measurable result** | Must-have coverage now versus after surfacing, plus the top three changes ranked by impact and effort. |

## How it works

1. Gather the resume, one or more postings, LinkedIn text or PDF, and any portfolio evidence
2. Extract each requirement with type, weight and the employer's exact words; merge and count across postings
3. Map each requirement: shown, hidden, partial, missing or gate; compute coverage
4. Recommend in four buckets: surface, projects, certifications, work framing; rank by demand and effort
5. Compare resume and LinkedIn field by field; hand off to linkedin-skills if installed
6. Deliver the sync report (saved to the job vault when connected) with the top three changes and items to confirm

## How to use it

Ask in plain language, for example:

- "How should I improve my resume for this job? <URL>"
- "What skills or certifications should I add for data analyst roles?"
- "Sync my resume with my LinkedIn"
- "Here are 4 postings, what am I missing?"

## Requirements

- Your resume (file or text)
- One or more job postings (URL or text)
- Optional: LinkedIn profile text or PDF export; the linkedin-skills plugin for profile rewrites

## Install

### Claude (claude.ai and desktop app)
1. Download [`resume-job-sync.plugin`](https://github.com/jaikushwaha7/resume-job-sync/raw/main/dist/resume-job-sync.plugin) or the skill alone, [`resume-job-sync-skill.zip`](https://github.com/jaikushwaha7/resume-job-sync/raw/main/dist/resume-job-sync-skill.zip).
2. Open **claude.ai/plugins**, select **Add › Upload plugin**, and choose the file.
3. Turn it on. Use it from **+ › Plugins**, the `/` menu, or just ask in plain language.

On Team and Enterprise plans, uploading depends on your organization's settings; an owner can make it available to everyone under **Organization settings › Library**.

### Claude Code
```
/plugin install resume-job-sync --marketplace jaikushwaha7/resume-job-sync
```
On older versions: `/plugin marketplace add jaikushwaha7/resume-job-sync`, then `/plugin install resume-job-sync@resume-job-sync`.


## Related projects

Worth a look if you want more job-search automation (credited here, not included):
- [Gsync/jobsync](https://github.com/Gsync/jobsync): job-application tracker with a bundled set of Claude Code job-hunting skills
- [proficiently/claude-skills](https://github.com/proficiently/claude-skills): job search, resume tailoring and cover-letter skills
- [jmagar/ResumeSkills](https://github.com/jmagar/ResumeSkills): ATS optimisation, bullet writing, interview and salary prep
- [Bunsly/JobSpy](https://github.com/Bunsly/JobSpy): Python library to search several job boards at once

## What's in this repository

| Path | Purpose |
|---|---|
| `plugin/` | The plugin: `.claude-plugin/plugin.json`, `skills/resume-job-sync/` (`SKILL.md` and its references), README, license, icon. This is the folder submitted to the Claude directory |
| `.claude-plugin/marketplace.json` | Lets Claude Code install it straight from this repo |

| `assets/icon.*` | Icon |
| `docs/documentation.html` | Documentation page |
| `dist/` | Ready-to-upload packages |
| `TEST_REPORT.md` | Validation and test results |

## License

MIT © Jai Kushwaha
