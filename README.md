# comp-prospecting

A Claude Code plugin that runs Comp AI's prospecting workflow for **one rep at a time, on that rep's own accounts**:

Sales Navigator page → YC + fit check (one slow, read-only research agent) → Apollo email → HubSpot/Nooks dedupe (person level) → compliance scanner → HubSpot company fields → HubSpot contact → Nooks sequence (with email + phone enrichment).

## Commands

| Command | Status |
|---|---|
| `/prospect-yc` | ✅ v0.1 |
| `/prospect-funding` | ✅ v0.1 — FinSMEs; targeting in `funding/criteria.json`, sources in `funding/sources.json` |
| `/enroll-from-dashboard` | ✅ v0.1 — "enroll my queue": carries out the rep's queued enrollments from the dashboard under their own Nooks and HubSpot logins (ROE recheck, HubSpot contact via Nooks, email + phone enrichment, LinkedIn gate, enroll) |
| `/cl-drafts-for-dashboard` | ✅ v0.1 — writes closed-lost re-engagement emails ahead of time for the people on the rep's closed-lost cards (HubSpot + Ergo + Gmail research, one draft per person, holds anyone who shouldn't be emailed yet) and posts them to the dashboard |
| `/scans-to-hubspot` | ✅ v0.1 — writes finished compliance scans from the dashboard to HubSpot companies (`compliance_tool`, `compliance_scanner_summary`), creating the company if needed, so Nooks uses them in email copy |
| `/tier-closed-lost` | ✅ v0.1 — tiers closed-lost accounts (Tier 1/2/3) with a "why we lost" blurb, and excludes or holds accounts that should not be worked now; used inside `/roe-for-dashboard` and on its own for a backfill |
| `/roe-for-dashboard` | ✅ v0.1 — unattended ROE checks (HubSpot + Nooks, read-only) and closed-lost deals for the dashboard while it has no HubSpot token |
| `/funding-to-dashboard` | ✅ v0.1 — unattended morning scan of Fundup + FinSMEs that sends qualified companies to the Comp AI Revenue dashboard (no HubSpot/Nooks writes). Scheduling: `skills/funding-to-dashboard/references/scheduling.md` |
| `/hiring-to-dashboard` | ✅ v0.2: an unattended daily search for companies hiring security or compliance roles. It draws on Apollo's free job-title filter, job-board searches (including Ashby), the monthly Hacker News "Who is hiring" thread, and staffing-firm postings that name the client. Companies under 500 employees go to the dashboard's Hiring play, which confirms each role on the live job board. Staffing firms and competitors are never sent. |
| `/new-hires-to-dashboard` | ✅ v0.1: an unattended daily search for people who started a security or compliance job in the last 90 days, at companies under 500 employees that don't sell security. It searches Sales Navigator through the Nooks assistant (read-only), asks who started at Hiring accounts no rep has yet, verifies each company, and flags those Apollo's free filter says are also hiring for security. Sends them to the dashboard's New Hires play. |
| `/drafts-to-nooks` | ✅ v0.1: puts the rep's closed-lost drafts from the dashboard into each enrolled person's first Closed Lost V2 email in Nooks, so the rep only has to send. Runs after enrollment and after each drafts run. Never sends. |

## What each rep needs
- Claude Code (desktop app or CLI) with these connectors signed in **as themselves**: HubSpot, Nooks, Apollo, Slack, and Claude in Chrome.
- Chrome logged into their own LinkedIn Sales Navigator.
- Membership in `#compliance-scanner`.
- A YC saved search in Sales Nav (YC school filter, Founder/Co-Founder/CTO titles, excluding "Viewed profile").

## Install
From this folder or the team's Git repo:

```
/plugin marketplace add <path-or-git-url-to-this-repo>
/plugin install comp-prospecting@comp-ai-sales
```

Then say **"prospect YC"**. The first run walks through setup and writes `~/.comp-prospecting/config.json` (see `config.example.json`).

## Talking to it
Your config sets defaults; just say what you want differently for a run:
- "prospect YC page 30 and put them in **YC Fintech Q4**"
- "next page, dry run — show me who you'd enroll first"
- "only the first 10 leads, include Medium fits"
- "skip Acme, start everyone on step 2, schedule for Monday 9am"
- "make **YC V2** my default sequence"

## Safety rules (enforced by the skill)
- LinkedIn is read-only; one tab; 15–25s between profile loads; one Sales Nav page per run; daily cap on profile views (default 50).
- Stops on any CAPTCHA / checkpoint / unusual-activity page.
- YC directory is checked first, so most leads never need a LinkedIn profile visit.
- Never enrolls anyone owned by another rep, at a customer, at a company with an open deal, or already contacted.
- Writes only `compliance_tool` and `compliance_scanner_summary` on companies; never edits `frameworks`.

**Risk note:** any automated LinkedIn browsing, even slow and read-only, is against LinkedIn's terms. Each rep is using their own account and should be comfortable with that.
