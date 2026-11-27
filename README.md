# Proof of Work

**Skills over resumes.** Hire engineers by running their code, not reading their claims.

Proof of Work is a talent discovery platform for the software engineering recruitment market. Students and developers prove their skills with real projects and verified coding-platform metrics. Employers shortlist candidates by verified score.

## Features

- **Candidate dashboard**: profile, percentile ranks and a skill score.
- **Connected coding profiles**: Codeforces and GitHub activity.
- **Project showcase**: projects backed by source links and live demos.
- **Employer hub**: filter candidates by language, score and rating, and shortlist them.
- **Skill challenges**: hands-on engineering assessments.
- **Identity and academic verification**.

## This repository

This repo holds the static, single-file build of the site. Everything (markup, styles, scripts) lives in `index.html`, so there is no build step.

### Run locally

```bash
open index.html
# or serve it
python3 -m http.server 8000
```

### Deploy

Because the site is a single static file, it works on any static host. To use GitHub Pages, go to **Settings → Pages** and publish from the `main` branch root.
