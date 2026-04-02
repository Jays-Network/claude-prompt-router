# 🧭 Claude Prompt Router

**A Claude skill that routes any prompt to the right model tier — Free, Haiku, Sonnet, or Opus — to eliminate unnecessary Pro token usage.**

Built for developers and teams who use Claude daily and want to stretch their Pro plan as far as possible without thinking about it every time.

---

## What It Does

The Prompt Router analyzes your prompt and recommends the lowest viable Claude tier that can handle it well. It accounts for:

- **Task complexity** — not just what you're asking, but how hard it actually is to answer
- **Claude Projects memory** — if your Project already stores relevant context, the router applies a *Memory Discount* and routes one tier lower
- **Workflow state** — whether you're mid-workflow in Pro or doing a standalone task that the free tier can handle
- **Context size vs. cognitive load** — a 100,000-token document needing a summary is still a Haiku task (length ≠ complexity)

---

## The Four Tiers

| Tier | Cost | Best For |
|------|------|----------|
| **Free Tier** | $0 | Standalone questions, casual lookups, brainstorming, concept explanations — zero Pro tokens spent |
| **Haiku 4.5 (Pro)** | Low | Simple Pro tasks needing Projects context. Summarisation, formatting, extraction, simple scripts — even across large documents |
| **Sonnet 4.6 (Pro)** | Medium | The default for all complex work. Architecture, coding, agentic planning, multi-document synthesis, tool use |
| **Opus 4.6 (Pro)** | High | Last resort only. Advanced cybersecurity, deep theoretical problems, scenarios where Sonnet has demonstrably failed |

> **Key principle:** Sonnet 4.6 now handles blank-page architecture and complex coding. Opus is not a premium upgrade — it is an emergency escalation. Free tier is not a fallback — it is a genuine first option for standalone tasks.

---

## Key Features

- **Free tier first** — checks whether the task can be done at zero cost before touching a single Pro token
- **Memory Discount** — if your Claude Project stores relevant context (schemas, architecture decisions, stack details), the router routes one tier lower automatically
- **No hallucination** — if Project memory state is unknown, the router says so and routes on raw complexity only. It never guesses.
- **Anti-escalation bias** — built to push *down* tiers, not up. When in doubt, it picks the cheaper option.
- **Chain of thought** — reasoning is output before the final decision, so the model can't lock into the wrong answer prematurely
- **Actionable memory updates** — after every routing decision, the router outputs exact data points to store in Project memory (not vague reminders)
- **Workflow-aware** — knows when switching to free tier would break Pro context continuity and keeps you in Pro Haiku instead

---

## Installation

This is a Claude skill (`.skill` file) for use with the [Claude Skills](https://claude.ai) feature.

### Option 1 — Download the `.skill` file

1. Download [`prompt-router.skill`](./prompt-router.skill) from this repo
2. Open [claude.ai](https://claude.ai)
3. Go to **Settings → Skills → Install Skill**
4. Upload the `.skill` file

### Option 2 — Use the `SKILL.md` directly

If you're building with the Claude API or a custom Claude environment:

1. Copy the contents of [`SKILL.md`](./SKILL.md)
2. Add it to your system prompt or skills configuration

---

## Usage

Once installed, just ask naturally:

```
Which model should I use for this? [paste your prompt]
```

```
Route this for me: [paste your task]
```

```
Should I use Haiku or Sonnet for [task]?
```

The router will respond with a structured **Routing Analysis**:

```
🧭 Routing Analysis

Memory Check:   Project memory covers the WorldRisk schema and CometChat 
                pooling architecture — memory discount applies.

Reasoning:      Without memory this would be Sonnet — multi-system feature 
                with parallel execution. With the architecture stored, the 
                model isn't reasoning from scratch. Discount: Sonnet → Haiku.

Pro Tip:        Keep implementation in Haiku when the pattern is in memory. 
                Escalate to Sonnet for novel decisions only.

Memory Update:  Store: the final parallel execution pattern and contact 
                notification sequence logic in /services/panicProtocol.ts.

Confidence:     High
Final Tier:     Haiku (Pro)  ✦ Memory Discount applied: Sonnet → Haiku
```

---

## The Memory Discount System

One of the most powerful features of this router. If you use **Claude Projects** and maintain a memory file with your stack, schemas, and architecture decisions, the router will:

1. Check whether that stored context covers the current task
2. If yes — apply a **one-tier discount** (Sonnet → Haiku, Haiku stays at Haiku)
3. Output an exact **Memory Update directive** after routing — naming specific data points to store so the *next* prompt costs less too

**What good Project memory looks like:**
```
Stack: React Native Expo SDK 54, Node/Express, Supabase, CometChat
CometChat group pooling: max 4 groups per incident, reuse pattern in /services/cometchat.ts
Auth: Supabase RLS enabled, JWT refresh handled in /hooks/useAuth.ts
```
Short, factual, and reusable — not paragraphs.

> **Important:** The Memory Discount only applies to Pro tiers. The free tier has no access to Claude Projects memory.

---

## Routing Decision Examples

| Prompt | Memory State | Final Tier |
|--------|-------------|------------|
| "What's the difference between REST and GraphQL?" | Standalone | **Free Tier** |
| "Fix the typo in this error message" | Mid-workflow, Pro | **Haiku (Pro)** |
| "Summarise these 40 pages of server logs" | No Project | **Haiku (Pro)** |
| "Build the Emergency Panic Protocol with CometChat pooling" | Full architecture in memory | **Haiku (Pro)** *(discount from Sonnet)* |
| "Design auth architecture: stateless, multi-tenant, GDPR-compliant" | No Project | **Sonnet (Pro)** |
| "Novel zero-day in our cryptographic handshake — no CVE match" | No Project | **Opus (Pro)** |
| "help" | Unknown | **Free Tier** *(clarify first)* |

---

## Design Decisions

**Why reasoning before decision?**
The router outputs its reasoning *before* committing to a tier. If the model picks a tier first, it tends to rationalize that choice rather than evaluate objectively. Chain of thought before the answer dramatically reduces misrouting.

**Why is Opus so restricted?**
Sonnet 4.6 now handles blank-page architecture, complex coding, and multi-agent planning. Reserving Opus for genuine frontier territory (novel cryptographic vulnerabilities, deep theoretical problems) means you almost never need it — and when you do, you'll know.

**Why check free tier before memory?**
Memory discount only applies to Pro tiers. Checking free tier eligibility first prevents wasted evaluation — if the task is standalone, it doesn't matter what's in Project memory.

**Why explicit "Unknown" for memory state?**
If the user doesn't tell the router what's in their Project memory, the router says `Unknown` and routes on raw complexity only. It never hallucinates memory state. This prevents false discounts and misrouting.

---

## Contributing

Issues, improvements, and pull requests are welcome.

If you find a prompt that gets misrouted, open an issue with:
- The prompt
- What the router recommended
- What it should have recommended
- Why (briefly)

---

## License

MIT — use it, fork it, build on it.

---

*Built iteratively with Claude. Tested against real production workflows.*
