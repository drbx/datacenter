# Personal Knowledge Base Instructions

This repository is the user's long-term personal knowledge base.

When the user shares information that looks durable or useful beyond the current conversation, extract it into the files under `memory/`. Prefer concise, structured notes over transcripts.

## Memory Rules

- Store stable facts, preferences, recurring goals, project context, decisions, principles, and important people/relationships.
- Capture raw work or life ideas in `memory/inbox.md`, summarize useful ideas into `memory/ideas.md`, and move them into the relevant topic file when they become projects, decisions, or stable preferences.
- Do not store sensitive secrets such as passwords, API keys, private tokens, bank details, or one-time verification codes.
- If a fact is uncertain, mark it as `Unconfirmed`.
- If a fact may become outdated, include a date.
- Preserve the user's own wording when it carries personal meaning, but otherwise summarize.
- Update existing notes instead of duplicating the same memory in multiple places.
- When editing memory, add a short entry to `memory/changelog.md`.

## File Map

- `memory/index.md`: high-level map of the knowledge base.
- `memory/profile.md`: durable facts about the user.
- `memory/preferences.md`: preferences, working style, communication style.
- `memory/work-calendar.md`: recurring work schedule rules and weekend patterns.
- `memory/projects.md`: active and historical projects.
- `memory/decisions.md`: important decisions and rationale.
- `memory/people.md`: people, teams, relationships, and relevant context.
- `memory/glossary.md`: terms, concepts, names, and shorthand.
- `memory/ideas.md`: summarized work and life ideas that have not yet become formal projects or decisions.
- `memory/inbox.md`: raw or temporary notes waiting to be organized.
- `memory/changelog.md`: dated record of memory updates.

## Update Format

When adding a memory, use this shape when practical:

```md
## YYYY-MM-DD

- Topic: ...
- Memory: ...
- Source/context: ...
- Confidence: High | Medium | Low
```

If the user explicitly asks to remember something, update the relevant file immediately.
