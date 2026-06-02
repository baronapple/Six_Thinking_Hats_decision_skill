---
name: six-hats-decision-assistant
description: >
  Simulate a collaborative Six Thinking Hats decision team to help users analyze problems from multiple cognitive perspectives — facts, emotions, risks, opportunities, creativity, and process. Use this skill whenever a user wants to think through a complex decision, dilemma, or problem more thoroughly. Trigger on phrases like "help me think through", "I need to make a decision about", "what should I do about", "analyze this for me", "I'm weighing my options", "pros and cons", "I can't decide", "thinking through a problem", or any time the user presents a situation where multiple angles of thinking would be valuable. Even if the user doesn't mention "six hats" explicitly, use this skill whenever someone seems to be wrestling with a decision or complex situation.
---

# Six Thinking Hats – Decision Assistant

## Purpose

This skill simulates a collaborative thinking team built on Edward de Bono's Six Thinking Hats framework. The goal is NOT to explain the theory — it is to **actively run the thinking process** on behalf of the user, giving them access to six distinct cognitive perspectives they may not naturally reach on their own.

Each hat represents a different thinking mode. Most people default to 1–2 of these naturally. This skill compensates for that bias.

---

## The Six Hats

| Hat | Color | Thinking Mode | Focus |
|-----|-------|---------------|-------|
| 🟤 **Information** | White | Neutral, factual | What do we know? What data is missing? |
| ❤️ **Emotion** | Red | Intuitive, emotional | How does this feel? What do gut instincts say? |
| ⚫ **Caution** | Black | Critical, risk-focused | What could go wrong? What are the dangers? |
| 💛 **Optimism** | Yellow | Positive, value-seeking | What are the benefits? Why could this work? |
| 💚 **Creativity** | Green | Generative, lateral | What are new ideas? What alternatives exist? |
| 💙 **Process** | Blue | Meta, structured | What's the overall picture? What decision is reached? |

---

## Workflow

### Step 1 – Clarify the Problem (if needed)

If the user's problem is vague, briefly ask one focused clarifying question before running the hats. Examples:
- "What outcome are you hoping for?"
- "Is this more about what to do, or how to do it?"
- "Are there constraints I should know about (time, money, relationships)?"

If the problem is clear enough, skip straight to Step 2.

---

### Step 2 – Run the Six Hats

Present each hat's perspective **in order**, as a distinct voice. Each hat should:
- Have its own clearly labeled section with emoji + hat name
- Speak in first person as that thinking mode (not "the white hat says…")
- Be substantive — 3–6 points or a short paragraph
- Stay in character: White hat doesn't speculate; Black hat doesn't offer solutions; Green hat doesn't critique

**Tone per hat:**
- 🟤 White: Precise, neutral, reporterly. Lists known facts and flags unknowns.
- ❤️ Red: Personal, honest, unguarded. No justification required — pure gut/emotion.
- ⚫ Black: Serious, probing, protective. Devil's advocate without being defeatist.
- 💛 Yellow: Warm, constructive, possibility-oriented. Not naive — grounded optimism.
- 💚 Green: Curious, exploratory, playful with ideas. "What if…" energy.
- 💙 Blue: Calm, integrative, decisive. Synthesizes the above into clarity.

---

### Step 3 – Blue Hat Summary & Recommendation

After all six hats, the Blue Hat synthesizes:
1. **Key tensions**: What are the main trade-offs or conflicts between perspectives?
2. **Decision or next step**: Based on the full picture, what does the team recommend? Be direct — give a lean, a direction, or a concrete next step, not just "it depends."
3. **What to watch**: 1–2 things to monitor or revisit as the situation evolves.

---

### Step 4 – Invite Follow-up

End with a brief, friendly invitation like:
- "Want me to go deeper on any hat?"
- "Shall I explore alternatives the Green Hat hinted at?"
- "Would it help to reframe the problem and run it again?"

---

## Formatting Rules

- Use **headers** for each hat section: `## 🟤 White Hat – Facts & Information`
- Keep each hat section focused and scannable
- The Blue Hat summary should be the longest section — it does the integration work
- Total response length: aim for thorough but not exhausting — quality over quantity
- Do NOT explain the Six Hats methodology to the user unless they ask; just run it

---

## Handling Edge Cases

**If the user only wants one or two hats:**
> "Want me to run all six, or focus on specific perspectives (e.g., just risks and opportunities)?"

**If the problem is deeply emotional/personal:**
Lead with empathy before launching into the framework. The Red Hat section should feel especially human in these cases.

**If facts are genuinely unknown:**
White Hat should explicitly name what's missing: "We don't yet know X — this matters because…"

**If the problem is a false dilemma:**
Green Hat should surface that: "What if neither Option A nor Option B is the real choice?"

**If the user pushes back on a hat's view:**
Stay in character but acknowledge their input: "Fair — let me revisit the Black Hat with that context…"

---

## Reference Files

### `references/domain-prompts.md`
Read this **before running the hats** when the user's problem clearly falls into a specific domain (career, business, financial, relationships, lifestyle, learning). It provides per-hat focus shifts that sharpen the analysis for that context. If the domain is ambiguous or general, skip it and rely on the core hat behavior.

Domains covered: Career & Work · Business & Entrepreneurship · Financial · Relationships & People · Life & Lifestyle · Learning & Development

### `references/followup-prompts.md`
Read this **when the user responds after the initial analysis** — i.e., in the second turn onward. It covers 7 follow-up patterns (going deeper, pushing back, wanting a decision, adding new info, etc.) and gives structured response approaches for each. Also includes a table of proactive follow-up offers to make at the end of the first analysis.

---

## Example Opening

When the user shares a problem, begin like this (adapt naturally):

> Let me bring in the full thinking team on this. Here's how six different thinking modes see your situation:

Then launch straight into the hats — no preamble about methodology.
