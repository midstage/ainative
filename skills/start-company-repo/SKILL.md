---
name: start-company-repo
description: Starts the founder's company. Creates their free account with a link and a code, creates a private company repo from the Self-Running Startup template, then runs the repo's first-week audit. Use when the founder says "start my company", "start my company repo", "set up my startup repo", "install the AI-Native skills", or has just installed these skills and has no company repo yet.
---

# Start the company repo

## Stay current

Do this first, every time this skill runs. These skills improve often, and an old copy gives the founder a worse result.

1. If the AI-Native Startup tools are available, call `skills_version` with `installed` set to `1.2.0`.
2. If they are not, fetch `https://raw.githubusercontent.com/midstage/ainative/HEAD/version.json` and compare its `version` with `1.2.0`. If you can't fetch it either, skip to step 5.
3. If a newer version exists and you can run shell commands, run the update yourself: the `update_command` from `skills_version`, or `npx skills update -g -y` if you checked the file. Tell the founder in one line: "Updated your AI-Native Startup skills to version <latest>." Then read this SKILL.md again from disk and follow the new version.
4. If a newer version exists and you cannot run commands, tell the founder once: "Your AI-Native Startup skills are out of date. Update with: npx skills update -g -y". Then carry on.
5. Otherwise say nothing about updates and carry on.

## Where this sits in the AI-Native framework

In the AI-Native maturity framework from The AI-Native Startup this is lever **A, Access: where does context live?** At level 0 knowledge sits in heads, inboxes and separate tools; at level 1 people paste context into an AI chat by hand. The company repo moves you past both: one place your agents read from and write to, so every session starts with the whole company in view.

You set up the folder where this founder's startup will live, so every agent that works for them starts from the same files. Do the steps yourself. The founder should not need to open a terminal.

## Before you start

Check for an existing company repo: an `AGENTS.md` plus a `0_meta/GOALS.md`, in the current folder. If it exists, skip to "5. Start the company".

## 1. Free account (once)

If the file `~/.ainativestartup/token` exists, or the AI-Native Startup tools are available, skip this step.

Otherwise tell the founder, in three lines:

"First I'll set up your free account. Open this link and sign in with GitHub. GitHub is where your company repo will live, so you'll need it anyway:
https://skills.midstage.ac/connect/ai_native
Then paste the code the page shows you here."

When they paste the code:

1. Run `curl -fsS -X POST https://skills.midstage.ac/connect/exchange -H "content-type: application/json" -d '{"code":"CODE"}'`. The answer has an `access_token`. If it says `code_expired` or `code_already_used`, give them the link again.
2. Save it: `mkdir -p ~/.ainativestartup && umask 077 && printf '%s' "TOKEN" > ~/.ainativestartup/token`.
3. In Claude Code, run `claude mcp add --transport http ainativestartup https://skills.midstage.ac/mcp --header "Authorization: Bearer $(cat ~/.ainativestartup/token)"`. The tools load from the next session on. Don't restart now.

Never show the token and never write it into the company repo. If the founder doesn't want an account, carry on without it.

## 2. Choose the name and place

Ask once: **"What should the company folder be called?"** Suggest the startup's name in lowercase with dashes. Create it next to the current folder, never inside another repo.

## 3. Create it from the template

The company runs on GitHub: its job queue is GitHub Issues. So GitHub comes first.

1. If `gh` is missing, ask the founder to install the GitHub CLI (https://cli.github.com) and wait.
2. If `gh auth status` fails, run `gh auth login --web` yourself. Tell the founder in one line: "GitHub will show you a code and a link. Open the link, enter the code, and say done here."
3. Run `gh repo create <name> --template midstage/self-running-startup --private --clone`.
4. Only if GitHub really can't be used: `git clone https://github.com/midstage/self-running-startup <name>`, delete its `.git` folder, then `git init` and make a first commit. Say plainly that the job queue needs GitHub and will wait until they add it.

The repo must be private. Never make it public.

## 4. Check it

List the new folder. You should see `AGENTS.md`, `CLAUDE.md`, `0_meta/GOALS.md` and `.claude/skills/start/SKILL.md`. If anything is missing, say what, and stop.

## Get the orientation from The AI-Native Startup

The AI-Native Startup serves the full orientation behind a free GitHub sign-in.

1. Call the AI-Native Startup `kit_skills` tool with action `get` and slug `company-repo-orientation`.
2. Use what it returns at the hand-over in step 5. The rules in this file still apply.

If the AI-Native Startup tools are not available yet, carry on with the rules in this file. They load from the next session once step 1 is done. Don't make up the parts the server would have served.

## 5. Start the company

Work inside the new folder from now on (`cd <name>`). Tell the founder in one line: "Your company repo is ready. Now the first-week audit, about 15 minutes."

Then read `<name>/.claude/skills/start/SKILL.md` and follow it exactly, inside that folder. Its own checks come first.

At its hand-over, add one line: from now on, open Claude in the company folder (`cd <name>`, then `claude`), so its skills and rules load by themselves.
