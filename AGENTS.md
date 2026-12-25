# Agent Instructions

Guidance for AI agents and humans working in this repo. Claude Code reads it through CLAUDE.md.

**Reuse before you write:** the first section of the [kit's AGENTS.md](https://github.com/stufftr-org/kit/blob/main/AGENTS.md) holds here too, for code, manifests and text. Read it before you write anything: search first, use what is there, and ask the user before you write something new. What the kit can't do yet is an issue in the kit, not code here.

## Where things go

- **Issues are the plan.** Every feature, fix, open decision and piece of work is a GitHub issue.
- **Issue #1 is the build order.** Music-only issues stay in saintego/zinespore (build order saintego/zinespore#37).
- The concept and research notes are in saintego/zinespore IDEAS.md for now.

## Rules

- sporestr is generic. It never imports from ZineSpore or any other spore; spores depend on it.
- A spore is configuration: theme, tone, sources, enabled features. If a spore needs its own code, that code lives in the spore's repo.
- Generic data and web components go to nostr-post. Before opening a nostr-post issue, search for duplicates and show the draft to the user first.
- Each spore sets its own public tone; sporestr copy stays neutral.
- Private and opt-in by default: lists and chat. Third-party data is cached locally; only our own content and IDs or links go to Nostr.
- Check facts before writing them down (NIPs, API terms, browser support). Mark anything unchecked.
- Keep commit messages short and in the imperative.
