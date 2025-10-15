
Add a short `README.md` inside any folder if its purpose is not obvious.

## Getting started

1. Add or create a file  
   Open the repository on GitHub, select **Add file**, then **Upload files** or **Create new file**.  
2. Commit with a message  
   Write a short message that states the change, for example  
   `Add Chapter 2 outline` or `Revise dignity therapy section`.  
3. Repeat small, frequent commits  
   Save work in small steps so history stays clear and easy to review.

## Simple workflow

- Write and edit normally on your computer
- Use GitHub Desktop or the web to commit changes with short, specific messages
- Push changes to the `main` branch for stable work
- For larger edits, create a feature branch, for example `ch2-rewrite`, then merge back when stable

### Commit message guide

Use one short line that completes the sentence “This change will…”. Examples:
- Add life review case vignette to Chapter 3
- Fix table source notes in Chapter 2
- Update bibliography with 2024 articles on dignity therapy

## File naming

- Prefer clear names with dates when helpful, for example `chapter2_2025-10-14.docx`
- Avoid spaces in file names, use hyphens or underscores
- Keep one authoritative copy of any document to prevent confusion

## Writing and citation standards

- Follow current Turabian format for footnotes and bibliography
- Prefer recent peer-reviewed sources, plus seminal works when necessary
- Keep citation files or exports in `/references/`
- Insert figure and table sources in captions and keep those captions under version control

## Analysis and reproducibility

- Place notebooks or scripts in `/analysis/`
- Save generated outputs to `/figures/`, do not hand-edit generated figures
- Record software versions and libraries in `/analysis/requirements.txt` or `/analysis/environment.yml`
- When results change because methods change, update the notes describing what changed and why

## Releases and citation

- When a milestone is ready, create a tagged Release with notes describing what is included
- If public archiving and citation are appropriate for a given Release, connect the repository to an archival service that can issue a DOI, then cite that Release in the dissertation appendices

## Access and visibility

- Review repository visibility and collaborator access before adding sensitive materials
- Use branches and pull requests for review when collaborating

## Maintenance checklist

- [ ] Review open tasks each week in `/admin/`
- [ ] Triage uncommitted files and commit or discard as needed
- [ ] Scan recent commits for clear messages and folder placement
- [ ] Verify that no sensitive information has been added
- [ ] Update this README if the workflow changes

## Contact

Author: Letari  
Program: Doctor of Ministry  
Project focus: Narrative, dignity, life review, and related therapies at end of life  
Email: [add your email]

---

_Last updated: 2025-10-14_
