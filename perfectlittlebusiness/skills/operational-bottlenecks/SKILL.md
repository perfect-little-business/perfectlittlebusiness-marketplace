---
name: operational-bottlenecks
description: >-
  Run the Operational Bottlenecks planning step: how the business really runs week to week (where the owner's time goes, the work that repeats, who and what does it, and where money and impact get stuck). Saves it to the user's plan in Perfect Little Business HQ (the How your business runs card), where Your Agentic Plan builds their AI team from it, and to brain/operations.md. Use when the user says "operational bottlenecks", "where does my time go", "what should I hand off", "map how my business runs", "what's slowing my business down", or "get ready for my AI team".
---

# Operational Bottlenecks

Runs the **Operational Bottlenecks** step from Perfect Little Business HQ, then, once the user says yes, saves it to HQ exactly as if they'd done it in the HQ app: the step is marked finished, the How your business runs card on their business plan fills itself, and a copy goes to `brain/operations.md` in this project. Your Agentic Plan in HQ builds their AI team from this step. The step's instructions live in HQ and are fetched fresh every time. Never copy them into this file.

## How it runs

### 1. Fetch the step
Call `get_stage_prompt` from the Perfect Little Business connection with `stage_key: "operational_bottlenecks"`. What comes back is everything HQ wraps around this step: today's date, the user's profile, every step they've already finished, the shared rules, the step's own instructions, and how to finish and save it.
- **The tool isn't available:** the user hasn't signed in to their Perfect Little Business connection yet. Tell them how, for where they're working, then stop:
  - Claude desktop app or claude.ai: Customize, then Connectors, then Perfect Little Business, then Connect.
  - Claude Code: type `/mcp`, choose `plugin:perfectlittlebusiness:perfectlittlebusiness`, then Authenticate.
  - Codex: in a terminal, run `codex mcp login perfectlittlebusiness`.
  Signing in opens HQ's sign-in page in their browser. They use the email of their HQ account.
- **It says the workspace isn't an active client yet:** relay that warmly and stop.

### 2. Add what's only on this computer
Read these files if they exist: `brain/business-today.md`, `brain/offer-architecture.md`, `brain/goals-and-vision.md`, `brain/sales-path.md`, `brain/marketing-plan.md`, `brain/people.md`, `brain/operations.md`, and `CLAUDE.md`. HQ's text already holds everything the user has finished in HQ, so use these only for what it doesn't have yet. Never ask the user for anything either one already holds.

### 3. Run the step
Operate exactly as the returned instructions say. Open with the opening message, word for word. One question at a time. Don't add, skip, reorder or summarize away anything they specify. This step goes deep on purpose: ask its follow-up questions, and never shorten it to save time. When the final document is ready, show it to the user as a clean document. The completion protocol's output markers are for the HQ app's screen: leave them out here.

### 4. Ask, then save
When the final document is finished, ask one plain question before saving anything: "Shall I save this to your plan in Perfect Little Business HQ? I'll keep a copy in `brain/operations.md` too." Wait for a yes. If they want changes, make them, show the result and ask again.

On a yes:
1. **HQ.** Call `save_step` with `stage_key: "operational_bottlenecks"`, `document`: the complete final document, exactly as the user agreed to it, and `made_by: "operational-bottlenecks"`.
2. **Local copy.** Write the same document to `brain/operations.md` (create `brain/` if needed), replacing what was there.
3. **Tell the user** what HQ said (its reply is written for them), plus one line that a copy is in `brain/operations.md`.

If they'd rather not save it to HQ, offer to keep just the local copy. If HQ refuses the save or it fails, tell them plainly what it said, keep the local copy, and don't retry in a loop.

## How to talk about it
Call it "your plan in Perfect Little Business HQ" or "HQ", and "your Perfect Little Business connection". Never use technical names for the connection.

## Scope
Run only this step. This is the last planning step. Their AI team is designed in HQ, on Your Agentic Plan, from what this step saves: tell them that once it's saved, and don't design a team here. The planning steps, in order: business-today, avatar-profile, offer-architect, conviction-map, what-makes-you-different, brand-style-guide, your-story, goals-and-vision, sales-path, marketing-plan, operational-bottlenecks. For anything else, point the user to the right one and come back.
