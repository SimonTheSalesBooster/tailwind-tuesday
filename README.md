# 🪂 Tailwind Tuesday

> *The weekly go-giver ritual that runs on autopilot.*

Every Tuesday, one person in our network gets a public tailwind from Strategy Sprints.

Not a promotion. Not a pitch. Not a kickback.

A specific, evidence-backed shoutout celebrating one **superpower**, one **integrity moment**, or one act of **loyalty** we have witnessed in the past month. Then we tag them, point our audience their way, and ask for nothing in return.

This repo is the system: the post template, the selection logic, the cloud agent that drafts it for us every Tuesday morning. Take it. Run it. Build your own version. The world has too many promoters and not enough endorsers.

---

## Why this exists

If you spend ten years in a network and you have never publicly bragged about anyone, you are not in a network. You are in a contact list.

The companies that win long games are run by **super-connectors**: people who lift others without keeping score. The math eventually catches up. Every Tailwind Tuesday post is small evidence to our market that Strategy Sprints rewards generous people publicly. Six to eighteen months later, when those people, or someone watching them, has a sales-acceleration problem, we are the first call.

We did not invent this. We just turned it into a ritual that fires every Tuesday at 08:00 Vienna whether Simon remembers or not.

---

## The post format

Five lines. Under 110 words. No exceptions.

```
Tailwind Tuesday 🪂

Meet {First Last}. {What they do, plain English, one sentence.}

What I keep noticing about them.. {2-3 specific moments from the past
month showing the superpower OR integrity/loyalty. Concrete evidence,
no abstractions, no vague praise.}

If you're a {their ideal buyer}, talk to them.

{Their LinkedIn or website link}
```

See [`examples/sample-post.md`](examples/sample-post.md) for a fictional rendered example.

**What is NOT in this post:**
- No CTA back to us. Zero.
- No mention of our offers, our calendar, our newsletter.
- No "DM me to learn more about..." anything.
- No sign-off. The post ends on their link.

The whole thing depends on being a pure gift. The moment you slip a CTA in, the post becomes promotion and the audience can smell it.

---

## The selection logic

Most "shoutout posts" online are forgettable because they pick whoever the author met yesterday. We solved that with three gates.

**Gate 1 — Depth (3+ touchpoints in 28 days).** Below three real interactions in a four-week window, the author does not actually know the person. The post will read superficial because it is.

**Gate 2 — One substantive touchpoint.** A transcribed call OR a 30-minute meeting with notes. Calendar invites and Calendly hellos do not count.

**Gate 3 — Evidence test (the one that matters).** Name a specific witnessed moment that falls into one of:
- **Superpower** .. a unique strength, talent, or capability worth bragging about on its own merits.
- **Integrity** .. a hard call made the right way; a principled choice that cost something.
- **Loyalty / supportiveness** .. they showed up for someone when it counted.

If you cannot cite the specific behavior with concrete evidence from the actual interactions, drop and pick the next person. Vague positivity ("smart person", "great call") fails the gate every time.

**Not a disqualifier:** clients, prospects, deal-adjacent humans. The post celebrates THEIR superpower, not your pipeline.

Full system: [`SKILL.md`](SKILL.md). Cloud-agent prompt: [`prompts/cloud-agent.md`](prompts/cloud-agent.md).

---

## The architecture

```
Every Tuesday 06:00 UTC
       │
       ▼
┌─────────────────────────┐
│  Cloud agent fires      │
│  (Granola + Calendar +  │
│   Calendly + CRM)       │
└──────────┬──────────────┘
           │ Builds 28-day touchpoint table
           │ Applies 3 gates
           │ Scores survivors
           │ Drafts the 5-line post
           ▼
┌─────────────────────────┐
│  Discord #content       │
│  with ✅ / ❌ / 💤       │
└──────────┬──────────────┘
           │ Human reviews in 90 seconds
           │ ✅ ships
           ▼
┌─────────────────────────┐
│  Voice feed → SocialBee │
│  → LinkedIn (native)    │
└─────────────────────────┘
```

If nobody passes the evidence test that week, the agent posts yellow ("schedule one coffee with someone whose superpower you already know") and skips. Better silence than vague praise.

---

## What this repo gives you

| File | What it is |
|---|---|
| [`README.md`](README.md) | This page. The why. |
| [`SKILL.md`](SKILL.md) | The full skill spec, sanitized for public use. |
| [`prompts/cloud-agent.md`](prompts/cloud-agent.md) | The exact prompt the cloud agent runs every Tuesday. |
| [`examples/sample-post.md`](examples/sample-post.md) | Rendered example output. |
| `LICENSE` | MIT. Use it, fork it, run it. |

The repo is intentionally small. The whole point is that the system is simple enough to copy in an afternoon.

---

## Why we open-sourced this

Two reasons.

**One,** every founder we coach asks the same question: *"how do I show up online as a go-giver without it feeling like I am performing?"* This is one answer. Make the ritual mechanical so the human stays human. The agent picks who. You ✅ in 90 seconds. The endorsement is real because the evidence is real.

**Two,** this ritual is one tiny piece of how we operate at Strategy Sprints. We help B2B founders install AI-powered sales, marketing, and ops in 90 days. If this kind of thinking maps to your business, the rest of our methodology probably does too.

---

## About Strategy Sprints

We help B2B founders ($1M-$50M revenue) double sales velocity in 90 days. AI collaborators, not AI tools. Real team, real systems, real numbers.

**Offer ladder:**

| Format | Investment | Duration | Best for |
|---|---|---|---|
| **Jetpack Workshop** | $5,000 | 1 day | Founders who want to see what's possible and start implementing the same afternoon. |
| **90-Day Sales Acceleration** | $9,000/mo × 3 | 90 days | Founders ready to install AI-powered sales + marketing + ops with our team. |
| **200K Club** | $900/mo × 12 | 12 months | Founders who want ongoing group coaching with 4 other founders on the same trajectory. |
| **Custom Team Coaching** | $9,000/mo × 3 (or $5K/mo × 12) | 3-12 months | When the buyer's team needs the acceleration, not just the founder. |

**Live questions we are obsessed with right now:**
1. What is the minimum viable human in a sales organization?
2. How do you sell the complete arc from revenue to freedom?
3. Where is the line between AI-driven and high-touch selling?
4. How do you maintain pricing power when AI commoditizes everything?

If any of these is keeping you up at night, the easiest next step is a 30-min coffee.

---

## Talk to us

| Reason | Link |
|---|---|
| 30-min coffee with Simon | [calendly.com/simonseverino/coffee-with-simon](https://calendly.com/simonseverino/coffee-with-simon) |
| Discovery call (90-day Sprint fit check) | [calendly.com/strategysprint/discovery-call](https://calendly.com/strategysprint/discovery-call) |
| Be a guest on The Sales Show | [calendly.com/simonseverino/recording](https://calendly.com/simonseverino/recording) |
| The methodology, the podcast, the tools | [strategysprints.com](https://strategysprints.com) |
| Free tools | [strategysprints.com/tools](https://strategysprints.com/tools) |
| The blog | [strategysprints.com/blog](https://strategysprints.com/blog) |

If you build a Tailwind Tuesday for your own network, send us the link. We will tailwind you back.

---

*Built by Simon & The Sprinters. Run by an AI agent every Tuesday at 08:00 Vienna time. Reviewed by a human in 90 seconds.*
