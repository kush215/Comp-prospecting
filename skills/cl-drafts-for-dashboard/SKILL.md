---
name: cl-drafts-for-dashboard
description: Writes closed-lost re-engagement email drafts for the people on a rep's closed-lost accounts in the Comp AI Revenue dashboard, ahead of time, so the rep can copy them straight into Nooks. Researches each account once (HubSpot, Ergo, Gmail), drafts one short email per person in the rep's style, flags anyone who shouldn't be emailed yet, and posts the drafts to the dashboard. Read-only everywhere except the POST to the dashboard. Use when a scheduled task or the rep says "write my CL drafts", "/cl-drafts-for-dashboard", or "draft my closed-lost emails".
---

# /cl-drafts-for-dashboard

Each closed-lost (CL) account the dashboard hands a rep shows the people to reach. This skill writes the re-engagement email for each of them **before** the rep opens the card, so sending is copy and paste. It usually runs as a cloud task with nobody watching: right after the morning handout, and again when new accounts are handed out.

You research and draft. **You never send email, never write to HubSpot, Nooks or Ergo, and never contact anyone.** The only write is the POST to the dashboard.

## 0. Setup

```bash
if [ -f ~/.comp-prospecting/config.json ]; then
  DASH="$(jq -r .dashboard_url ~/.comp-prospecting/config.json)"
  AUTH=(-H "Authorization: Bearer $(jq -r .dashboard_ingest_token ~/.comp-prospecting/config.json)")
  REP_EMAIL="$(jq -r .rep_email ~/.comp-prospecting/config.json)"
else   # cloud task: the environment adds the Authorization header; the task prompt names the rep
  DASH="https://comp-ai-revenue.vercel.app"; AUTH=()
  REP_EMAIL="<the email the task prompt names>"
fi
curl -sS "$DASH/api/drafts/pending?rep_email=$REP_EMAIL" "${AUTH[@]}"
```

The response has `rep_name` and `accounts[]`, each with `prospect_id`, `name`, `domain`, `hubspot_company_id`, `deal {name, id, amount, lost_reason, opened_on, lost_on}`, `people[]` still needing a draft (`name`, `title`, `email` or null, `source`, `hubspot_contact_id`, `note`), and `already_drafted[]` (people at that account who already have one, with the body). If `accounts` is empty, say so and stop. A 401/403/503 means stop and report the message. Never print, ask for, or invent a token.

Today's date is the date in America/New_York. Sign every draft with the rep's first name (from `rep_name`).

## 1. Research each account once (in parallel)

Work on up to 4 accounts at a time with subagents; each returns the facts below for its account. Research the **account** once, not each person: the people at one company share a history.

1. **HubSpot** (read-only):
   - The lost deal (`deal.id`): `dealname`, `dealstage`, `amount`, `closedate`, `closed_lost_reason`, `hubspot_owner_id`, and its associated contacts.
   - Each person: `search_crm_objects` CONTACT by email (or by name and company when there's no email). Properties: firstname, lastname, email, company, jobtitle, lifecyclestage, hs_lead_status, notes_last_contacted, notes_last_updated, hubspot_owner_id, num_associated_deals, createdate.
   - Any open deal at the company (an active deal in negotiation means hold, see step 2).
   - Owner names with `search_owners`.
2. **Ergo** (always, even when HubSpot looks thin): one `ask_ergo_agent` per account, timezone America/New_York. Name the company, its domain and every person on the card, and ask for:
   - each person's name and title, and the last call;
   - what was said about SOC 2, ISO 27001 or HIPAA, and the blocker;
   - any request to reconnect later or to stop contact, and any opt-out;
   - quote and deal status, amount and owner;
   - email activity including anything sent in the last week;
   - other contacts at the company.

   Poll `get_ergo_agent_result` with the runId every 20 seconds (`sleep 20; echo done`), up to 15 polls. If Ergo fails or never answers, continue with HubSpot only and add the note "Ergo didn't answer; history is from HubSpot only" to every draft at that account.
3. **Gmail** (`search_threads`, read-only): `"<each email> OR <domain>" newer_than:8d`. This is the rep's own sent mail, so it catches outreach already sent today or this week to these people or their colleagues.

Ergo is sometimes wrong about dates, timelines and deadlines. Sanity-check anything odd against today's date and HubSpot, and prefer HubSpot when they disagree on a fact HubSpot records.

## 2. For each person: hold, or draft

**Hold** (status `flagged`, with the reason in `flag`) when any of these is true. Still write the notes, and leave subject and body empty:
- They asked to be contacted at a later time that hasn't come yet (e.g. "get back to me next summer"). If they deferred to a window that is now open (e.g. "revisit in Q4" and it's Q4), **don't** hold. Draft it, and say in the notes that now is the window they asked for.
- An active deal at the company in negotiation.
- Something was already sent to them today, or a rep is mid-conversation with them.

Otherwise draft (status `ready`).

An email unsubscribe (HubSpot `hs_email_optout`, or an unsubscribe found in Ergo or Gmail) is **not** a reason to hold: the rep has decided to draft these anyway. Draft normally and put it in the notes, e.g. "Unsubscribed from marketing email in HubSpot (hs_email_optout); Nooks may block the send." A direct request to stop contacting them (e.g. "please stop emailing me") is different: treat it like a request to wait, hold, and quote what they said.

## 3. The email

Short, plain, signed with the rep's first name:

```
Hi [First name],

[Open with the last touchpoint: the month plus what they said or their blocker.]

[One short paragraph on what's new at Comp AI that maps to that blocker.]

[Soft CTA: quick chat this week, with an offer to do something useful, like refresh the quote or map where they stand.]

[Rep first name]
```

- **Subject:** short, e.g. "SOC 2 at [Company]" (use the framework they cared about).
- **Opener:**
  - If they were the real prior contact: "We last spoke in [month]...".
  - If they're a new contact (created recently, no history) and the real prior contact was a colleague: "Our team spoke with [colleague] in [month]..." and offer to include the colleague.
  - Use month names, and say "of last year" when it was last year.
- **Middle paragraph:** vary it across people at the same company (check `already_drafted` and the drafts you're writing in this run). Variants:
  - (a) custom integrations built in under 48 hours for free, so evidence collection fits their stack, plus the audit and pen test bundled in one price;
  - (b) auto-filled security questionnaires and a live trust portal showing only verified controls;
  - (c) AI agents for evidence collection and monitoring, one price, no surprise fees;
  - (d) a public API plus custom integrations.
- **Payments**, only if cost was the blocker: "monthly, quarterly or spread payments." Quarterly is confirmed. If you use "monthly", add the note "Confirm monthly payments with the deal owner first; some reps have said no monthly plans."
- **SOC 2-only line:** "Our auditors being AICPA certified / changes on the audit side" is for SOC 2. Never use it for ISO-only or HIPAA-led contacts.
- **Same-day outreach to a colleague** (found in Gmail): add a line like "I sent [colleague] a note today too." Check the address used was right.
- **No P.S.** unless the task prompt gives a current promotion. The November 20%-off promotion has ended.

### Never claim these
Multi-tenancy or sub-accounts, CREST, CASA, HECVAT, Cyber Essentials Plus or DSPT, NYC LL144, price matches, a fresh sandbox or trial, HITRUST timelines, ISO 42001, or guaranteed certification. Never put a quote or price in the email. Never attribute one person's statements to another.

## 4. Notes (shown to the rep next to the draft)

Write 4 to 8 short bullets per person, each one line:
- Who the real prior contact was, and who this draft is addressed to.
- Needs (SOC 2 / ISO 27001 / HIPAA) and the blocker, attributed to whoever said it.
- Deal: stage, owner, amount (say when the CRM amount differs from the quote), and "Coordinate with [owner] first." Say if the owner has left the company (the task prompt lists departed owners).
- Prior outreach from reps, anything in the last week, and overlap with other people at the company.
- Caveats on any line in the draft (payments, a claim you weren't sure of).
- Opt-out: "None found; suppression status can't be verified", or the unsubscribe you found and where.
- Other people at the company worth a separate email, if any.

## 5. Post

One POST per account, once its drafts are written:

```bash
curl -sS -X POST "$DASH/api/drafts" "${AUTH[@]}" -H "Content-Type: application/json" -d @/tmp/drafts-<prospect_id>.json
```

The payload is `{ "rep_email": "<REP_EMAIL>", "drafts": [ { "prospect_id", "person_name" (exactly as given), "status": "ready" | "flagged", "subject", "body", "flag", "notes": [...] } ] }`. Write the file with `python3 -I` so quoting and newlines survive. Check the response: `saved` should equal the number you sent, and anything in `rejected` gets reported in your summary.

## 6. Drafts into Nooks

After posting, run `../drafts-to-nooks/SKILL.md` with the same `DASH`, `AUTH` and `REP_EMAIL`. It fills drafts for people who are already enrolled in Closed Lost V2, including ones whose first-email task didn't exist yet when they were enrolled. It never sends.

## Speed

- Never wait on one account to start the next. Run the Ergo questions for up to 4 accounts at once and draft each account as soon as its research is in.
- Don't re-research a person who already has a draft; the pending list leaves them out.
- Don't redo a failed Ergo call more than once.

## Summary (end of run)

Counts only, no names or email addresses:
- accounts and people drafted, how many held and why (by reason);
- accounts where Ergo didn't answer;
- anything the dashboard rejected.
