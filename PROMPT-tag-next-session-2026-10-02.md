Work each numbered section in its own subagent (general-purpose, Opus for writes, Sonnet for reads). The top-level session only dispatches, reads the section's 10-line report, and logs. Never let the top-level context pass 200k; if it does, /compact before the next section.

# Next session (TAG): freeze cleanup, turn off or cut what a frozen site does not need

(File name is historical; it is rewritten in place each session. Content last rewritten 2026-12-03, op #1831.)

Open this session in the ops root (`C:\Users\Ian\OneDrive\Documents\claude_projects`), not in the TAG repo, so `log-op.mjs`, `gh-app.mjs`, the runbook and memory are at hand. TAG edits go through a worktree of `C:\Users\Ian\code\theautomationsguide` and a PR with `gh pr merge --auto --squash` (TAG gotcha 6).

## Context

Ian froze theautomationsguide on 2026-12-03 (op #1831) after 265 posts earned 5 or 6 human affiliate clicks since 10/02 and no recorded commission. Already off and verified: n8n `Blog Post Engine — TAG (v3)` sjZADhZGIuz9tZHK and `Daily Briefing — TAG` HbCayxHdzdYdfvfP; routines trig_01KVAmk2g9KEerLehzufnag6 (top-up) and trig_01Pg3Ga6j4BJG19MKhCBJ7zc (weekly check); Actions `topic-backlog.yml`, `auto-merge-content.yml`, `n8n-watchdog.yml`. Closed: ops #133, ops #315, content PR #495. The site and domain stay live as a static site. The 90-day read is due-list entry `tag-freeze-90-day-read-0303` (2027-03-03); do not do it early. Read first: TAG `CLAUDE.md` (frozen banner) and the op #1831 entry at the top of TAG `docs/SESSION_LOG.md`.

Goal of this session: nothing TAG-related runs, pays or pings unless it protects the live static site or the March read. Anything kept is kept for a stated reason.

## 1. Inventory (read only, Sonnet subagent)

Build one table, row per item: what it is, what it does now, cost per month if any, still needed while frozen (yes/no and why), recommendation (turn off / delete / keep / Ian's click), exact revert. Read live state now; do not copy this list's claims. Start from these known items and add anything else found:

- **n8n, HGC instance:** `Error Trigger — TAG` FTIVt7L1ZXleNUf6, `Notion Publish Status — TAG` LKKVtHqiD6cyxBWc, `PostHog Liveness Monitor — TAG` vooFcTsWtyOok7Ps (kept on 12/03 to protect the March data; re-judge), `Monday Scoreboard — revenue-true metrics` dxOpkHKeWnilrRmv (it queries PostHog clicks; find out whether it reports only TAG, in which case it posts zeros every Monday). Also: inactive TAG workflows that could be archived, and n8n credentials used only by TAG (names only). Is the n8n Cloud plan shared with HGC (does turning TAG off lower the bill)?
- **GitHub Actions still active:** `Register tool from PR comment reply`, `QA and auto-fix content PRs`, `PR gates`, `seo-freshness` (kept on 12/03: weekly sitemap check), `TEST ONLY corpus overflow on 26.04` (`zz-test-overflow-corpus.yml`, one run, op #1498 leftover: likely delete). Note which ones spend money (Anthropic vision calls in QA).
- **Repo secrets (names only, never values):** ANTHROPIC_API_KEY, GSC_TOKEN_JSON, N8N_API_KEY, NOTION_TOKEN, OPS_ISSUES_PAT, SLACK_WEBHOOK_URL. For each: which still-active workflow uses it. If the Anthropic key is TAG-only, revoking it in the console is Ian's click and removes any chance of spend.
- **Repo hygiene:** open PRs and stale branches; Dependabot alerts (the 12/03 push reported alert 67); whether `auto-register` or any bot can still open PRs.
- **Outside services:** Beehiiv TAG publication (plan and whether it is paid; the site embed stays), Netlify plan and build minutes, domain registrar and renewal date (read DNS and WHOIS; report the date), the Google Workspace email alias on the domain (cost?), Notion Content Calendar and Content Drafts (Social) DBs (9 Queued rows left as is), PartnerStack and direct affiliate programs (approved links stay; pending applications can lapse), Leadpages htmlpub link and Leadfeeder (from the old TODO), Google Search Console property (keep: the March read needs it), PostHog 408442 (shared with FlyrAI: keep).
- **Ops side:** `ops-audit/RUNBOOK-scheduled-jobs.md` has no TAG section (add one: what is off, what stays, reverts); `node .claude/conductor-pause.mjs --list` TAG rows; whether the health digest, the inbox hook or any watch in `ops-audit/watches.json` will now fail or alarm because TAG jobs are off; Notion Project Tasks rows for TAG after todo-sync; memory files that tell a session to do TAG work (list them; the MEMORY.md index line already says FROZEN).

## 2. Ask Ian once

One AskUserQuestion batch (up to 4 questions, recommended option first): the turn-off and delete set from the table, and any money decision. Free, reversible, no-live-system items go under "Decided for you". Outside-account clicks (Anthropic key, Beehiiv plan, registrar auto-renew, n8n plan) are Ian's: put those, with exact click paths, in ONE needs-ian issue `[tag] freeze cleanup: N clicks` (`follow-up: none`), paste the steps in chat too.

## 3. Apply what Ian approved (Opus subagent for code; n8n and routine changes in the top-level session)

Each change: state before, the change, a fresh read after, and its revert line. Repo changes (delete the TEST ONLY workflow, any workflow `if:` guards) go in one TAG PR with auto-merge. A permission refusal is asked to Ian at once with the exact call; never routed around.

## 4. Make sure frozen stays frozen

Confirm nothing alarms because TAG is off (digest, inbox, watches). If any check expects TAG activity, change that check, not the freeze. Confirm the 90-day due-list entry still lists every restart command, adding any new ones from section 3.

## 5. Record and close

TAG `docs/SESSION_LOG.md` entry (what was turned off, kept and why, reverts), TAG CLAUDE.md banner if the off list changed, runbook TAG section, `node .claude/log-op.mjs --op N ...`, all pushed. Then rewrite this file in place as "frozen, nothing to do until the 2027-03-03 read" and paste the closing summary.
