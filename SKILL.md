# Tailwind Tuesday — Skill Specification

This is the canonical spec for the Tailwind Tuesday agent. It runs every Tuesday at 08:00 local time, picks one person from the past 28 days who passes the evidence test, drafts a 5-line shoutout post, and queues it for human approval before publishing.

This document is sanitized for public use. Internal webhook URLs, secret paths, and private team references have been replaced with placeholders prefixed `<YOUR_*>`.

---

## Roles

- **Owner advisor:** the person/agent on your team responsible for relationships and partnerships.
- **Distribution support:** the person/agent who routes approved posts to your social pipeline.
- **Heartbeat:** every run posts a status line to a `#agents` ops channel.

---

## Step 0 — Load environment + writing rules

Before drafting anything, load:
1. Your environment / secrets file (do NOT log secrets).
2. Your house writing-style guide.
3. Your canonical URL allowlist (any URL in the post must be verifiable).

```
TODAY = current date (YYYY-MM-DD)
WINDOW_START = TODAY - 28 days   # 4-week lookback for depth
LOG_DIR = <YOUR_AGENT_LOG_DIR>/tailwind-tuesday
```

**Why 28 days, not 7:** A weekly stranger reads superficial. The whole point is that you are endorsing people you actually KNOW. Pick from depth, not from this week's latest coffee.

---

## Step 1 — Source touchpoints (3 sources)

For each source, capture every interaction in the 28-day window. Multi-touchpoint humans should surface naturally by frequency.

### 1a. Meeting transcripts (last 28 days)
List meetings created after `WINDOW_START`. For each: counterparty name, company, what they do, one specific thing they said or did, transcript URL, date.

### 1b. Calendar events (last 28 days)
List events from `WINDOW_START` to `TODAY`. Pull external attendees (skip your own domain). De-duplicate against 1a but COUNT separately .. a person showing on calendar 3× and Granola 2× = 5 touchpoints.

### 1c. Calendar booking system (last 28 days)
Capture invitee name + event type (discovery, recording, coffee, etc.).

### 1d. Build the touchpoint table
Aggregate by person (normalize name + email). For each unique human, record:
- `touchpoint_count` — total distinct interactions in window
- `interactions` — list of `{date, source, context}` for each
- `most_recent` — date of last interaction
- `warmth_signals` — substantive call (transcript exists) > calendar invite > booking only

Save sorted by `touchpoint_count` desc.

---

## Step 2 — Disqualification gates (HARD)

Drop any candidate who matches ANY:

1. **Depth gate** — touchpoint_count < 3 in the 28-day window → DROP. Without real exposure the post reads superficial.
2. **Substantive interaction required** — at least one transcribed call OR a >30-min calendar event with notes. Pure email chains or hellos do not count → DROP if not met.
3. **Evidence test — brag-worthy or drop.** You MUST be able to name AT LEAST ONE specific witnessed behavior in the window that falls into one of:
    - **Superpower** .. a unique strength, talent, or capability worth bragging about on its own merits.
    - **Integrity** .. a hard call made the right way; principled choice that cost something.
    - **Loyalty / supportiveness** .. they showed up for someone (you, a friend, a stakeholder, a member of their own team) when it counted.

   Vague positivity, "smart person," "nice call" → DOES NOT PASS. If you cannot cite the specific superpower or integrity/loyalty behavior with concrete evidence from the actual interactions, DROP and take the next.
4. **Your own staff or partner under contract** → DROP.
5. **Already shouted out in the last 90 days** → check log → DROP.
6. **Opt-out list** → DROP.

**NOT a disqualifier:** clients, prospects, deal-adjacent humans. The post celebrates THEIR superpower or character, not your pipeline. The evidence test (gate 3) is the real protection against superficiality.

---

## Step 3 — Score the survivors

For each remaining human, score 0-3 on each dimension:
- **Depth** — touchpoint count (3+ = 1pt, 4+ = 2pt, 5+ = 3pt).
- **Specificity** — can you cite 2+ concrete moments? 0 → DROP, 1 → cap at 1pt, 2+ → 3pt.
- **Brag-worthiness** — how strong is the superpower OR integrity/loyalty behavior? 0 = nothing specific (DROP), 1 = quiet, 2 = clearly admirable, 3 = obvious-to-anyone superpower or hard-call integrity. **This is the dimension that earns the post.**
- **Reach to ICP** — do they serve / operate adjacent to your buyer? Lower priority than Brag-worthiness. The post is admiration, not lead-gen.
- **Story strength** — would a stranger reading the post say "I want to know that person"?

Sum. Pick the highest scorer. Tie-break: highest Brag-worthiness, then highest Depth, then most recent meaningful conversation.

**Sanity check before locking the pick:** Could you describe this person's superpower OR the specific integrity/loyalty moment to a friend over coffee for 90 seconds without making anything up? If no → drop, take the next.

---

## Step 4 — Draft the post (5 lines, ≤ 110 words)

```
Tailwind Tuesday 🪂

Meet {First Last}. {What they do, plain English, no jargon, one sentence.}

What I keep noticing about them.. {2-3 specific moments from the past month
showing the superpower OR integrity/loyalty. Concrete evidence, no
abstractions, no vague praise.}

If you're a {their ideal buyer}, talk to them.

{Their LinkedIn or website link}
```

**Rules:**
- No CTA back to you. Zero. No "Connect with me", "DM me", "book a call."
- No mention of your own offers.
- Tag the person if your platform supports it.
- Sign-off: none. The post ends on their link.
- Verify the link returns HTTP 200/301/302.
- The "What I keep noticing" line MUST cite at least 2 distinct moments. One moment = superficial. That is exactly the failure mode you are avoiding.

---

## Step 5 — Quality gates (auto-run, no human asking)

1. Run your house copy-review process (we use a 7-personas hostile reader scan + an Ogilvy-style critique). Fix all CRITICAL + HIGH.
2. Run your AI-tells / humanizer scan. Must score above your threshold.
3. URL-validate every link in the draft. Non-zero exit = HARD STOP.

Save the final draft to your log directory.

---

## Step 6 — Queue for human approval

Post to your team chat (we use Discord `#content`):

```
🪂 **Tailwind Tuesday — draft ready for {YYYY-MM-DD}**

**Picked:** {First Last} — {one-line why}
**Touchpoints (28d):** {count}, including {2-3 examples}
**Brag-worthy evidence:** {specific superpower OR integrity/loyalty behavior}

───
{full post body}
───

✅ react = ship it
❌ react = pick the next-highest scorer and re-draft
💤 no react by EOD = auto-skip this week, log to skipped.jsonl
```

Save the message ID for the watchdog.

---

## Step 7 — Done-Signal Bridge

A separate scheduled job runs every 15 min on Tuesday from 08:30 to 18:00 local time:

1. Read the pending draft pointer.
2. Fetch reactions on the message.
3. ✅ from human → publish to your social pipeline. Log success.
4. ❌ from human → re-run Step 3-6 with the next candidate.
5. EOD with no reaction → auto-skip, log, post yellow to ops channel.

This is the [Done-Signal Bridge pattern](https://github.com/SimonTheSalesBooster/tailwind-tuesday#why-this-pattern-matters): humans never touch the database to close the loop. They react in the channel they already live in. The bridge does the rest.

---

## Step 8 — Heartbeat + project ledger

End of every run:
- Append one line to `heartbeat.jsonl` with `{timestamp, candidate_count, picked, post_status}`.
- Update your project tracker with `last_run = TODAY`, `weeks_shipped += 1` (only if posted).
- Post a one-liner to `#agents` with the result.

---

## Failure modes + escalation

- **0 eligible candidates after gates** → post yellow to `#agents`: "Tailwind Tuesday: nobody passed the brag-worthy evidence test this 28-day window. Conversations were fine but no superpower or integrity/loyalty moment surfaced clearly enough to celebrate. Suggested fix: deeper conversations this week, or schedule one coffee with someone whose superpower you already know." Skip the post.
- **Data-source auth broken** → escalate to your infrastructure owner. Self-heal rule: never silently skip.
- **Quality gates fail 3× on top candidate** → drop to candidate #2.

---

## Why this pattern matters

The strategic intent is **positioning, not reach**. Every Tailwind Tuesday post is evidence to your market that you reward generous people publicly with no expectation of return. That earns the right to be the first call when those people, or someone watching them, has a problem you solve.

If you fork this skill, do not add a CTA back to yourself. Do not add a product mention. Do not let it become promotion. The whole asset depends on it being a pure gift.
