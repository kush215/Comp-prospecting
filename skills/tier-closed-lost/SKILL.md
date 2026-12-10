---
name: tier-closed-lost
description: Tiers closed-lost accounts for the Comp AI Revenue dashboard (Tier 1 / 2 / 3), writes a short "why we lost" blurb in the prospect's words, and excludes or holds accounts that shouldn't be worked now. Haiku helpers gather evidence from HubSpot, Ergo (only when needed) and one web search; the main session decides. Used inside /roe-for-dashboard for closed-lost accounts that pass ROE, and on its own to tier accounts already on reps' lists. Read-only everywhere except the POST to the dashboard. Use when a scheduled task or the rep says "tier closed lost", "/tier-closed-lost", or "tier my closed-lost accounts".
---

# /tier-closed-lost

Tiering decides which closed-lost accounts reach reps first. Every account still goes into the Closed Lost V2 sequence, whatever its tier. You research and decide; you never write to HubSpot, Nooks, Ergo or anywhere else except the dashboard.

## Where the accounts come from

- **Inside /roe-for-dashboard:** every closed-lost domain you are about to report **eligible**. Add the tier object below to that result as `"tier": {...}`. Accounts that fail ROE are never tiered.
- **On its own (backfill):** first start the run, then use its code on the POST:
  ```bash
  curl -sS -X POST "$DASH/api/runs/start" "${AUTH[@]}" -H "Content-Type: application/json" -d '{"job":"tiers","run_id":"<run_id>"}' -o "$OUT/run-start.json" -w '%{http_code}\n'
  jq -r '.run_token // empty' "$OUT/run-start.json" > "$OUT/run-token"; chmod 600 "$OUT/run-token"
  ```
  If it answers **409, another tiering run is in progress: stop and report it** (a helper agent reading this file was never meant to run it: stop). Never print the code or give it to a helper. When done: `curl -sS -X POST "$DASH/api/runs/finish" "${AUTH[@]}" -H "X-Run-Token: $(cat "$OUT/run-token")" -H "Content-Type: application/json" -d '{"job":"tiers"}'`. Then `curl -sS "$DASH/api/tiers/pending" "${AUTH[@]}"` returns `{ "accounts": [ { "prospect_id", "domain", "name", "rep", "hubspot_company_id", "hiring", "deal": { "id", "name", "amount", "lost_reason", "opened_on", "lost_on" } } ] }`. `hiring` is the dashboard's job-board check (see step 1, item 5). Tier them all, then POST (step 4).

Today's date is the date in America/New_York. All windows below are measured from it.

## 1. Gather evidence (Haiku helpers)

Use helper agents with the Agent tool's `model: "haiku"`, about 10 accounts per helper and up to 4 at a time. Start each helper's prompt with this brief, word for word (fill in its file), because helpers can see this file on disk, and one that read it has posted its own tiers over the main run's:
> You are a lookup helper for a run that is already in progress. Do only the lookups below and write your results to `<file>`. Do not open any `SKILL.md` or other skill file. Do not call the dashboard (no curl or any HTTP request to comp-ai-revenue.vercel.app), do not start agents, and do not post, save or send anything anywhere. When the file is written, reply with counts only and stop.

Then give it this section and section 3's exclusion list word for word, the accounts, and an output file (`$OUT/tier-evidence-<n>.json`), and nothing else (never this file's path, the dashboard URL or the run code). Helpers gather facts and quote; they do not decide tiers, and they never write to the dashboard.

For each account, record (use `null` when unknown; never guess):

1. **HubSpot deal** (`deal.id`):
   - `dealname`, `amount`, `closed_lost_reason`, `hs_v2_date_entered_current_stage` (lost date), `createdate`, `hubspot_owner_id`;
   - how far it got: `demo_date_occurred` (demo held), and `hs_v2_date_entered_decisionmakerboughtin` (verbal yes) and `hs_v2_date_entered_contractsent` (proposal or contract sent) when present.
2. **HubSpot text:** the deal's and company's notes and logged emails from the last 18 months (search engagements associated with the deal and company; newest first; at most 20). Quote exact sentences that give:
   - the lost reason;
   - timing: renewals, "reach out in X", funding;
   - competitor signing;
   - anything matching an exclusion.
3. **Ergo, only when needed:** ask Ergo (`ask_ergo_agent`, timezone America/New_York) when HubSpot doesn't give a clear lost reason or timing **and** the deal had a call or meeting, or when an exclusion is suspected. One question per account. Name the company and domain, and ask for:
   - why they didn't buy, in their own words, with the date;
   - any date or condition for coming back (renewal, funding, "next quarter");
   - which compliance tool they chose and when they signed;
   - whether they are a partner, reseller or consultancy, or were buying for a client;
   - whether they asked us to stop contacting them.

   Poll `get_ergo_agent_result` every 20 seconds (`sleep 20; echo done`), at most 10 polls. If it doesn't answer, note it and go on.
4. **Original contact:** the deal's primary contact. Are they still at the company? Check HubSpot first (their record's company, and any "left" or bounce notes), then a free `apollo_mixed_people_api_search` for their name at the domain. Record `yes`, `no` or `unknown`.
5. **One web search** for the company name and domain, covering since the lost date:
   - acquired or shut down;
   - new funding;
   - hiring for security or compliance, **only when the dashboard's `hiring` is `null`** (not checked yet). When it is a list, use it instead: each entry is an open role on their own job board (`title`, `family`, `posted_on`), open 4 months or less. A non-empty list counts as "hiring for security or compliance"; an empty list means they aren't;
   - a big new customer.

   In the ROE run, the entry from `/api/roe/pending` carries the same list as `hiringRoles` (`postedOn` instead of `posted_on`).

   Keep only results that clearly name this company.

Each record: `{ prospect_id, domain, deal: {...}, stage: { demo_held, proposal_sent, verbal_yes }, quotes: [ { text, source: "call"|"email"|"hubspot", date } ], timing: { kind, raw, date } | null, competitor: { name, signed_on, stated } | null, original_contact: "yes"|"no"|"unknown", growth: [ ... ], exclusion_hint: { reason, quote } | null, ergo: "used"|"not_needed"|"no_answer" }`.

## 2. Decide the tier (you, the main session)

Read the evidence files and apply these rules in order.

**Exclude** (section 3), or **hold** (below), before tiering.

**Tier 1** if any of these is true:
- **Renewal within 4 months.** Count a renewal they stated ("our Vanta renewal is in March"), or estimate one as the competitor signing date + 12 months. Stated outranks estimated.
- **Signed with a competitor 8–12 months ago,** even with no renewal date stated.
- **They asked us to come back later, and that date is within the next 2 months or passed within the last 6 months.** That includes "reach out in February", "after Q1" or "next quarter". If it passed **more than 6 months ago**, it's Tier 2, not Tier 1.
- **They're waiting on funding** before moving forward. This is enough on its own; don't try to confirm they've raised.
- **Lost for timing,** in their own words ("not right now", "board pushed it to next year").
- **Lost on price or budget,** and the deal got far: proposal sent or verbal yes.

**Hold** instead of tiering when the date they asked for is **more than 2 months away**, like "next summer" said in December. Set `hold_until` to about 2 months before that date (for summer, April 1), and give the tier the account will have then, normally 1. The dashboard keeps the account back and brings it back through ROE on that date.

**Otherwise, score it:**

| Signal | Points |
|---|---|
| Original contact still at the company | +3 |
| Verbal yes / proposal sent / demo held (highest that applies) | +3 / +2 / +1 |
| New funding, or hiring for security or compliance, since the loss (job-board roles count) | +2 |
| Deal amount of $10,000 or more | +1 |

**Tier 2** at 4 or more points. **Tier 3** below 4. Also apply these:
- Lost on price or budget: at least Tier 2.
- Chose a competitor with an unknown signing date: Tier 2.
- **A departed original contact never lowers the tier.** Score it as +0, not a penalty.

**The framework they needed (SOC 2, ISO, HIPAA) doesn't affect the tier.**

When you're unsure, include the account and say why in `notes`, for example "Unclear if buying for themselves or a client". Exclude only on clear evidence.

## 3. Exclusions

Exclude only with a quote or fact that clearly shows one of these, and set `exclude.reason`:
- `partner_reseller`: a consultancy, MSP or MSSP wanting to resell or white-label Comp AI.
- `referral_partner`: wants a referral or affiliate fee rather than to buy.
- `for_a_client`: an agency or freelancer asking on behalf of a client.
- `auditor`: an audit or CPA firm.
- `investor_accelerator`: a VC or accelerator asking about its portfolio.
- `student_personal`: a student or personal project.
- `test_record`: a test record, for example a plus-alias on our own or a rep's domain.
- `acquired` or `shut_down`: the company was acquired or has shut down.
- `stop_contacting`: they **explicitly** asked us to stop contacting them ("stop emailing me", "remove me from your list", "please don't contact us again").

**Not exclusions:**
- "not interested" or "no thanks", without a request to stop;
- a HubSpot email unsubscribe;
- a consultancy or dev shop buying SOC 2 **for its own business**;
- any deal size.

## 4. The tier object

```json
{ "tier": 1, "score": 5,
  "signals": ["Renewal ~Mar 2027 (estimated: signed Vanta Mar 2026)", "Demo held", "Original contact still there"],
  "lost_blurb": "\"Board pushed SOC 2 to Q1, come back in January.\" Price wasn't the issue.",
  "lost_source": "call",
  "timing": { "kind": "renewal_estimated", "line": "Renewal ~Mar 2027 (estimated: signed Vanta Mar 2026)", "date": "2027-03-01" },
  "hold_until": null, "exclude": null, "notes": null }
```

Field rules:
- **`lost_blurb`:** at most 2 sentences. Quote their words when you have them, and never put a paraphrase in quotation marks.
- **`lost_source`:** where the blurb came from: `call`, `email`, `hubspot` or `unknown`.
- **`timing.kind`:** one of `renewal_stated`, `renewal_estimated`, `come_back`, `funding`, `timing` or `competitor_window`.
- **`signals`:** up to 5 short facts behind the tier.
- **Leave out** `hold_until`, `exclude` and `notes` when they don't apply.
- **Never put secrets, contacts' emails or phone numbers** in any field.

- **Inside /roe-for-dashboard:** put it on the eligible result as `"tier"`.
- **Backfill:**
  ```bash
  curl -sS -X POST "$DASH/api/tiers" "${AUTH[@]}" -H "X-Run-Token: $(cat "$OUT/run-token")" -H "Content-Type: application/json" --data-binary @"$OUT/tiers-<n>.json"
  ```
  The payload is `{ "tiers": [ { "prospect_id": 123, ...tier object } ] }`, up to 60 per POST. Write it with `python3 -I`, and check that the response counts add up.

## Summary

Counts only:
- Tier 1, 2 and 3;
- held, with the earliest return date;
- excluded, by reason;
- how many needed Ergo, and how many Ergo didn't answer;
- anything rejected.

No names or quotes.
