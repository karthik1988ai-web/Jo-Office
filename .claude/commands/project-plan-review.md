---
description: Planning / architecture review of the WHOLE existing project, with a prioritized roadmap
argument-hint: "[optional goal, e.g. 'prepare for team use']"
---

Review this entire repository as it exists now and produce a plan for improving it.
Goal to plan toward (optional): $ARGUMENTS

## Steps
1. Map the project: `git ls-files`, READMEs, build and CI files, `git log --oneline -30` to see recent direction.
   Describe the architecture in a few lines: components, how they connect, where it's deployed.
2. Assess:
   - **Completeness:** files the code refers to that are missing from the repo (SQL, configs, scripts);
     whether the deployed version can drift from the repo.
   - **Tests and CI:** what's tested, what isn't, what CI runs; code designed to be testable but untested.
   - **Structure:** oversized files, duplication, tight coupling, hard-coded values (URLs, time zones, IDs).
   - **Docs:** README accuracy, setup and deploy steps, contradictions between docs and code.
   - **Operations:** deployment process, monitoring, error handling, backups, secrets management.
   - **Scaling the use case:** single-user assumptions and what breaks if more people use it.
3. Check every claim against the actual files; cite `file:line`.

## Report
- A table of findings (Area | Finding | Impact).
- A roadmap in three groups: **Quick wins (under an hour)**, **Next (a few days)**, **Later**.
  Each item: what to do, why, which files.
- Ask whether to save it as `PLAN.md` or start on the quick wins. Change no code unless asked.
