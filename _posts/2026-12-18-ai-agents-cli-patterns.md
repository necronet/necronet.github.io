---
layout: post
title: "Have You Seen What Your AI Agents Are Running? 4 CLI Patterns I Picked Up From My Workflow"
lang: en
tags: ai cli software-development docker git codex
excerpt_separator: <!--more-->
---

Most of us treat AI coding agents like a black box: give them a prompt, minimize the terminal, and wait for the diff. Lately, though, I started paying closer attention to the actual shell commands my agents execute while they work—and I realized I was picking up a ton of great CLI habits along the way.

<!--more-->

Whether it's defensive scripting, cleaner Docker commands, or Git internals I hadn't thought to use in years, watching an agent work is basically a live cheat sheet. Here are four commands and flags I recently spotted in my own workflow (using Docker, Kamal, Node, and Codex) that are well worth adding to your toolkit.

---

## 1. Safe Verification in Containers: `--dry-run` (and `-T`)

One pattern I noticed the AI constantly reaching for inside Docker containers is pairing non-interactive execution with a dry run:

```bash
docker compose exec -T app npm run import:inventory -- --dry-run
```

This is a great habit because you are essentially testing whether a script or import will succeed *without* actually mutating data or committing side effects.

**Bonus detail:** Notice the `-T` flag? That disables pseudo-TTY allocation, which makes the command clean and predictable for non-interactive scripts and automation. If you write custom maintenance or import scripts, building a `--dry-run` flag into them pays off immediately—both for you and any agent running them.

---

## 2. Graceful Scripting & Safe Exits: `trap`

If you write deployment or automation scripts, the Bash `trap` command is ridiculously useful:

```bash
trap 'kamal app start --version="$deployed_version"' EXIT
```

`trap` lets you tell your script how to react when it receives a specific system signal—in this case, `EXIT`. Instead of leaving a container stopped or a service in a broken state when something errors out halfway through, `trap` ensures your cleanup or recovery command runs so the program terminates gracefully.

If you want to dive deeper into how signals work in Bash, this [Linux Journal guide on the Bash `trap` command](https://www.linuxjournal.com/content/bash-trap-command) is a great reference.

---

## 3. Fast, Deterministic Installs: `npm ci --offline`

When agents need to install dependencies without wasting time or fighting flaky network requests, this command is a gem:

```bash
npm ci --offline
```

Running `npm ci --offline` forces npm to perform a clean, deterministic installation of your project's dependencies strictly using your local npm cache. It makes zero network requests and fails immediately if any required package is missing—making it ideal for fast local checks, CI pipelines, and containerized workflows.

---

## 4. The Secret Behind Multi-Agent Workflows: `git worktree`

Have you ever used a `/subagents` command or asked a tool to spin up multiple agents to finish a task in parallel? Ever wondered how they orchestrate each other without constantly overwriting the same files?

Under the hood, these tools heavily rely on a Git feature called **`worktree`**.

Instead of running `git clone` into several different folders and checking out separate branches manually, `git worktree` creates multiple working directories connected to the same underlying repository, each pointing to its own branch and commit. It gives you the isolation of separate clones with a fraction of the overhead.

### How I use it (and the `--porcelain` flag)

I personally like using the `/worktree` command in Codex because it lets me work on multiple features in isolation, switch contexts instantly, and test changes quickly. Recently, while looking at the agent's output, I was surprised to see it pass the `--porcelain` flag:

```bash
git worktree list --porcelain
```

Normally, `git worktree list` outputs human-readable columns. Adding `--porcelain` formats the output into clean, predictable key-value blocks that scripts (and AI agents) can easily parse:

```text
worktree /Users/joseayerdis/repos/smart-pozool
HEAD 77a423cadd69c71ad9888d489c6224b718e79de5
branch refs/heads/smart-pozool
```

---

## Wrap-Up

Next time your coding agent starts running commands in the background, resist the urge to look away. Skimming those logs is a surprisingly effective way to discover useful flags, defensive scripting patterns, and Git features you might not have reached for on your own.

What's the coolest or most unexpected command you've caught your AI coding agent running lately?
