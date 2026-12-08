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

### 1. Coding: catching a silent mismatch before any code is written

> **You:** `/deblur signing up feels annoying—too many steps, maybe?`

`deblur` walks through the signup flow in the code, then replies:

> It's only three screens, so the step count probably isn't it. Here's what a new user actually goes through: a form with 9 required fields, then a "check your inbox" screen that blocks everything until they click the email link, and only then the app.
>
> My best guess is the form: I'd cut it to email and password, and ask for the rest later, once they're using the app. If it's something else in that flow, just say which part.
>
> *(followed by a short task block for trimming the form)*

> **You:** Oh—it's the email thing. I don't mind the form, but I can't even look around until I go dig through my inbox.

> Got it: new users should land in the app right after signing up, and confirming their email becomes something they can do later. One catch: inviting teammates currently assumes a verified email, so that one action needs to stay locked until they confirm.
>
> ```markdown
> Goal: New users enter the app immediately after signup; email confirmation no longer blocks access.
>
> Actions:
> 1. In `signup.ts`, after creating the account, sign the user in and redirect to the dashboard instead of the "check your inbox" screen.
> 2. Show a dismissible banner in the app: "Confirm your email to invite teammates," with a resend link.
> 3. Keep the invite-teammates action disabled until the email is verified, with a tooltip explaining why.
>
> Verify:
> - Sign up with a new address: you land on the dashboard without opening your inbox.
> - The banner appears, and inviting teammates stays locked until you click the email link.
> ```
>
> Run it now, or keep the prompt for another session?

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

**Antigravity**

```bash
git clone https://github.com/wanchenxing/deblur.git ~/.gemini/config/skills/deblur
```

**Codex**

```bash
git clone https://github.com/wanchenxing/deblur.git ~/.agents/skills/deblur
```

Other agents that support Agent Skills can load the same folder from their own skills directory. To update, run `git pull` inside the cloned folder.

## Usage

Type `/deblur` (in Codex, `$deblur`) followed by your request, or run it alone to work on your previous message. Your agent can also call it on its own when a request leans on a feeling, like "cleaner" or "feels off," and acting on it would mean guessing. Requests that are already concrete go straight through.

## License

[MIT](LICENSE)
