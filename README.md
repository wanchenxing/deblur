# deblur

English | [中文](README.zh-CN.md)

**Humans think in adjectives. Agents execute verbs.**

Your agent is already guessing what you mean. `deblur` is a lightweight skill for coding agents (and beyond) that puts those guesses in plain language before it builds—so you spend 10 seconds checking text instead of 10 minutes undoing the wrong result.

## Why deblur

You usually know when something feels off, even when you don't have the domain vocabulary to specify the fix. Whenever you hand a vague request to an AI agent, it has to guess—and existing tools handle that guess in one of two ways:

- **Silent rewriters** guess in the dark, expanding your prompt or jumping straight into edits without showing what they assumed. You only spot a misunderstanding after the work is done.
- **Questionnaires** refuse to guess, handing back checklists or multiple-choice tradeoffs that push domain decisions onto users who may not have the background to judge them.

`deblur` takes a third path: **it guesses for you, out loud.** It reads your workspace first, tests both your hunch and its own assumptions against the real material, and shows you what it plans to change in plain language alongside a short verb list—before a single file is touched.

## Four principles

1. **Verbs need objects.** Read the files, code, draft, or prior context first—never guess in a vacuum.
2. **Show guesses in plain outcomes.** Explain what you will see, read, or feel after the change—not code symbols or fancier adjectives—and surface hidden conflicts upfront.
3. **Test the hunch, don't blindly obey it.** Feeling that something is off is a real signal, but the cause or fix you suspect is still a guess. If the workspace points elsewhere, `deblur` says so plainly instead of nodding along.
4. **Guess first; ask only what the workspace can't answer.** Domain calls belong to the AI—no technical option menus. Pause to ask only when a missing external fact would turn a guess into a coin flip.

## What it looks like

### 1. Coding: making guesses visible + catching a hidden conflict

> **You:** `/deblur make the battle screen feel more like a game`

`deblur` reads your battle code and assets first, then replies:

> Your turn loop already works, so the missing *"game feel"* here is **hit feedback**, not deeper mechanics. I translated this into visual feedback on each attack—tell me if you actually wanted deeper turn strategy instead.
>
> One catch in the current build: enemy turns resolve in one batch and HP drops all at once at the end. For step-by-step playback, I assumed HP should drop on each individual hit.
>
> ```markdown
> Goal: Give every attack immediate visual feedback instead of silent HP updates.
>
> Actions:
> 1. In `BattleScene.tsx`, trigger a 150ms white flash and 4px horizontal shake on the hit target callback (hit feedback).
> 2. Spawn floating damage numbers above the target that fade out over 500ms; scale crits to 1.3x in red.
> 3. Play enemy actions sequentially with a 400ms interval and deduct HP at each hit trigger.
>
> Verify:
> - Run a battle and confirm flash, shake, and damage numbers fire together on hit.
> - Confirm enemy turns play step by step and HP drops per hit, not in a single batch.
> ```
>
> Does this match what you meant? Run it now, or keep the prompt for another session?

### 2. Beyond coding: testing the user's diagnosis when context lives outside the files

> **You:** `/deblur this proposal title feels too long and pretentious`

`deblur` reads the draft, sees that *"pretentious"* likely depends on your relationship with the reader rather than word count, and asks:

> Who is reading this, and how far along are your conversations with them?

> **You:** We already talked twice—a formal proposal title feels awkward.

> Then length isn't the real issue—the formal first-pitch phrasing is. Dropping the project-proposal framing lets the title pick up right where you left off:
> - Before: *Enterprise AI Operations Platform Construction Concept & Phase-1 Information Checklist*
> - After: *Information Checklist & Platform Concept*
>
> *(followed by a short, verifiable edit block)*

## Install

`deblur` is a single [`SKILL.md`](SKILL.md) in the Agent Skills format. Clone this repository into your agent's skills folder.

**Claude Code**

```bash
git clone https://github.com/wanchenxing/deblur.git ~/.claude/skills/deblur
```

**Codex**

```bash
git clone https://github.com/wanchenxing/deblur.git ~/.agents/skills/deblur
```

Other agents that support Agent Skills can load the same folder from their own skills directory. To update, run `git pull` inside the cloned folder.

## Usage

Type `/deblur` (in Codex, `$deblur`) followed by your request, or run it alone to work on your previous message. The skill is manual-only, so it never interrupts a request you didn't ask it to check.

## License

[MIT](LICENSE)
