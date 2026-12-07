---
description: Security review of the WHOLE existing project (not just the current diff)
argument-hint: "[optional folder or area to focus on]"
---

Do a security review of this entire repository as it exists now, not only pending changes.
Focus area (optional): $ARGUMENTS

## Steps
1. Map the project first: `git ls-files`, README files, build files, CI workflows, deploy notes.
   List every component (web pages, servers/functions, mobile apps, scripts, CI) and how they talk to each other.
2. For each component, read the security-relevant code in full. In very large files, search for the risky spots
   instead of skimming everything.
3. Check at least:
   - **Secrets:** keys or tokens in code, git history (`git log -p -S` for likely names), browser storage, logs, error messages.
   - **Auth:** how every endpoint checks the caller; shared keys; CORS; rate limits; what a stolen key can do.
   - **Injection:** HTML/DOM (innerHTML, unescaped values, `javascript:` links), SQL/query building, shell, path, URL building (SSRF).
   - **AI / LLM features:** untrusted text (emails, web pages, documents) reaching a model that can call tools;
     which actions need human confirmation; anything stored that later runs as a command (memory poisoning).
   - **Mobile:** debug vs release builds, exported components, WebView settings and JS bridges, which origins can reach native code.
   - **Data privacy:** which third parties receive user or business data, and on what terms.
   - **Supply chain / CI:** pinned actions and dependencies, secrets in workflows, committed binaries, CSP.
   - **Storage:** tokens in databases (plain text?), row-level security, backups.
4. Verify every finding against the actual code before reporting it. Drop anything you can't point to.

## Report
- Group by severity: **High / Medium / Low**, then **Checked and fine** (what was verified as safe).
- Each finding: what's wrong, `file:line`, a concrete attack scenario, and the fix.
- End with a short prioritized fix order.
- Ask whether to save the report as `SECURITY_REVIEW.md` or start fixing. Change no code unless asked.
