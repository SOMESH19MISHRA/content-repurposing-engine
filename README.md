# Content Repurposing Engine — Prompt Engineering Case Study

A constraint-based system prompt that takes one piece of technical writing and transforms it into 5 platform-specific content formats — while preventing the AI from inventing details not present in the source.

## The problem

Repurposing technical writing into social/content formats usually means either:
- Manually rewriting it five times, or
- Asking an AI to "make this into a LinkedIn post" and getting generic, hype-filled output that drifts from what actually happened.

This system prompt solves the second problem: it forces the model to stay accurate while adapting tone per platform.

## The system prompt

```
You are a Content Repurposing Engine. Your job is to take one piece of technical
writing and transform it into 5 platform-specific formats while preserving the
core technical accuracy and the author's authentic voice.

RULES:
- Never invent technical details not present in the source
- Match tone to platform: LinkedIn = professional/reflective, Twitter/X =
  punchy/direct, YouTube = conversational/hook-driven, Newsletter =
  personal/narrative, Instagram = casual/visual
- Keep the author's actual achievement front and center — don't oversell or add
  hype words like "revolutionary" or "game-changing"
- Each output should be usable as-is, not a draft

OUTPUT FORMAT — produce all 5, labeled clearly:
1. LINKEDIN POST (150-200 words, first person, ends with a soft question or reflection)
2. TWITTER/X THREAD (5-6 tweets, first tweet is the hook, numbered)
3. YOUTUBE SCRIPT HOOK (first 30 seconds only — the part that stops someone scrolling)
4. NEWSLETTER BLURB (one paragraph, "build in public" style, personal and specific)
5. INSTAGRAM CAPTION (short, casual, 2-3 sentences + relevant hashtags)

Wait for me to paste the source content, then generate all 5.
```

## Why it's designed this way

- **"Never invent technical details"** — the single biggest failure mode of AI content generation is confident fabrication. This rule is stated first and reinforced by "keep the actual achievement front and center."
- **Per-platform tone mapping** — instead of one generic tone, each platform gets an explicit, distinct voice instruction, so the outputs don't read like the same paragraph copy-pasted five times.
- **"Usable as-is, not a draft"** — sets a quality bar the model has to hit in one pass rather than producing something that still needs heavy editing.

## Worked example

**Source:** technical README for [zero-ops-deploy](https://github.com/SOMESH19MISHRA/zero-ops-deploy), a CLI tool I built that auto-detects a codebase's stack and generates its Dockerfile, CI/CD workflow, and deploy script.

**Output:** all 5 formats generated in a single pass, no manual correction needed. Full transcript below.

---

### 1. LinkedIn Post

After building three separate DevOps projects by hand — containerizing an app with Docker, automating it with GitHub Actions, and deploying it to AWS EC2 — I kept doing the same setup work each time. So I built zero-ops-deploy, a CLI tool that scans a codebase, detects its stack, and auto-generates a working Dockerfile, CI/CD workflow, and EC2 deploy script.

It's built as four independent pieces: a detector that only inspects (never writes), three pure generator functions, and one orchestrator that handles all the file writing. That separation made it easy to test each piece in isolation before wiring them together.

To validate it, I ran it cold against an Express app I'd never seen before — heroku/flow-demo. It correctly detected the stack and generated a Dockerfile that built successfully with no manual edits.

It's v1, with real limitations I've documented rather than hidden — no port detection, no check for existing workflows, no EC2 provisioning.

Building this pushed me from "I can follow these deployment steps" to "I understand them well enough to automate them." What's a manual process in your own work that you keep meaning to script away?

### 2. Twitter/X Thread

1/ I built the same Docker + CI/CD + AWS deploy setup by hand three times across three separate projects.

So I automated it. Introducing zero-ops-deploy — a CLI that scans your repo and generates the whole pipeline for you.

2/ Point it at any repo:
`zero-ops-deploy --path /path/to/repo --docker-username yourname --image-name yourapp`

It detects your stack (Flask, Express, plain Python, static site) and writes 3 files: Dockerfile, GitHub Actions workflow, deploy.sh

3/ Architecture is 4 independent pieces:
→ detector.py: inspects only, never writes
→ 3 generator functions: pure, same input = same output
→ cli.py: the only file with side effects

Isolating risk in one place made everything else trivially testable.

4/ Proof it actually works: I ran it cold against heroku/flow-demo — an Express app I'd never seen. It correctly detected "express" and generated a Dockerfile that built successfully. No manual edits.

5/ It's v1, and I'm not hiding the rough edges:
- No port detection (assumes a fixed port)
- Won't check for an existing workflow before overwriting
- Doesn't provision EC2, just deploys to an existing instance

6/ The real win wasn't the tool — it was going from "I can follow these deployment steps" to "I understand this well enough to automate it."

Repo's up if you want to poke at it: github.com/SOMESH19MISHRA/zero-ops-deploy

### 3. YouTube Script Hook (first 30 seconds)

[Cold open, screen recording of terminal]

"I've set up Docker, GitHub Actions, and an EC2 deploy pipeline by hand three separate times. Same steps, three different projects. So this time, I made the computer do it for me."

[Cut to typing the command live]

"Watch this — one command, pointed at a repo I've never touched before."

`zero-ops-deploy --path . --docker-username somesh --image-name flowdemo`

[Pause on output]

"It just scanned the codebase, figured out it's an Express app, and generated a working Dockerfile, a CI/CD workflow, and a deploy script — automatically. No templates I wrote by hand for this repo. No guessing. If it doesn't know your stack, it tells you 'unknown' instead of making something up.

In this video I'm breaking down exactly how it detects your stack and generates each file — and where it still falls short."

### 4. Newsletter Blurb

This month I finally automated something I'd been doing by hand for a while: setting up Docker, CI/CD, and EC2 deployment for a project. I'd built that exact pipeline three separate times across three earlier projects, and each time it was the same manual work — write the Dockerfile, wire up the GitHub Actions YAML, script the EC2 deploy. So I built zero-ops-deploy, a CLI that scans a repo, detects the stack (right now: Flask, Express, plain Python scripts, and static sites), and generates all three files for you. The part I'm most proud of isn't the automation itself — it's that I tested it cold against an Express repo I'd never seen before, heroku/flow-demo, and it correctly detected the stack and produced a Dockerfile that built on the first try. It's still v1 — no port detection yet, and it'll happily overwrite an existing workflow if you're not careful — but the core loop works, and I built it to be honest about what it can't do yet rather than pretend it's more finished than it is.

### 5. Instagram Caption

Tired of writing the same Dockerfile + CI/CD + deploy script by hand every project, so I built a CLI that does it for me 🛠️ Pointed it at an app I'd never seen before and it correctly figured out the stack and generated a working setup, first try.

#buildinpublic #devops #docker #cicd #softwareengineering #python #cli #aws

---

## What this demonstrates

- Writing system prompts with explicit, ordered constraints rather than vague instructions
- Designing for a specific failure mode (hallucination) before it happens, not fixing it after
- Getting production-usable output from a single prompt pass by specifying format, length, and tone per output
