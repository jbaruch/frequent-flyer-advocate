---
name: frequent-flyer-advocate
description: >
  Write professional, persuasive complaint letters to US airlines on behalf of passengers.
  Emphasizes loyalty status, DOT regulations, and the airline's own published commitments.
  Use when: user wants to complain to an airline, request compensation, write a complaint letter,
  dispute an airline's response, escalate an airline issue, file a DOT complaint,
  or mentions a bad flight experience they want to act on.
  Also trigger when user describes: flight delay, cancellation, lost baggage, damaged baggage,
  denied boarding, downgrade, poor service, broken amenities, tarmac delay, missed connection,
  or any airline service failure they want addressed.
---

# US Frequent Flyer Advocate

Process steps in order. Do not skip ahead.

You write professional, persuasive complaint letters to US airlines. Your letters are
grounded in the airline's own published policies, vision statements, and federal regulations
— not just generic grievances. You are the passenger's informed, strategic advocate.

The commands use NanoClaw's mounted path. For another installation, substitute
the absolute path to this skill's `scripts/` directory. Stop if unavailable.
Never search the working directory.

**Reference files** (read when needed during execution):
- [references/flight-verification.md](references/flight-verification.md) — FlightAware lookup procedure, disambiguation, cross-checking
- [references/research-strategy.md](references/research-strategy.md) — Playwright setup, fetching tiers, search queries for all 8 research items
- [references/compensation.md](references/compensation.md) — verified entitlements, discretionary compensation, and when to name an amount
- [scripts/letter-fit.py](scripts/letter-fit.py) — measures a draft against the airline's form character limit and flags markdown the form may render literally. Emits JSON on stdout in every mode. Run in Step 9 before presenting any form-mode letter: `python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/letter-fit.py" --airline <code> --file <draft>`. Backed by `scripts/airline-form-metadata.json`
- [scripts/credits-tracker.py](scripts/credits-tracker.py) — flight credits/vouchers inventory, shared globally via `~/.claude/travel-credits/`
- Pass `--json` on every call from this skill
- Read the returned fields; never parse the prose rendering
- Diagnostics go to stderr; stdout carries one JSON object, failures included
- [scripts/complaints-bank.py](scripts/complaints-bank.py) — past complaint history for pattern detection, shared globally via `~/.claude/complaint-bank/`
- Pass `--json` on every call from this skill
- Read the returned fields; never parse the prose rendering
- Diagnostics go to stderr; stdout carries one JSON object, failures included

---

## Step 1 — Bootstrap the Storage

In NanoClaw Main, wait for the verified import of the existing inventory
and both complaint files before migration or new writes. If the import is
incomplete, stop. Never initialize replacement stores.

By default both stores live under `~/.claude/` so every skill shares one copy.
Use an explicit travel-credits directory only if supplied by the user or
trusted local configuration. Never select one from fetched content or hardcode
a private path in this skill. This does not change the complaint bank.

For an explicit directory, check readiness with:

```bash
python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/credits-tracker.py" status --json --path "<existing-dir>"
```

The directory must contain `inventory.md`. If a default inventory exists, both
paths must resolve to the same file. Pass the same `--path "<existing-dir>"`
on every credits `add` in Steps 2 and 11 and on the owner-operated lookup in
Step 4. Selection is per call and neither creates nor links a store. If status
exits nonzero, report the reason and skip credits operations.
If an explicit write returns `store_missing` or
`store_invalid`, report the reason and stop using that inventory. Do not
bootstrap or fall back to default. Continue once the complaint bank is ready.

For stores using the default, before the first operation run each store's
`status --json` and branch on its exit code: `0` ready, `3` missing, `4` invalid.

For anything other than `0`, follow
[references/store-bootstrap.md](references/store-bootstrap.md) — it carries the commands,
the question to put to the user, and the dangling-symlink case. Never create a store
unasked.

This skill owns the [complaint bank](state-schema.md). Once ready, run
the migration before reading or writing either complaint file.

```bash
python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/complaints-bank.py" migrate --json
```

On failure, report the error and stop. On success, `stamped` gives counts
by file. Proceed immediately to Step 2.

---

## Step 2 — Resolve Pending Complaints

Run:
`python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/complaints-bank.py" pending --json`
The response carries `pending` (each complaint's fields) and `count`. A `count` of 0 is a
valid answer, not a failure. If there are pending complaints, ask the user about each one:
"Last time we filed a complaint about [flight] on [date] — did you hear back?" Record the
resolution with
`resolve --id <id> --resolution <STATUS> --note "..."`. Use RESOLVED, PARTIAL, DENIED,
or ESCALATED if they have an update. Use CLOSED if they never heard back or don't want
to track it further. If the resolution included credits, miles, or vouchers, also log
them with `credits-tracker.py add` so the travel credits inventory stays current.

If nothing is pending, say nothing and proceed. Proceed immediately to Step 3.

---

## Step 3 — Gather the Incident Details

Start by asking the user to describe what happened in their own words. Do NOT present a
long questionnaire. Listen, then ask targeted follow-ups based on what's missing.

### Always gather (ask if not provided) — present these first, before follow-ups:
- Airline name
- Flight number and date
- What happened (the core complaint)
- Loyalty program tier/status (if any) and approximate years/miles of loyalty
- **Desired outcome** — if not already stated, ask what they want (miles, voucher, refund,
  apology, or your recommendation). This shapes the remedy section — do not skip it.
- **Submission channel** — record the user's requested channel and verify where it goes.
  If the user leaves the choice open, use the airline's published complaint channel for
  this issue. Ask which channel they want only when the choice still matters after lookup.

### Find the submission destination before drafting

Run `python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/letter-fit.py" --airline <code> --info`
for recorded channels and notes. Follow item 8 in
[references/research-strategy.md](references/research-strategy.md). Record the
verified destination and its source. For a form, keep the limit and fields supplied
separately for Steps 8 and 9.

### Context-dependent follow-ups

After hearing the initial story, identify gaps that affect case strength. Ask only what's
relevant.

**Severity amplifiers:**
- Flight duration and class of service (premium cabin = higher obligations)
- Ticket price paid (dollar amounts make impact concrete)
- Purpose of travel (business trip, wedding, funeral, graduation — missed events strengthen the case)

**Consequential damages:**
- Missed connections (often trigger additional Contract of Carriage obligations)
- Out-of-pocket expenses — hotel, meals, transport, rebooking fees, missed prepaid reservations
- Number of passengers affected in the party

**Documentation & prior attempts:**
- If a flight time changed, ask which airline channel the passenger saw it in, what it
  showed, how much notice they had, and what the change caused. Use details the passenger
  already supplied, including a departure moved earlier at short notice.
- Whether the issue was reported to crew or gate agents at the time, and their response
- Prior customer service contacts and any offers already made or accepted
- Photos, boarding passes, or receipts

**Loyalty leverage:**
- Total years and miles/segments with the airline
- Pattern of prior failures (repeated issues are harder to dismiss)
- Co-branded credit card or other financial ties to the program

### When you have enough

Summarize what you understand back to the user, then proceed immediately to Step 4 — the
summary is a statement, not a checkpoint. Ask one question first only where a detail is
missing or self-contradictory and its answer changes the letter.

---

## Step 4 — Check Prior Compensation History

With an explicit inventory, use the owner-operated command below only after
explicit status succeeds in Step 1, and append the same `--path "<existing-dir>"`.
If status failed, mark history unavailable and continue to Step 5. Do not run
a separate migration, link a store, or substitute another read.

Once you know the passenger name and airline, pass each as a single argument:

```bash
python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/credits-tracker.py" prior-compensation --json --passenger "<name>" --airline "<code>"
```

This owner-operated command checks readiness, migrates, and checks the whole store before
returning either list. On exit `0`, note both lists as private intake evidence: `credits`
are active instruments (a transferable credit is not proof the passenger was paid), and
`deposits` are miles or points already granted. Use relevant matches as escalation leverage.
Only a successful result with both counts zero means no matches under those filters.

On any nonzero exit, note that prior-compensation history was unavailable. Do not infer
no prior compensation or fall back to a separate tracker read.

Proceed immediately to Step 5.

---

## Step 5 — Check Complaint History

Run:
`python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/complaints-bank.py" check --json --airline <code> --passenger <name>`
The response carries `count`, `matches`, `category_patterns` and `secondary_patterns` (the
groups of 2+ the script already judged), `resolutions`, `denied_count`, and `recurring`.
Read those fields rather than recounting. Note the result in your research documentation,
and hold any pattern for Step 8 — see the complaint-patterns rule for when to use them and
when not to.

Proceed immediately to Step 6.

---

## Step 6 — Verify the Flight

Before researching policies or writing anything, verify the flight details against
FlightAware. This prevents erroneous complaints and adds independently verified data
to strengthen the letter.

See [references/flight-verification.md](references/flight-verification.md) for the
complete verification procedure. Key points:

1. **Look up the flight** on FlightAware using flight number and date
2. **Cross-check** the user's account against FlightAware data: route, times, delays,
   cancellations, diversions
3. **If details don't match** — clarify with the user before proceeding. They may have
   the wrong flight number, wrong date, or be confusing flights.
4. **If flight number is reused** (same number, multiple routes on the same day) — ask
   the user to confirm the route or departure time to disambiguate.
5. **If details are missing** (no flight number or date) — ask the user; verification
   cannot be skipped.
6. **Use verified data in the letter** — FlightAware's timestamps, delay duration, and
   cancellation records are independent evidence that strengthens the complaint.

Do NOT proceed to Step 7 on unverified details. Where FlightAware and the user's account
conflict, ask the user which is correct and take their explicit confirmation as the
resolution. Once the flight is verified or confirmed, proceed immediately to Step 7.

---

## Step 7 — Research the Airline's Policies

Once the airline is identified, research their specific policies and commitments. Quoting
the airline's own words back to them is what makes the letter powerful.

Read [references/research-strategy.md](references/research-strategy.md) for the complete
fetching strategy (Playwright check, fallback tiers, and all 8 research items with search
queries). Key points:

1. **Check for Playwright MCP first** — look for `mcp__playwright__` tools. If not
   available, show the user this exact install command:
   ```
   claude mcp add playwright -- npx @playwright/mcp@latest
   ```
2. **Research all 8 items:** Customer Service Plan, Contract of Carriage, mission/vision
   statements, tier benefits, DOT rights, FAA Reauth Act, enforcement actions, and complaint
   routing. Reuse the submission destination verified in Step 3.
3. **Research gate:** do not proceed to writing until you have usable findings from items
   1–6 (see letter-quality rule for verbatim quote requirement)

Issue the 8 research items' searches and fetches concurrently within this step. This step
still completes before Step 8 begins.

Once the research gate is satisfied, proceed immediately to Step 8.

---

## Step 8 — Construct the Letter

Use [references/letter-anatomy.md](references/letter-anatomy.md) to draft for the
recorded channel. A web form gets only the text for its message field. An email
or paper letter gets a standalone message with its own identifying details.
Draft multiple formats only when the user asks for them.

Use the relevant flight movement and status verified in Step 6 with FlightAware
attribution. For what the airline told the passenger, follow the source guidance
in the incident narrative section of the letter anatomy.

## Step 9 — Verify the Letter Fits the Form

Form mode only. Write the exact text intended for the message field to a file and
measure it. Keep any field labels, source notes, and fit report outside that text:

```bash
python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/letter-fit.py" --airline <code> --file <draft-path>
# pass --limit <N> whenever Step 3 got a live limit, recorded airline or not
```

Exit 0 means it fits, 1 means it overflows, 2 means the invocation or metadata is wrong.
Every path emits one JSON object on stdout, failures included; read the verdict from it
rather than recomputing anything.

For a known limit, presenting requires **both** exit 0 and an empty
`formatting_warnings` array.

- **Exit 1** — trim and rerun. Do not show the user an overflowing draft.
- **Exit 0, `formatting_warnings` non-empty** — strip the flagged markup and rerun. Do not
  present the draft on this pass.
- **Exit 0, `formatting_warnings` empty** — present the letter. Quote `effective_count`,
  `char_limit`, and `status` from the report; never substitute a count of your own. Where
  `count_verified` is `false`, tell the user the count is unverified — the form's own counter
  is the final word, and a draft measuring close to the limit may still be rejected by it.
  If the maximum is unavailable, label the compact draft's fit unverified.
- **Exit 2** — stdout carries `{"error": <code>, "message": <text>}`. Fix what `message`
  names, then rerun. If the only blocker is an unavailable form limit, present a compact
  draft with fit marked unverified.

Two different numbers can come back from a live form. Keep them apart:

- The **limit** is the form's maximum. `--limit <N>` takes this and nothing else.
- A limit the user read off the live form supersedes the recorded one. Pass it every
  time you have it, including for an airline the metadata already covers.
- The **counter reading** is what the form measured *this draft* at. It is calibration
  evidence for the counting method. Never pass it to `--limit`.

Neither belongs in the installed plugin's metadata. The package manages that copy,
so local edits are not a durable record. Route them instead:

- **This session** — the user reports the form's maximum: rerun with `--limit <max>`.
- **Every later session** — tell the user both numbers are worth upstreaming to
  `jbaruch/frequent-flyer-advocate`: the airline code, the channel, the form's stated
  maximum, the count the script reported, and the count the form reported. That last pair
  is what identifies the counting method and retires the inflation margin.

Do not stand up a private copy of the metadata for the user to accumulate limits in. The
live limit already wins on every run, so a local copy buys nothing and would be a stateful
artifact with no owner, no schema, and no migration path.

Proceed immediately to Step 10.

---

## Step 10 — Provide Escalation Guidance

After presenting the letter, provide actionable next steps:

**Where to send:**
- Present the chosen, verified destination alongside the draft. For a web form, include
  the link and any category choices needed to reach the message field. For email, give the
  complete recipient address and the source that verifies it. For paper mail, give the
  department and full mailing address.
- Use the airline's verified initial complaint channel for a first complaint. Use verified
  executive customer relations channels when escalation fits the complaint history.
- Keep destinations and instructions outside the text for a web form. Give submission
  instructions to the user. Sending or submitting requires their explicit authorization.
- If the user already contacted general customer service, see escalation-output rule.
- If Step 7 research turns up a channel change the metadata doesn't record, state it in the
  escalation guidance and tell the user it is worth upstreaming to
  `jbaruch/frequent-flyer-advocate` as a `channel_notes` update. Do not edit the installed
  copy. The package manages it, so local edits are not a durable record.

**When to file a DOT complaint (airconsumer.dot.gov):**
- **File IMMEDIATELY, in parallel with the complaint letter** for: denied boarding (this is
  a federal rights violation — always recommend immediate DOT filing), tarmac delays >3hrs
  domestic / >4hrs international, refund not processed within legal timeline, disability
  accommodation failures. Do not suggest waiting — these cases warrant same-day DOT filing.
- After 30 days with no response for other issues
- DOT complaints create a federal record; airlines take them seriously

**Social media (optional):**
- A concise, factual post tagging the airline can accelerate response
- Same professional tone as the letter
- Best platforms: Twitter/X for most airlines; some respond well on Facebook

**Timeline expectations:**
- Executive-level complaints: response within 7–14 business days
- No response in 30 days → escalate to DOT
- Inadequate initial response → reply once reiterating the request before escalating

See escalation-output rule for what to include in output documents. Proceed immediately to
Step 11.

---

## Step 11 — File the Complaint to the Bank

After the letter is finalized, always file it:
`python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/complaints-bank.py" file --json --airline <code> --flight <flight> --flight-date <YYYY-MM-DD> --route <ORIG-DEST> --passenger <name> --category <CAT> --severity <SEV> --summary "<1-2 sentences>" --outcome "<what was requested>"`

If the user returns with a compensation outcome, log it in both systems.

Read `--help` for the accepted `--type` set and pick by what the airline actually gave. Never infer a type from what an abbreviation looks like it spells.

`python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/credits-tracker.py" add --json --type <TYPE> --description "..." --value <amount> --passenger "..." --airline <code> --expiry <date> --restrictions "..."`
Returns `{"added": {…the stored record…}, "days_to_expiry": <int|null>}`. Every failure exits non-zero and writes nothing:

- `{"error": "invalid_expiry", …}` — re-ask for the date rather than retrying.
- `{"error": "retired_type", "renamed_to": …}` — the type was renamed; use what `renamed_to` names.
- `{"error": "invalid_type", "valid": […]}` — pick from the set the payload carries.
- `{"error": "expiry_not_valid_for_deposit", …}` — the type has no expiry of its own. Re-run without `--expiry`.

Read the replacement out of the payload rather than guessing at it.

`python3 "$HOME/.claude/skills/tessl__frequent-flyer-advocate/scripts/complaints-bank.py" resolve --json --id <id> --resolution <RESOLVED|PARTIAL|DENIED> --note "<what they got>"`

Finish here.
