---
layout: post
title: "Remote Controlling a Mistral Vibe Session on My Server From Android"
categories: development
tags: herdr, Mistral Vibe, Android, SSH, remote development, LLM agents, terminal, mobile
---

I like agentic coding from my phone, but [remote agents in Le Chat](/development/2026/05/05/mistral-llm-agent-works-as-github-copilot-replacement.html) only cover part of it: the session lives on Mistral's servers and I only get what the chat UI exposes. What I actually wanted was a Mistral Vibe session running on my own server, that I can check on and drive from my Android phone wherever I am. That is now working with [herdr](https://github.com/herdrdev/herdr).

## The pieces

- **herdr core** - "the runtime your coding agents live on". One Rust binary, tmux-style. It keeps terminals running in a background server when I close the client or lose my SSH connection, and after a server restart it restores the saved layout. It doesn't wrap or replace Vibe; it owns its terminal.
- **[Herdr Mobile](https://play.google.com/store/apps/details?id=dev.herdr.mobile)** - the free Android app. It connects over SSH straight to my server and projects the Sessions, Spaces, Tabs and Agents of the remote herdr session onto the phone. Not a terminal with a skin on it - an interface rebuilt for a small screen. No account, and the terminals never pass through anyone else's servers.
- **[vibe-herdr](https://github.com/TheElysium/vibe-herdr)** - a Vibe plugin that makes the session report its state to herdr. Without it herdr sees the pane as a plain terminal; with it every pane is marked working, blocked or idle.

## Setup on the server

```
curl -fsSL https://herdr.dev/install.sh | sh
herdr    # start it where the work lives
vibe     # inside a herdr pane
```

Then the plugin:

```
git clone https://github.com/TheElysium/vibe-herdr "${VIBE_HOME:-$HOME/.vibe}/plugins/vibe-herdr"
```

Restart Vibe, then ask the agent to run the bundled setup skill (`vibe-herdr:setup`). It is idempotent - re-run it any time to repair or refresh. It installs the Herdr program entry so panes running Vibe show the Mistral logo instead of the generic robot, and it wires up the hooks that report state.

On the phone, install Herdr Mobile from the Play Store and point it at the server over SSH. The app probes the remote environment first and, once you confirm, walks you through installing anything missing.

## What it's like day to day

1. Start a Vibe session on the server inside herdr and kick off a task - usually "fix issue #NNN" with the GitHub link pasted in.
2. Walk away. The session keeps running whether my laptop is open or not.
3. Check the phone. Every agent pane is marked working, blocked or idle, so I never hunt for the stuck one.
4. When Vibe stops and needs an answer, herdr says so. I open the real terminal and answer: type, paste a screenshot or talk.

The blocked state is the part I couldn't get reliably before. Vibe knows when a tool call is waiting for approval; screen-scraping a terminal doesn't. The plugin reports it properly, so what I see on my phone is the agent's actual question, not a guess. Approving a tool call from the sofa works.

Subagents show up too, nested under their parent in the agents list and mirroring their state - handy when Vibe delegates a review or a search and I want to see the helper doing its thing.

## Worth knowing

- The plugin's hooks load at session start, so restart any running Vibe session after installing it.
- An unanswered blocked pane is not the same as an idle one - check the prompt before sending more input. Idle status is not authorization.
- Tailscale works fine for the SSH hop, so no ports need opening to the internet.
- If I ever stop using it, uninstall is just deleting the plugin folder.

The old issue-to-PR flow still applies on top: create the GitHub issue, point Vibe at it, review the PR from the phone. The difference is that now the agent runs on my machine, with my config, and I can reach the whole session - not just the chat.
