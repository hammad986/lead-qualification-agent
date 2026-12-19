# Lead Qualification Agent

A simple AI agent that helps small businesses qualify incoming leads automatically and reply faster.

## The problem
Small businesses lose customers because enquiries from WhatsApp, Instagram, websites and calls are answered late, and owners cannot judge which leads are serious. Manual follow-up is slow and inconsistent, so hot leads go cold.

## How the agent works
1. **Intake** — a lead arrives through a form, chat or call note with name, business type, need, budget, timeline and their message.
2. **Understanding** — the agent extracts the requirement and detects intent signals in the message (urgency words, a concrete problem, a specific service).
3. **Scoring** — the lead is scored out of 100: need clarity (30), budget fit (30), timeline urgency (25) and message intent (15).
4. **Tiering** — score 70+ is a Hot lead (call now), 45–69 is Warm (nurture with examples), below 45 is Cold (send an overview, low effort).
5. **Drafting** — the agent writes a personalised follow-up message matched to the tier.
6. **Human approval** — nothing is sent automatically. The owner reviews the score, reasoning and draft, then approves, edits or rejects.
7. **Memory** — every qualified lead is logged with its score and tier, so follow-ups stay consistent.

```
Lead intake -> Extract need/budget/timeline -> Score (0-100) -> Tier (Hot/Warm/Cold)
     -> Draft follow-up -> Human approval -> Send + log to CRM
```

## Tools and models
This prototype implements the scoring and drafting logic in plain JavaScript so it runs anywhere with no setup. In production I would build it as: a FastAPI backend in Python, an LLM (via API) for message understanding and draft generation with the rule-based score as a guardrail, WhatsApp/Instagram/webhook intake, and a simple CRM sheet or database for the lead log.

## How to run
Open `index.html` in any browser. Fill the sample lead, click **Qualify this lead**, and see the score, tier, reasoning, follow-up draft and lead log. Try a low-budget, no-timeline lead to see the Cold path.

## Author
Muhammed Hammad S — AI/ML & Full-Stack Developer (GenAI, RAG, AI agents; Python/FastAPI; Next.js/TypeScript). GitHub: https://github.com/hammad986 · Portfolio: https://hammad986.me
