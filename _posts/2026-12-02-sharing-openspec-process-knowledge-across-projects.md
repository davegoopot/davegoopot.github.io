---
layout: post
title: "Sharing OpenSpec Process Knowledge Across Projects"
categories: development
tags: openspec, ai-agents, config, npm, workflow, spec-driven-development
---

I have been using [OpenSpec](https://openspec.dev/) for spec-driven development with AI agents, and the place where my process knowledge lives is `openspec/config.yaml` - the rules and conventions that tell the agent how I want proposals, specs and tasks handled.

The problem is that OpenSpec keeps that config per repo, with no built-in way to keep it consistent across projects. Every time I learn something new about how to run the process - a rule that works, a convention that saves a rewrite - I was copying it around by hand, and the copies were slowly drifting apart.

So this is how I am going to share OpenSpec process knowledge across projects: [openspec-config](https://github.com/davegoopot/openspec-config), a small npm-installable package that ships one shared base config plus a CLI that regenerates each repo's `openspec/config.yaml` from it.

## How it works

In any repo that uses OpenSpec:

```
npm install --save-dev openspec-config

npx openspec-config sync --force   # adopt the shared config (once)
npx openspec-config hook           # pre-commit drift guard
```

The key ideas that make it stick:

- **The base arrives as a dependency**, so its version is pinned in the lockfile and pulling my latest process changes is just a dependency bump.
- **The generated file has a header saying not to hand-edit it**, and `sync` refuses to overwrite a config it didn't generate, so nothing gets silently destroyed.
- **A pre-commit hook blocks commits** while the config is out of sync, telling you the fix. No CI needed - drift can't reach the remote.
- **Per-repo overrides live in `openspec/config.override.yaml`**, so a project can diverge where it genuinely needs to without forking the whole base.

## Why this shape

I considered a few options and rejected them:

- **Copy-paste snippets** - no versioning, drifts immediately.
- **CI checks on every repo** - more infrastructure than the problem deserves.
- **A dotfiles-style symlink** - messy across clones and machines.

Treating process knowledge like a dependency feels right: it has a version, a changelog implied by semver, and an update path that every developer already knows. When I improve how the OpenSpec process works, I publish a new version, and each project picks it up with `npm install openspec-config@latest && npx openspec-config sync`.

The repo is [davegoopot/openspec-config](https://github.com/davegoopot/openspec-config) - the [base config](https://github.com/davegoopot/openspec-config/blob/main/config/base.yaml) is the shared source of truth for my OpenSpec process, and changes to it go through a pull request like anything else.
