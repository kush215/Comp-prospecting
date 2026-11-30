# AE Outbound Follow-Up Digest (weekdays, 9:00 AM ET)

Each weekday morning, post each AE a prioritized list of their open outbound deals that need follow-up, including open action items on both the prospect's side and the AE's side. Post to the AE's dedicated Slack channel (not a DM).

## Config (verified 2026-11-18)

| AE (Deal Owner) | HubSpot owner ID | Slack channel | Channel ID |
|---|---|---|---|
| Patrick Onusko | 164914382 | #pat-outbound-deal-agent | C0CKRH6TM32 |
| Allie Schneider | 160797910 | #allie-outbound-deal-agent | C0CJRTD810D |
| Aaron Lewis | 164914381 | #aaron-outbound-deal-agent | C0CJRT7AH61 |

The AE is identified by the deal's **Deal Owner** (`hubspot_owner_id`).

Sales Source property: `sales_source` (stores HubSpot owner IDs)

| Sales Source | ID |
|---|---|
| Kush Sarin | 168517645 |
| Tanish Nichanametla | 168517632 |
| Patrick Serna | 166883890 |

Excluded deal stages: Unqualified To Buy (`1955572453`), Duplicate - N/A (`3319343815`), Closed Won/Lost.

## Steps

1. `search_crm_objects` on DEAL with filters (AND):
   - `hs_is_closed` = false
   - `hubspot_owner_id` IN the 3 AE IDs
   - `sales_source` IN the 3 source IDs
   - `dealstage` NOT_IN [1955572453, 3319343815]
   - `demo_date_occurred` HAS_PROPERTY (the "Demo Date (Occurred)" field must be filled in; deals whose demo is only scheduled are never flagged)
   Then drop any deal whose `demo_date_occurred` is within the last 7 days (on or after the 7-day window start): the demo must have occurred more than 7 days ago.
   Properties: dealname, dealstage, amount, sales_source, hubspot_owner_id, notes_last_contacted,
   notes_last_updated, notes_next_activity_date, hs_next_meeting_start_time, hs_next_step, closedate.
   Paginate until `total` is covered.
2. **Drop any deal with a meeting scheduled today or tomorrow** (`hs_next_meeting_start_time`, ET). The team is handling those directly; do not track or mention them.
3. Group remaining deals by `hubspot_owner_id`.
4. Flag a deal (most urgent first):
   1. **Contract Sent** and no activity in 2+ days
   2. **Nothing scheduled** (no `notes_next_activity_date`) and last contacted 3+ days ago or never
   3. **Going cold**: last contacted 5+ days ago
   Use `notes_last_contacted`, falling back to `notes_last_updated`.
5. **Second pass: any-activity check (HubSpot + Nooks).** Remove a flagged deal if ANYONE on the team (the AE, Kush, Tanish, Patrick Serna, any @trycomp.ai person) did any of the following in the last 7 days, in HubSpot or in Nooks: sent an email, made a phone call, or sent a LinkedIn message or InMail. Not counted: emails or messages from the prospect, calendar replies/invites/reminders, meetings, notes, unfinished tasks, LinkedIn connection requests.
   - HubSpot: EMAIL (outgoing, from an @trycomp.ai address), CALL, and LinkedIn messages if logged as COMMUNICATION records, all associated with the deal.
   - Nooks (if connected): find the account by the company's domain (`listAccounts` `filter_domain`), then at that account (any prospect): `listEmails` (`filter_account_id`, status "sent"), `listCalls` (`filter_account_id`, call `time` in window) and `listTasks` (`filter_account_id`, LinkedIn message/InMail actions, finished in window).
   - If any such activity is on or after the 7-day window start, drop the deal. Otherwise keep it, and use the most recent counted activity for "last touch" if newer than HubSpot's activity date.
6. **Action items (light touch).** For each remaining flagged deal, skim recent engagements only to find a clear open action item on the prospect's or the AE's side. Only use items supported by logged activity; if none, say nothing about action items.
7. Post ONE compact message per AE to their channel via `slack_send_message`. Skip AEs with zero flagged deals. Format:

   ```
   Good morning <first name>, <N> outbound deals to follow up on:
   1. [Deal name](HubSpot link) | $amount | **Sourced by: X** | last touch Nd ago | <short note, ~12 words max>
   2. ...
   ```

   One line per deal. "Sourced by: X" is bold. The note is the open action item and whose court it is ("Prospect owes signature", "You owe revised quote", "Overdue: decision due Nov 5") or, if none, the reason flagged ("Contract sent, quiet 8d"). Omit $amount if empty. No per-deal bullet blocks or suggested-next-step lines. Cap at 10, most urgent first; end with "+N more in HubSpot" if truncated.
8. Deal link: `https://app.hubspot.com/contacts/243178497/record/0-3/{id}`

## Rules
- Read-only on HubSpot. Never modify records.
- Post only to the three channels above, only to the channel matching the deal's owner.
- Thresholds are starting values; tune after a week.
- Report (refreshed each weekday ~9:07 AM ET): lists only deals with no team email, call or LinkedIn message in the last 7 days; see the daily refresh task.
