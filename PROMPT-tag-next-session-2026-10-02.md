# TAG is frozen: nothing to do until the 2027-03-03 read

(File name is historical; it is rewritten in place each session. Content last rewritten 2026-12-03, op #1833.)

Do not open a TAG session from this file. TAG (theautomationsguide.com) was frozen on 2026-12-03 (op #1831, Ian's ruling) and cleaned up the same day (op #1833). No session works TAG unless Ian asks. The next TAG work is the 90-day read, ops due-list entry `tag-freeze-90-day-read-0303` (not before 2027-03-03, `/conduct` works it from the ops root); its body in `ops-audit/dated-issues.json` is the source of truth for the steps and the restart list. Background: TAG `CLAUDE.md` (frozen banner) and the op #1831 and op #1833 entries at the top of `docs/SESSION_LOG.md`.

## What is off

- n8n (HGC instance): Blog Post Engine (TAG v3) `sjZADhZGIuz9tZHK`, Daily Briefing (TAG) `HbCayxHdzdYdfvfP`, Notion Publish Status (TAG) `LKKVtHqiD6cyxBWc`, Monday Scoreboard `dxOpkHKeWnilrRmv`.
- GitHub repo webhook 622190485 (pull_request to n8n `/webhook/tag-pr-merged`).
- Cloud routines `trig_01KVAmk2g9KEerLehzufnag6` (queue top-up) and `trig_01Pg3Ga6j4BJG19MKhCBJ7zc` (weekly unattended check): `enabled: false`.
- Actions `topic-backlog.yml`, `auto-merge-content.yml`, `n8n-watchdog.yml`, `handle-tool-reply.yml`: disabled.
- 107 stale branches deleted (names and SHAs in `docs/freeze-2026-12-03-deleted-branches.txt`); Dependabot alert 67 dismissed.

## What stays on, and why

- n8n PostHog Liveness Monitor (TAG) `vooFcTsWtyOok7Ps` (daily 14:00 UTC, Slack only on zero pageviews) and its Error Trigger (TAG) `FTIVt7L1ZXleNUf6`: the only alarm if tracking breaks before the March read.
- Actions `PR gates` and `QA and auto-fix content PRs`: required checks on master; QA skips non-content branches, so it spends nothing.
- Action `seo-freshness` (Mon 13:00 UTC): weekly sitemap check; if it false-alarms on the frozen sitemap, disable it.
- Site on Netlify, the domain (expires 2027-01-05; Ian chose to renew it), Beehiiv embed, GSC, PostHog 408442, repo secrets.

## Restart commands (only on Ian's go at the March read; each is a live change)

```
# n8n (HGC): activate each workflow id (n8n toggle or MCP activateWorkflow)
#   sjZADhZGIuz9tZHK  Blog Post Engine (TAG v3)
#   HbCayxHdzdYdfvfP  Daily Briefing (TAG)
#   LKKVtHqiD6cyxBWc  Notion Publish Status (TAG)
#   dxOpkHKeWnilrRmv  Monday Scoreboard (only if Ian wants its Slack post back)
gh api -X PATCH repos/homegrowngrowthco/theautomationsguide/hooks/622190485 -F active=true
gh workflow enable topic-backlog.yml -R homegrowngrowthco/theautomationsguide
gh workflow enable auto-merge-content.yml -R homegrowngrowthco/theautomationsguide
gh workflow enable n8n-watchdog.yml -R homegrowngrowthco/theautomationsguide
gh workflow enable handle-tool-reply.yml -R homegrowngrowthco/theautomationsguide
# RemoteTrigger update {"enabled": true} on trig_01KVAmk2g9KEerLehzufnag6 and trig_01Pg3Ga6j4BJG19MKhCBJ7zc (top-level session)
# Before n8n-watchdog runs: check the repo secret N8N_API_KEY answers 200 (status code only); the ops entry hgc-n8n-key-renew-1217 skips it, so it may hold a key that expired 2026-12-31.
# One branch back (name and sha from docs/freeze-2026-12-03-deleted-branches.txt):
gh api -X POST repos/homegrowngrowthco/theautomationsguide/git/refs -f ref=refs/heads/<name> -f sha=<sha>
# Dependabot alert 67 back open:
gh api -X PATCH repos/homegrowngrowthco/theautomationsguide/dependabot/alerts/67 -f state=open
```

## What the March read does

0. Confirm PostHog 408442 still records TAG pageviews (any `$pageview` on theautomationsguide.com in the last 7 days). If none since some date, tracking broke: say so to Ian and read the numbers only up to that date.
1. Then the read per the due-list entry: Search Console last 28 days against the 28 days to 2026-12-03 (US rows, MoltSets pages split out); PostHog human Google landings and human affiliate clicks since 2026-12-03; any commission Ian reports.
2. One question to Ian with the numbers and the domain's renewal date: stay frozen, restart narrowed, fold into HGC, or retire. Then close the entry with `node .claude/due-list.mjs close tag-freeze-90-day-read-0303 --op N`.
