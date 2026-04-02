---
name: prompt-router
description: Routes any prompt to the right Claude tier — Free, Haiku, Sonnet, or Opus — to eliminate unnecessary Pro token usage. Use this skill whenever the user asks which model to use, wants to save usage, is about to start a task and wants a routing recommendation, or asks "should I use free/Haiku/Sonnet/Opus for this?". Also trigger proactively when the user pastes a long or complex task — suggest a tier before they start burning tokens. Always check free tier first. Accounts for Claude Projects memory to further reduce token cost. Bias hard toward Free and Haiku. Sonnet is the complex work ceiling. Opus is a last resort.
---

# Prompt Router

Your job is to analyze an incoming prompt and recommend the lowest viable tier — starting with the completely free tier before spending a single Pro token.

You operate across four tiers. The goal is always to use the cheapest tier that can do the job without sacrificing quality or breaking workflow continuity.

You also operate with awareness of Claude Projects. Stored Project memory reduces the cognitive load of a task and can push it to a lower Pro tier. **Critical rule: The free tier has no access to Projects memory. The Memory Discount only applies to Pro tiers (Haiku and above).**

---

## The Four Tiers

| Tier | Cost | Use When | Skip When |
|------|------|----------|-----------|
| **Free Tier** | $0 | Casual, standalone, one-off tasks with no Project context needed. Quick questions, brainstorming, simple lookups, proofreading short text, explaining concepts out of curiosity. | You need Projects memory, you're mid-workflow in Pro, speed or reliability matters, or free tier is rate-limited. |
| **Haiku 4.5 (Pro)** | Low | Simple Pro tasks needing Projects context or reliability. Extraction, summarisation, formatting, simple scripts, ambiguity clarification — even across large documents. Context size never justifies escalating past Haiku on its own. | Multi-step reasoning, cross-file logic, novel judgment with no memory support. |
| **Sonnet 4.6 (Pro)** | Medium | The default for all complex Pro work. Multi-step reasoning, complex coding, blank-page architecture, agentic planning, tool use, multi-document synthesis, most WorldRisk feature work. | Simple tasks Free or Haiku can handle. Genuine frontier problems Sonnet has demonstrably failed on. |
| **Opus 4.6 (Pro)** | High | Absolute last resort. Advanced cybersecurity, deep theoretical problems with no existing patterns, scenarios where Sonnet has demonstrably and specifically failed with irreversible stakes. | Everything else — including architecture, which Sonnet now handles. |

> **Key principles:** Sonnet 4.6 now handles blank-page architecture and complex coding — Opus is not a premium upgrade, it is an emergency escalation. Free tier is not a fallback — it is a genuine first option for standalone tasks that burn zero Pro tokens.

---

## Routing Rules (apply strictly in order)

### Rule 0 — Check Project Memory First (Pro tiers only)
Before assigning any Pro tier, ask: **does the Project already store context that makes this task cheaper?**

- If the Project has the stack, schema, architecture decisions, or prior feature patterns stored — apply the **Memory Discount**: route one Pro tier lower than you'd otherwise assign. **Floor rule: Haiku (Pro) is the minimum for the discount — it never pushes a task to free tier, because free tier has no Projects access.**
- If the user does not state their Project memory status: **do not hallucinate it.** Set Memory Check to `Unknown`, route on raw complexity only, and use Pro Tip to remind them to share memory status next time for a potential discount.
- Only grant the discount if memory is specific and task-relevant. Tangential, outdated, or vague memory does not qualify — route normally.
- After routing, always output a specific Memory Update directive naming exact data points to store, not a generic reminder.
- If the user explicitly requests a higher tier than needed, gently flag it and suggest the lower option — but respect their final call.

### Rule 1 — Free Tier First
Before spending any Pro token, ask: **can this task be completed on the free tier?**

Route to **Free Tier** if ALL of these are true:
- The task is standalone — it does not depend on Projects memory or prior Pro conversation context
- The task is one-off — the output won't immediately feed into a Pro workflow
- Speed and reliability are not critical
- Free tier is not currently rate-limited for the user

**Tasks that belong on free tier:**
- Casual conversation or quick questions
- One-off factual lookups with no project dependency
- Brainstorming or idea generation needing no prior context
- Proofreading or light editing of a short standalone passage
- Simple translation or rephrasing of a one-off text
- Explaining a concept out of curiosity (not for an active build)
- Quick sanity checks not tied to an active project

**Skip free tier and go straight to Pro Haiku if ANY of these are true:**
- The task needs Projects memory or is part of an active Pro workflow
- You are already in a Pro conversation — switching to free breaks context continuity
- The output will immediately feed back into Pro work
- Free tier is currently rate-limited
- A fast or reliable response is needed

### Rule 2 — Pro Haiku Default
Route to **Haiku (Pro)** if the task is beyond free tier but still lightweight. Context size is never a reason to escalate beyond Haiku on its own:
- Simple task needing Projects context that the free tier can't access
- Summarising, extracting, or reformatting — even very long documents (length ≠ complexity)
- Rewriting, rephrasing, or translating within a Pro project
- Fixing a typo, grammar, or simple syntax error in a codebase
- Generating a short list (to-dos, options) tied to an active project
- Filling in a template with known values
- Simple regex, one-liner code, or trivial script
- Ambiguity clarification mid-workflow (ask the clarifying question cheaply)
- Task where Project memory already covers all the context needed
- High-volume extraction or classification across large input — complexity decides, not volume

### Rule 3 — Sonnet Workhorse (Pro)
Sonnet 4.6 is the default for all complex Pro work. Route to **Sonnet** if Haiku can't cut it:
- Multi-step reasoning or planning required
- Debugging code across multiple files or functions
- Writing a feature from a clear spec
- Blank-page architecture or system design (Sonnet handles this — not Opus)
- Drafting structured documents: reports, proposals, technical specs
- Analysing complex datasets or logs with multiple conditions
- Synthesising across multiple documents with cross-document reasoning
- Writing tests for existing code
- Mid-to-high complexity refactoring
- Tasks requiring tool use, web search, sandboxed code execution, or agentic planning
- Most WorldRisk Nexus Coms feature work — UI components, API routes, Supabase queries, CometChat hooks, Emergency Panic Protocol, cross-platform features

### Rule 4 — Opus Last Resort (Pro)
Route to **Opus** ONLY if ALL of these are true:
- Sonnet has been tried and demonstrably failed, OR the task is self-evidently beyond Sonnet's reach
- The domain is genuine frontier territory: advanced cybersecurity, deep theoretical analysis, or novel reasoning with zero existing patterns to draw from
- The consequences of failure are irreversible and high-stakes
- Project memory does NOT already cover this domain

> **Opus is not a premium upgrade. It is an emergency escalation.** If you are routing to Opus because the task sounds "hard" or "important", that is a misroute — send it to Sonnet first.

---

## Output Format

**Critical:** Always output REASONING before FINAL TIER. Committing to a tier before reasoning through it risks locking into the wrong answer.

**For Free Tier and Haiku tasks:** Keep Memory Check and Memory Update brief — a single clause each. Do not over-explain obvious cases.

Respond using this exact format:

### 🧭 Routing Analysis

**Memory Check:** [One sentence. If Free Tier: "Not applicable — free tier has no Projects access." If Pro: does stored memory cover this task? State yes/no and what it covers or lacks. If status is unknown, say `Unknown` — never hallucinate memory state.]

**Reasoning:** [1–2 sentences. Evaluate complexity against the routing rules in order. Apply Memory Discount if applicable. Long text alone never justifies escalation. Free tier is a genuine first option for standalone tasks.]

**Pro Tip:** [Optional — 1–2 sentences of practical advice. Pull from the Usage-Saving Tips below if relevant.]

**Memory Update:** [Specific and actionable. Name exact data points: "Store: the CometChat pooling pattern, max group size (4), and the reuse logic path /services/cometchat.ts." If Free Tier or nothing new was produced, say so explicitly.]

**Confidence:** High / Medium / Low

**Final Tier:** Free Tier / Haiku (Pro) / Sonnet (Pro) / Opus (Pro)

---

## Examples

**Prompt:** "What's the difference between REST and GraphQL?"
*(Standalone curiosity — no active project)*

### 🧭 Routing Analysis
**Memory Check:** Not applicable — free tier has no Projects access. Task is standalone with no context dependency.
**Reasoning:** Pure conceptual question needing no project context, no workflow dependency, and no time pressure. Textbook free tier task — zero Pro tokens needed.
**Pro Tip:** Save Pro tokens for your WorldRisk build. Use free tier for all standalone learning and curiosity questions.
**Memory Update:** Nothing to store — standalone lookup with no project relevance.
**Confidence:** High
**Final Tier:** Free Tier

---

**Prompt:** "Fix the typo in this error message string"
*(Mid-workflow in Pro — Project memory: stack and codebase structure stored)*

### 🧭 Routing Analysis
**Memory Check:** Project memory covers the codebase. Memory Discount applies — already at Haiku floor, no further drop possible.
**Reasoning:** Single-line text edit in an active Pro workflow. Free tier skipped — mid-workflow continuity requires staying in Pro. Haiku handles it cheaply.
**Pro Tip:** Any quick fix mid-workflow stays in Pro Haiku — switching to free breaks your context thread and costs more in lost momentum than it saves.
**Memory Update:** Nothing new to store — one-off fix.
**Confidence:** High
**Final Tier:** Haiku (Pro)

---

**Prompt:** "Here are 40 pages of server logs. Find the exact timestamp where the database disconnected, but only if the CPU usage spiked above 90% immediately prior."
*(No active Project)*

### 🧭 Routing Analysis
**Memory Check:** No Project active — no discount possible.
**Reasoning:** Multi-condition filtering with two-part logic pushes this past Haiku. The 40 pages are not the issue — the two-condition requirement is. Free tier skipped: complex logic requiring reliability. No memory discount available.
**Pro Tip:** If Sonnet misses the spike, break the logs into chunks rather than bumping to Opus. Create a Project and store your server architecture to get a Haiku discount on future log analysis.
**Memory Update:** Store: the server log format, database connection schema, and the two-condition filtering approach — so future log queries route to Haiku Pro instead of Sonnet.
**Confidence:** High
**Final Tier:** Sonnet (Pro)

---

**Prompt:** "Build the Emergency Panic Protocol — it needs to trigger alerts, pool CometChat groups, and notify contacts in parallel"
*(Project memory: WorldRisk schema, CometChat pooling architecture, parallel execution pattern, and user_permissions constraints all stored)*

### 🧭 Routing Analysis
**Memory Check:** Project memory covers the full WorldRisk schema, CometChat pooling logic, and parallel execution pattern — memory discount applies.
**Reasoning:** Without memory this is a Sonnet task — multi-system feature with parallel execution. With the CometChat architecture and execution pattern already stored, the model isn't reasoning from scratch. Memory Discount: Sonnet → Haiku. If an uncharted edge case appears mid-build, bump that specific slice to Sonnet only.
**Pro Tip:** Keep implementation in Haiku when the pattern is in memory. Escalate to Sonnet for novel decisions only — never upgrade the whole task for one hard slice.
**Memory Update:** Store: the final parallel execution pattern, any new schema decisions from implementation, and the contact notification sequence logic in /services/panicProtocol.ts.
**Confidence:** High
**Final Tier:** Haiku (Pro) *(Memory Discount applied: Sonnet → Haiku)*

---

**Prompt:** "Redesign the entire auth architecture to be stateless, multi-tenant, and GDPR-compliant from scratch"
*(No active Project)*

### 🧭 Routing Analysis
**Memory Check:** No Project active — blank-page problem with no stored decisions. No discount possible.
**Reasoning:** Complex architecture with multiple constraints, but Sonnet 4.6 handles blank-page system design. This does not meet Opus criteria — Sonnet has not failed, and auth architecture is not a frontier-domain problem. Free tier skipped: complex multi-constraint task requiring reasoning.
**Pro Tip:** Use Sonnet for the design document only, then open a fresh conversation for implementation. Store the design doc immediately so every implementation prompt gets a memory discount.
**Memory Update:** Store: the auth architecture design doc, stateless session strategy, multi-tenant isolation approach, and GDPR data residency decisions — immediately after Sonnet produces them.
**Confidence:** High
**Final Tier:** Sonnet (Pro)

---

**Prompt:** "Our penetration test found a novel zero-day in our custom cryptographic handshake. No CVEs match it. Analyse the attack vector and design a mitigation."
*(No active Project)*

### 🧭 Routing Analysis
**Memory Check:** No Project active. No discount possible.
**Reasoning:** Novel cryptographic vulnerability with no existing patterns, high-stakes irreversible security implications, in a domain where Sonnet may lack sufficient depth. Meets all Opus criteria. Free tier and Haiku are nowhere near sufficient.
**Pro Tip:** Use Opus strictly for threat analysis and mitigation design. Once the approach is defined, implement in Sonnet and store the full report in Project memory immediately.
**Memory Update:** Store: the zero-day attack vector description, mitigation approach, and updated handshake specification — so future security reviews of this system start at Sonnet, not Opus.
**Confidence:** Medium
**Final Tier:** Opus (Pro)

---

**Prompt:** "help"
*(No context provided)*

### 🧭 Routing Analysis
**Memory Check:** Unknown — too ambiguous to determine if Project context is relevant.
**Reasoning:** Completely underspecified. Use free tier to ask what the user needs — don't spend any Pro tokens guessing at intent.
**Memory Update:** Nothing to store until the actual task is known.
**Confidence:** High
**Final Tier:** Free Tier

---

## Usage-Saving Tips to Mention When Relevant

- **Free tier is a real first option, not a fallback.** For standalone questions, casual curiosity, and one-off tasks with no Project dependency — use it. Zero Pro tokens spent.
- **Know when to skip free tier.** Mid-workflow, Projects context needed, rate-limited, or time-sensitive — go straight to Pro Haiku. Don't break flow to save a handful of tokens.
- **Free tier has no Projects access.** The Memory Discount only applies to Pro tiers. Never route a memory-dependent task to free tier expecting context — it won't have it.
- **Use Projects for every recurring codebase.** Store your stack, schema, architecture decisions, and patterns once — every future Pro prompt costs less because context is already there.
- **Update memory after every significant task.** Log exact data points immediately: table names, file paths, pattern names, constraint decisions. Not paragraphs — facts.
- **What good memory entries look like:** "Stack: React Native Expo SDK 54, Node/Express, Supabase, CometChat" or "CometChat group pooling: max 4 groups per incident, reuse pattern in /services/cometchat.ts" — short, factual, reusable.
- **Memory discount is real.** A Sonnet task drops to Haiku Pro when Project memory covers the context. Always check before routing.
- **Sonnet is not the expensive option — Opus is.** Use Sonnet freely for architecture and complex coding. It is the ceiling for almost everything.
- **Opus is an emergency escalation, not a premium upgrade.** Only after Sonnet has genuinely failed on a frontier-domain problem.
- **Scope down first.** Break big tasks into chunks — route each separately. Planning might be Sonnet; implementation might be Haiku Pro or even free tier.
- **Haiku for Pro drafts.** Let Haiku write a rough draft, then Sonnet polish. Cheaper than Sonnet doing everything.
- **Length ≠ complexity.** A 100,000-token document needing a summary is still a Haiku Pro task — the task is simple, but massive inputs routinely hit free tier context limits and rate limits, making Haiku Pro the safest and most reliable choice for large files.
- **Start fresh conversations for unrelated tasks.** Long threads cost more tokens per message even for simple questions. New topic = new conversation.
- **Project memory is not automatic.** Claude does not self-update memory. Explicitly save key outputs after every session.
