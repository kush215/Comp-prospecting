---
name: cl-drafts-for-dashboard
description: Writes the email drafts for the people on a rep's closed-lost, YC, Hiring, New Hires and Funding accounts in the Comp AI Revenue dashboard, ahead of time, all five emails of each sequence (Closed Lost V2, YC V2, Hiring for Security / Compliance V2, New Security / IT Leader V2, Seed Funding V2, Series A Funding V2 or Series B Funding V2), so the rep only reviews and sends. Researches each account once (HubSpot, Ergo, Gmail), holds anyone who shouldn't be emailed yet, posts the drafts to the dashboard, then puts them into Nooks for people already enrolled. Read-only everywhere except the dashboard and those Nooks drafts. Use when a scheduled task or the rep says "write my drafts", "/cl-drafts-for-dashboard" or similar.
---

# /cl-drafts-for-dashboard

Each closed-lost (CL) account the dashboard hands a rep shows the people to reach. This skill writes the re-engagement email for each of them **before** the rep opens the card, so sending is copy and paste. It usually runs as a cloud task with nobody watching: right after the morning handout, and again when new accounts are handed out.

You research and draft. **You never send email, never write to HubSpot, Nooks or Ergo, and never contact anyone.** The only write is the POST to the dashboard.

**Five plays.** Each pending account has `play`: `closed_lost` (sections 1-4 below, as always), `yc` (a YC company: section "YC accounts" below), `hiring` (a company with open security or compliance roles: section "Hiring accounts" below), `new_hire` (someone just started in security or compliance there: section "New Hires accounts" below) or `fundup` (a company that just raised a pre-seed, seed or Series A round: section "Funding accounts" below). For YC, Hiring, New Hires and Funding, research, holds, posting and Nooks are the same; the writing is different. The dashboard decides which plays are drafted for which rep: write for whatever the pending list holds. Each also has `sequence {name, steps}`: the Nooks sequence its emails go into.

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

The response has `rep_name` and `accounts[]`, each with `prospect_id`, `name`, `domain`, `hubspot_company_id`, `deal {name, id, amount, lost_reason, opened_on, lost_on}`, `people[]` still needing a draft (`name`, `title`, `email` or null, `source`, `hubspot_contact_id`, `note`, `in_sequence` (the Nooks sequence they're already in, or null), and `hold_approved` when the rep looked past an earlier hold, see step 2), `rewrite_needed[]` (people not yet sequenced whose emails were written under older rules: write them a fresh set of five), `followups_needed[]` (people whose 1st email exists but who are missing follow-ups, with that `subject`, `body` and the follow-ups they already `have`), and `already_drafted[]` (everything already written at that account: subject, body and follow-ups). The response also has `proof_points[]` (each with `customer`, `results[]` and `fits[]`) and `offers[]`: the **only** customer results and offers you may cite. If `accounts` is empty, say so and stop. A 401/403/503 means stop and report the message. Never print, ask for, or invent a token.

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

**A person with `hold_approved` is never held again.** It means the rep reviewed your earlier hold (the reason is the value) and enrolled them in Closed Lost V2 anyway, so their emails are needed now. Write the full set of five as `ready`, and let the hold reason shape the copy where it fits. For example, if they asked for a later time, acknowledge it lightly; if a teammate was mid-conversation, don't contradict that thread. Add a note: "Rep approved after hold: <reason>". The only exception is an **explicit request to stop contacting them** (see below): then post it `flagged` again, quoting what they said, and say so in the summary. Anything softer is never a reason to hold someone the rep enrolled: "back burner", "pause", "not now", "we'll reach out when we're ready", "check back in Q3", "no budget", "went with another vendor". For example, "Back burner. Will definitely reach out once we are front and center ready again, likely in mid-Q3" is a deferral: write the five emails, and acknowledge the timing lightly.

An email unsubscribe (HubSpot `hs_email_optout`, or an unsubscribe found in Ergo or Gmail) is **not** a reason to hold: the rep has decided to draft these anyway. Draft normally and put it in the notes, e.g. "Unsubscribed from marketing email in HubSpot (hs_email_optout); Nooks may block the send." An **explicit request to stop contacting them** is different: hold, and quote what they said. It has to say so in words: "please stop emailing me", "remove me from your list", "don't contact me again", "unsubscribe me", "not interested, please stop reaching out". A deferral, a pause, "back burner", "not a priority" or "we'll reach out when ready" is **not** a stop request: it's a request to wait, handled by the first hold rule above (and once its window has passed, or once the rep has enrolled them, write the emails).

## 3. The emails

Write **five emails per person**, in Closed Lost V2's order:

| Email | Sequence step | What it is |
|---|---|---|
| **1st** (`subject` + `body`) | Step 1, day 1 | A new email that starts the thread |
| **2nd** (`followups` `t2`) | Step 3, day 3 | A reply in the same thread: no subject, body only |
| **3rd** (`followups` `t3`) | Step 5, day 6 | A reply in the same thread: no subject, body only |
| **4th** (`followups` `t4`, with `subject`) | Step 7, day 10 | **A new thread** with its own subject |
| **5th** (`followups` `t5`) | Step 9, day 15 | The last one: a reply in the 4th email's thread, body only |

Every email is short and plain, sounds like a person, and is signed with the rep's first name only.

### No two people at the same company get the same email

Treat this as a hard rule, for every email, 1st to 5th. Before writing for anyone, read `already_drafted` for the account and everything you're writing in this run. For each email, the people at one company must differ in **angle, template and wording**, not just the name. For example, one person gets the "quick bump" 2nd email and a colleague gets the "a lot has changed on our side" one. They also get different proof points and different questions. Nothing should read as copy-pasted across the company.

### Subject lines (1st and 4th emails)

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

- **The opener carries the email, and it must name a specific pain point or piece of context from the actual conversation.** This is a hard rule for every 1st email, and for the 4th, which reworks it. Name:
  - the month;
  - who spoke: us, or a colleague by first name;
  - **what they were looking for, and why it didn't move forward**, in their terms.

  Take it from the research (HubSpot notes, Ergo call summaries, emails). These are the bar:
  - "You spoke with my colleague <name> in June about SOC 2 Type II and GDPR, and Drata wouldn't let you out of the contract."
  - "Our team spoke with <name> in June, when <Company> was looking at AI Act readiness and GDPR, with customers regularly asking for DPAs."
  - "We last spoke in August, when <Company> was moving into B2B with digital and longevity clinics and their technical teams wanted HIPAA covered before signing, with you and <colleague> still reviewing scope and timing."

  "We spoke about SOC 2 in June" alone is **not** enough. When the research turns up no specific detail at all, still write the draft, but add the note "No specific pain point found in HubSpot, Ergo or Gmail: add one before sending" so the rep sees it.

  **Colleagues at one company share the same history,** so give each a different true detail from it. For example, one email names the blocker, another names what their customers were asking for, another names who was reviewing it. Never use the same opener for two of them.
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

Laid out like this, every time (the dashboard also enforces it):

```
Hi <First name>,

<The bump and the question about their situation.>

<The small offer, e.g. "Happy to refresh the quote and show what a switch would look like.", in its own paragraph.>

<Rep first name>
```

Two to four lines. Pick one shape per person, and use a different shape for colleagues at the same company:
- **Quick bump with a pointed question** about *their* situation, plus a small offer:

  "Quick bump on this. Is the new CTO settled in at <Company>, and is SOC 2 back on the list now that customers have been asking in sales conversations? Happy to refresh the quote whenever it's useful."

  "Quick bump on this. Is the Vanta renewal coming up, or is ISO 27001 the next thing on the list at <Company>? Happy to refresh your quote and map what a switch would look like, with <colleague> if useful."
- **"A lot has changed on our side"** (the manager's template), used as written apart from the name, and laid out like this:

  ```
  Hi <First name>,

  A lot has changed on our side since the last convo.

  Comp AI is much more agent-driven across evidence, policies, and monitoring.

  Teams also like knowing they can be <the audit-ready guarantee, word for word from `offers`>.

  Worth taking a fresh look?

  <Rep first name>
  ```

### The 3rd email (reply, day 6)

Lead with **one customer result from the dashboard's `proof_points`**: the customer whose `fits` best match this person (framework, industry, competitor, speed), and **one** of its `results`. Customers whose `fits` say "name only" may only be named ("we work with <customer>"), never given a result. Then ask one question. Shapes, varied across colleagues:
- **Result, then where they landed:** "<Customer> <their result from proof_points>. Curious where you ultimately landed after our last conversation: another vendor, manual process, or just pushed the project?"
- **Thought of them, then result, then their timing:** "Thought of <Company> since your Drata contract was set to wrap up around year-end. <Customer> <their result from proof_points>. With the renewal coming up, would a quick look at how Comp AI runs SOC 2 and GDPR on one set of controls help?"
- **Peer result, then their use case:** "<Customer>, another <their industry>, <their result from proof_points>. If SOC 2 is coming back around for your <their customers> at <Company>, worth a quick chat to see how fast we could get you there?" Use their own words for who their customers are.

**Only cite customers, numbers and offers that appear in `proof_points` and `offers`, word for word in substance.** Use one `results` statement at a time, and never mix numbers from two statements. Never invent a customer, a number or a timeline. If nothing fits, use the "where did you land" question without a result.

### The 4th email (new thread, day 10)

A fresh start for someone who hasn't replied: **rework the 1st email's hook for a new thread**, so it reads like a new note and not a forward.
- **Keep what made the 1st email specific:**
  - who spoke, when, and the exact blocker or need in their words;
  - details like the competitor they're on, or the hiring post, raise or launch you referenced.

  Reword everything else.
- **Never repeat the 2nd email's angle or the 3rd email's customer result** for this person. If you use a result, take a different one from `proof_points`.
- **Shape**, three to five short paragraphs:
  1. **The hook,** often as a question about their situation: "How are security reviews going now that bigger customers are asking for the SOC 2 report?"
  2. **"I ask because…"** with one line on why that usually hurts, in their terms: engineers chasing evidence, questionnaires bouncing between teams, a deal waiting on a report.
  3. **One line on what Comp AI does about it.**
  4. **A short CTA:** "Would you be open to a quick benchmark against <their current tool>?", "Would a quick chat be worthwhile?", or "Could we get 15 minutes next week?" Offer to map where they stand or refresh the quote when it fits.
- **When you've written to colleagues at the company,** open with the role angle: "I've also been in touch with <colleague>, but I figured you'd see the engineering side first." Vary the role per person (engineering, sales, ops, product, GRC). With four or more people at one company, say so in the notes, and suggest spacing out the sends.
- **Fix anything stale before writing:**
  - "this week" or "today" from an earlier email becomes "next week", or is dropped;
  - avoid US holidays when offering days;
  - drop expired promotions;
  - "congrats on the round" becomes "congrats again", or is dropped if it's months old;
  - "I sent <colleague> a note today" becomes "I've also been in touch with <colleague>".
- **Subject: a variation of this person's 1st email subject,** in the same lowercase style, never the identical subject. Change the wording and keep the meaning:
  - `soc 2 convo - may` becomes `soc 2 convo in may` or `compliance convo in may`
  - `compliance convo with tim` becomes `previous convo with tim`
  - `iso 27001 convo` becomes `iso 27001 convo - <month>`, or `previous iso 27001 convo`

  Keep the month or name from the 1st subject when it had one. Colleagues at the same company still get different subjects.

### The 5th email (last one, reply, day 15)

Two to four lines. Close the loop without pressure:
- **Open with an acknowledgement:**
  - "Last one from me." or
  - "Know I've been in your inbox a few times now."
- **The one thing that matters most to them,** in a line: their blocker, deadline or project, e.g. "With the <launch> underway, guessing <their open question> is the one that matters most."
- **An easy way back in:** "If it comes back around, just reply here and I'll pick it back up." or "No pressure, just wanted you to have it on your radar. If it's ever relevant, happy to send more info."
- **No new pitch, no customer result and no meeting ask.**

### An account that's hiring (any play)

A closed-lost or YC account can come with `hiring`: its open security or compliance roles as posted (`title`, `posted_on`, `url`). An open role is a strong second reason to write now, so use it:
- **Bring it into the 1st email,** next to the compliance state the scan found ("Saw Acme has had a Security Engineer role open since mid-October, with Type II in progress").
  - Name the role exactly as `title` gives it, and say when it was posted in plain words.
  - `posted_on_is_last_update: true` means only "open" or "recently posted", not a date.
  - For a closed-lost account, it sits alongside the old blocker; it doesn't replace it.
- **Ask why they're hiring, and whether the work is outrunning the team.** For example, "is the Type II work and customer security reviews more than the team can carry right now?" Then tie the pain to who carries the load until the seat is filled.
- **Comp AI supports the hire; it never replaces it.** Never suggest they don't need the person, and never compare Comp AI's price to a salary.
- **Never link the posting or name the job board.** Use one other detail from the posting only if you read it there.
- **Several people at the account:** the role can carry one person's 1st email and show up later for another (in the 4th, for example). Don't open every email on it.

### Other rules (all emails)

- **Integrations:** always "800+ integrations", never another number.
- **SOC 2-only line:** "Our auditors being AICPA certified / changes on the audit side" is for SOC 2. Never use it for ISO-only or HIPAA-led contacts.
- **Same-day outreach to a colleague** (found in Gmail): add a line like "I sent <colleague> a note today too." Check the address used was right.
- **No P.S.** unless the task prompt gives a current promotion.

### Never claim these
Multi-tenancy or sub-accounts, CREST, CASA, HECVAT, Cyber Essentials Plus or DSPT, NYC LL144, price matches, a fresh sandbox or trial, HITRUST timelines, ISO 42001, or guaranteed certification. Never put a quote or price in the email. Never attribute one person's statements to another.

## YC accounts (`play: "yc"`)

YC accounts are early-stage companies Kush reaches cold (usually founders and the first technical people), not lost deals. Same five emails, same post shape (`subject` + `body` for the 1st, `followups` `t2` to `t5`, `t4` with its own subject), but written to the **YC style guide** the pending response carries as `yc_style`, not to the closed-lost sections above.

- **Read all of `yc_style` before writing any YC email.** It is Kush's own rules and the emails he actually sent to YC prospects, every step, with examples. Follow it exactly and model each email on its examples. Where it differs from this skill on how to write, `yc_style` wins. Its examples name real people for reference only: never carry their details into someone else's email.
- **Pick the 1st email's angle from the account's `scan`:**
  - no trust center or SOC 2 badge (`trust_center_url` empty, `compliance_tool` None): the "didn't see a trust center" email;
  - a trust center on a compliance platform (`trust_center_platform` / `compliance_tool` Vanta, Drata, Delve, Secureframe, Oneleet, Sprinto...): the "Noticed <Company> has a <vendor> trust center with <reports>" email and a benchmark ask; SafeBase means Drata;
  - a trust center with no platform found: the light "in-house or on a platform?" version;
  - no scan (`scan` null): the no-trust-center angle only if you checked their site has none; otherwise keep it general and say so in the notes.
- **Personalize from what's given:** the `yc` facts (batch, one-liner or description, fit reason, founders), the person's title, the scan's reports and summary, and any open roles in `hiring` (see "An account that's hiring" above). Name the company and what it does in their words; never invent customers, revenue, funding, team size or plans that aren't there.
- **Proof:** use the lead result `yc_style` names (a customer that switched platforms mid-process), above all for anyone on a platform, and its early-stage example for a team with no trust center. Only results from `proof_points` / `offers` or named in `yc_style`, one per email.
- **Research is lighter:** YC accounts are usually net-new, so Ergo can be skipped when HubSpot shows no contact history with the company. Still check HubSpot and Gmail for anything sent to these people in the last week, and hold the same way (section 2).
- **Several people at one company:** different angles, wording, proof and asks for each, and from the second person on, say you've also been in touch with the first (as `yc_style` shows).

## Hiring accounts (`play: "hiring"`)

Hiring accounts were handed out because the company has open security or compliance roles on its own job board. Most are net-new, not lost deals. Same five emails, same post shape (`subject` + `body` for the 1st, `followups` `t2` to `t5`, `t4` with its own subject), but written to the **Hiring guide** the pending response carries as `hiring_style`, not to the closed-lost sections above.

- **Read all of `hiring_style` before writing any Hiring email.** It is the rep's guide for this sequence: the idea behind every email, the rules, the shape of each of the five emails, the "Never" list, the approved customer statements word for word, the rep's own hiring emails as examples, and a check to run before saving. Follow it exactly. Where it differs from this skill on how to write, `hiring_style` wins. Its examples name real people for reference only: never carry their details into someone else's email, and never copy their sentences.
- **The trigger comes from the account's `hiring`.** `roles` lists each open role as posted: `title`, `family`, `posted_on` and the posting `url`.
  - Name the role exactly as `title` gives it, with when it was posted in plain words.
  - `posted_on_is_last_update: true` means the board only shows when the role was last updated: say "open" or "recently posted", not a date.
  - `via_staffing_firm` means a staffing firm posted it for them: say they're hiring for the role, never name the firm.
  - Pick the most senior role as the trigger, as the guide orders them, and stack the others in words.
- **No open role on record (`hiring.roles` empty): hold everyone.** The roles were taken down after the handout, so there's no trigger to open on. Post each person as `flagged` with the flag "No open security or compliance role on record anymore: the roles were taken down after the handout. Enroll to have emails written without a hiring trigger, or skip the account." Do no research for the account. If a person has `hold_approved`, write their five emails anyway, opening on the scan's compliance state instead of a role, and never say they're hiring.
- **Only part of the Hiring list comes through for now.** The dashboard hands out at most 10 Hiring accounts while the first sets are graded. Write for the ones listed. Don't go looking for the rest.
- **The posting itself.** You may open a role's `url` to find one concrete detail for email 4 (a framework it names, a team it sits in), read-only. Never link the posting or name the job board in an email. If the page doesn't load, write email 4 from the roles and the scan instead.
- **The incumbent comes from `scan`.**
  - A trust center or tool the scan names: state it plainly and position against it, as the guide says.
  - No trust center found: the "first SOC 2" angle.
  - `scan` null: never guess an incumbent. Keep the compliance state out of the email, and say so in the notes.
- **What the company does** comes from `hiring.description` and the scan's summary only. Never add customers, headcount, funding, growth or plans that aren't there. Open roles are the only growth you can state.
- **Proof:** only the customer statements `hiring_style` approves, word for word, one per email, matched to the account as its table says. Each story goes to at most one person per account.
- **Research is lighter, as for YC:** Ergo can be skipped when HubSpot shows no contact history with the company. Still check HubSpot and Gmail for anything sent to these people in the last week, and hold the same way (section 2). If HubSpot shows a past deal or conversation, use it the way the guide's first example does, and say so in the notes.
- **Several people at one company:** each person gets their own angle on the same roles (the guide lists one per title). From the second person on, mention that you've reached out to the first, as the guide shows. Run the guide's account check (openings, asks, subjects, copied sentences, stories) before posting.
- **Notes** (section 4) also say which role is the trigger and its posted date, the incumbent from the scan (or "no scan"), and which customer statement each email uses.

## New Hires accounts (`play: "new_hire"`)

New Hires accounts were handed out because someone started a security or compliance job there in the last ~90 days, at a company under 500 employees that doesn't sell security. Same five emails, same post shape (`subject` + `body` for the 1st, `followups` `t2` to `t5`, `t4` with its own subject), written to the **New Hires guide** the pending response carries as `new_hire_style`.

- **Read all of `new_hire_style` before writing any New Hires email.** It is the guide for this sequence: the idea, the rules, the five emails, the "Never" list, illustrations and a check before saving. Follow it exactly. Where it differs from this skill on how to write, `new_hire_style` wins. Its illustrations are invented: never copy their sentences.
- **The trigger comes from the account's `new_hire`:**
  - `new_hires`: each person who started, with `title`, `family`, `started_on`, `days_in_role`, and `previous_company` / `previous_title` when known. `start_is_approximate: true` means only the month (or a rounded number of months) is known: never give a day.
  - `open_roles`: security roles the company still has open on its job board. When there are any, name one once, as the guide says. When it's empty, never say they're hiring, even if the card says Apollo found a posting.
- **The new hires go first.** They are the account's first people. Write to them as someone new in the role. A security leader (CISO, head of security, GRC or compliance head or manager) gets the "what they inherited" angle. An IT leader (head of IT, IT director or manager, CIO) gets the evidence and access reviews across devices, identity and cloud that now sit with them; don't assume they own compliance. A security engineer or analyst gets the hands-on-work angle and is never written to as the decision maker. Others on the account get the same trigger from their side, as the guide shows.
- **The incumbent comes from `scan`**, as for Hiring: a tool or trust center the scan names, else the "first SOC 2" angle, and never a guessed vendor when `scan` is null.
- **What the company does** comes from `new_hire.description` and the scan's summary only.
- **Research is lighter, as for YC and Hiring**, with the same holds (section 2).
- **Several people at one company:** a different angle for each, and from the second person on, mention that you've reached out to the first. Run the guide's account check before posting.
- **Notes** (section 4) also say who the new hire is (title, started when), whether an open role was used, the incumbent from the scan (or "no scan"), and which customer statement each email uses.

## Funding accounts (`play: "fundup"`)

Funding accounts were handed out because the company just raised a funding round (usually pre-seed, seed or Series A) (from the Fundup AI feed) and fits the team's ICP. Their `sequence` is **Seed Funding V2** (pre-seed and seed), **Series A Funding V2** or **Series B Funding V2**, chosen by the dashboard from the round: use the `sequence.steps` given. Same five emails, same post shape (`subject` + `body` for the 1st, `followups` `t2` to `t5`, `t4` with its own subject), written to the **Funding guide** the pending response carries as `funding_style`.

- **Read all of `funding_style` before writing any Funding email.** It is the guide for these sequences: the idea, what each field is for, each person's angle, the five emails, proof, the "Never" list, the model set and a check before saving. Follow it exactly. Where it differs from this skill on how to write, `funding_style` wins. Its model set names real people for reference only: never copy their details into another account's emails.
- **The trigger comes from the account's `funding`:**
  - `round`, `announced_on`, `lead_investors`, `amount_usd`: the round. Name it the way people say it ("the Series A"); never lead with the amount.
  - `spend_plans`: what the company said it will spend the round on, each with a source link and date. This is the angle. Paraphrase it; never invent a plan that isn't listed.
  - `sales_angles`: sourced facts that can be said to the prospect, one per email at most. `hiring`: open roles and their trend; mention hiring only when it's there.
  - `risk_flags`: read these first. `already_contacted`, or any flag with severity `high`: hold everyone at the account (`status: "flagged"`, the flag's text as the reason) instead of writing.
  - When `funding` has no `spend_plans` and no `sales_angles`, write from the round, the scan and the description only, and say in the notes that no stated plans were found.
- **What the company does** comes from `funding.description`, `funding.industry` and the scan's summary only. Use it to pick the buyer the emails talk about and the customer story.
- **The incumbent comes from `scan`**, as for Hiring: the platform its trust center runs on, stated plainly; "didn't see a trust center or any SOC 2 or ISO report on the site yet" when the scan found none; nothing at all when `scan` is null. Never say they hold a report or are mid-audit unless the scan says so.
- **Research is lighter, as for YC and Hiring**, with the same holds (section 2).
- **Several people at one company:** each gets their own angle on the same round (the CEO the business, a technical founder engineering time, the hands-on person the day-to-day), and from the second person on, the multi-thread line opens the email. Run the guide's account check before posting.
- **Notes** (section 4) also say the round and date, which spend plan or sales angle each person's emails use (with its source link), the incumbent from the scan (or "no scan"), and which customer statement each email uses.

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

The payload is `{ "rep_email": "<REP_EMAIL>", "drafts": [ { "prospect_id", "person_name" (exactly as given), "status": "ready" | "flagged", "subject", "body", "followups": [ { "step": "t2", "body" }, { "step": "t3", "body" }, { "step": "t4", "subject", "body" }, { "step": "t5", "body" } ], "flag", "notes": [...] } ] }`.
- **Ready drafts** carry all five emails. Flagged ones carry no emails.
- **People in `rewrite_needed`** have a set written under older rules, and they aren't sequenced yet. Write them a **fresh set of all five** under the current rules, with a new subject and an opener built on a specific pain point. Their `old_subject` and `old_body` are for reference only: don't reuse their wording. Post it like any new draft.
- **People in `followups_needed`** already have a 1st email, and maybe some follow-ups (listed in `have`). Send back their `subject`, `body` and every follow-up in `have` **unchanged**, so the dashboard keeps them and their Nooks fills. Add the missing ones, written to fit with what they already have. Make those differ from their colleagues' emails, as above. Write the file with `python3 -I` so quoting and newlines survive. Check the response: `saved` should equal the number you sent, and anything in `rejected` gets reported in your summary.

## 6. Drafts into Nooks

After posting, run `../drafts-to-nooks/SKILL.md` with the same `DASH`, `AUTH` and `REP_EMAIL`. It fills drafts for people who are already enrolled in Closed Lost V2, YC V2 or Hiring for Security / Compliance V2, including ones whose first-email task didn't exist yet when they were enrolled. It never sends.

## Speed

- Never wait on one account to start the next. Run the Ergo questions for up to 4 accounts at once and draft each account as soon as its research is in.
- Don't re-research a person who already has a draft; the pending list leaves them out.
- Don't redo a failed Ergo call more than once.

## Summary (end of run)

Counts only, no names or email addresses:
- accounts and people drafted, split by play (closed lost, YC, Hiring, New Hires, Funding), how many held and why (by reason);
- accounts where Ergo didn't answer;
- anything the dashboard rejected.
