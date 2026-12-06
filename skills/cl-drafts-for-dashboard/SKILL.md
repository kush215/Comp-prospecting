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

The response has `rep_name` and `accounts[]`, each with `prospect_id`, `name`, `domain`, `hubspot_company_id`, `deal {name, id, amount, lost_reason, opened_on, lost_on}`, `people[]` still needing a draft (`name`, `title`, `email` or null, `source`, `hubspot_contact_id`, `note`), `followups_needed[]` (people whose 1st email exists but whose 2nd and 3rd don't, with that `subject` and `body`), and `already_drafted[]` (everything already written at that account: subject, body and follow-ups). The response also has `proof_points[]` and `offers[]`: the **only** customer results and offers you may cite. If `accounts` is empty, say so and stop. A 401/403/503 means stop and report the message. Never print, ask for, or invent a token.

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

## 3. The emails

Write **three emails per person**, in Closed Lost V2's order:

| Email | Sequence step | What it is |
|---|---|---|
| **1st** (`subject` + `body`) | Step 1, day 1 | A new email that starts the thread |
| **2nd** (`followups` `t2`) | Step 3, day 3 | A reply in the same thread: no subject, body only |
| **3rd** (`followups` `t3`) | Step 5, day 6 | A reply in the same thread: no subject, body only |

Every email is short and plain, sounds like a person, and is signed with the rep's first name only.

### No two people at the same company get the same email

Treat this as a hard rule, for every email: 1st, 2nd and 3rd. Before writing for anyone, read `already_drafted` for the account and everything you're writing in this run. For each email, the people at one company must differ in **angle, template and wording**, not just the name. For example, one person gets the "quick bump" 2nd email and a colleague gets the "a lot has changed on our side" one. They also get different proof points and different questions. Nothing should read as copy-pasted across the company.

### Subject lines (1st email only)

- **Always all lowercase,** framework names included ("soc 2", "iso 27001", "hipaa"). The dashboard lowercases subjects anyway.
- **Short, and about the conversation, not about us.** Pick one of these shapes, varying it across people at the same company:
  - `convo with <first name of the previous main contact>`
  - `soc 2 convo - <month>`
  - `compliance convo in <month>`
  - `<framework> convo`, e.g. `iso 27001 convo`, `hipaa convo`

### The 1st email

```
Hi <First name>,

<Last touchpoint: when, who spoke, and what they wanted or what blocked them, in their terms.>

<What's changed at Comp AI that answers that blocker: one to three short sentences.>

<A short, human CTA. Optionally a small offer, like refreshing the quote or mapping where they stand.>

<Rep first name>
```

- **The opener carries the email.** Name the month, who spoke (us, or a colleague by first name), and the specific need or blocker: "getting to SOC 2 or ISO fast so deals don't stall", "a European client asked for ISO 27001", "the timing wasn't right", "Drata wouldn't let you out of the contract".
  - If they weren't the main contact, say who was: "We last spoke with <Company> in August, when <colleague> and my colleague covered…", or "You spoke with my colleague <name> in June…".
  - Say "of last year" when it was last year.
- **Middle:** what changed, mapped to *their* blocker, never a feature dump. Angles, varied across people at the same company:
  - **Lost to timing, or a small team:** AI agents collect evidence continuously across 800+ integrations and help with policies and questionnaires, so it pulls less time from product.
  - **Speed, or deals stalling:** questionnaires auto-fill, the trust portal shows only verified controls, and the audit and pen test stay bundled.
  - **Their stack didn't fit:** custom integrations built in under 48 hours for free, so evidence collection and policies fit their stack, with the audit and pen test bundled into one price.
  - **Stuck with a competitor:** switching doesn't mean starting over (use the `offers` from the dashboard). Ask when their contract wraps up.
  - **Cost:** one price with the audit and pen test, and payments spread across the year. Quarterly is confirmed. If you say "monthly", add the note "Confirm monthly payments with the deal owner first; some reps have said no monthly plans."
- **CTA:** short and human, one line. Examples to vary from:
  - "worth a reconnect?"
  - "got 15 mins this week?"
  - "open to another look or refresh?"
  - "Would you be open to a quick chat next week? Happy to map where <Company> stands first."
  - "If that client or others are asking again, open to a quick chat this week? Happy to refresh your quote."
  - "Open to lining up a January start so there's no gap?"

  Never stack two questions, and never write a long "let me know if…" close.

### The 2nd email (reply, day 3)

Two to four lines. Pick one shape per person, and use a different shape for colleagues at the same company:
- **Quick bump with a pointed question** about *their* situation, plus a small offer:

  "Quick bump on this. Is the new CTO settled in at <Company>, and is SOC 2 back on the list now that customers have been asking in sales conversations? Happy to refresh the quote whenever it's useful."

  "Quick bump on this. Is the Vanta renewal coming up, or is ISO 27001 the next thing on the list at <Company>? Happy to refresh your quote and map what a switch would look like, with <colleague> if useful."
- **"A lot has changed on our side"** (the manager's template), used as written, apart from the name:

  "A lot has changed on our side since then. Comp AI is much more agent-driven across evidence, policies, and monitoring. Teams also like knowing they can be audit-ready within 14 days or get their money back, with less than 10 hours of work on their side. Worth taking a fresh look?"

### The 3rd email (reply, day 6)

Lead with **one customer result from the dashboard's `proof_points`**: the one whose `fits` best match this person (framework, industry, competitor, speed). Then ask one question. Shapes, varied across colleagues:
- **Result, then where they landed:** "<Customer> got SOC 2 Type II audit-ready in 2 weeks and saved 120 employee hours. Curious where you ultimately landed after our last conversation: another vendor, manual process, or just pushed the project?"
- **Thought of them, then result, then their timing:** "Thought of <Company> since your Drata contract was set to wrap up around year-end. <Customer> got SOC 2 and GDPR done in 3 months and saved about 200 hours. With the renewal coming up, would a quick look at how Comp AI runs SOC 2 and GDPR on one set of controls help?"
- **Peer result, then their use case:** "<Customer>, another fintech, got audit-ready in 20 days with Comp AI and landed a $100k customer. If SOC 2 is coming back around for your <their customers> at <Company>, worth a quick chat to see how fast we could get you there?" Use their own words for who their customers are.

**Only cite customers, numbers and offers that appear in `proof_points` and `offers`, word for word in substance.** Never invent a customer, a number or a timeline. If nothing fits, use the "where did you land" question without a result.

### Other rules (all emails)

- **SOC 2-only line:** "Our auditors being AICPA certified / changes on the audit side" is for SOC 2. Never use it for ISO-only or HIPAA-led contacts.
- **Same-day outreach to a colleague** (found in Gmail): add a line like "I sent <colleague> a note today too." Check the address used was right.
- **No P.S.** unless the task prompt gives a current promotion.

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

The payload is `{ "rep_email": "<REP_EMAIL>", "drafts": [ { "prospect_id", "person_name" (exactly as given), "status": "ready" | "flagged", "subject", "body", "followups": [ { "step": "t2", "body" }, { "step": "t3", "body" } ], "flag", "notes": [...] } ] }`.
- **Ready drafts** carry all three emails. Flagged ones carry no emails.
- **People in `followups_needed`** already have a 1st email. Send their `subject` and `body` back **unchanged**, so the dashboard keeps it, plus their two `followups`. Make those differ from their colleagues' emails, as above. Write the file with `python3 -I` so quoting and newlines survive. Check the response: `saved` should equal the number you sent, and anything in `rejected` gets reported in your summary.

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
