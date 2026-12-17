# project-decision-log

Keeps the decisions a team makes while it works: what was decided, why, who owns it, and which options were
turned down.

## When to use it

Use it for planning and design conversations, between people or between people and an assistant, where the
value later is knowing what was settled and why.

It is not a meeting summary. It ignores status updates and ideas that went nowhere.

## What it keeps

- Decisions, each with its reason and its owner.
- Options that were turned down, with the reason.
- A decision that replaces an earlier one.
- Agreed deadlines.
- Open questions and who is expected to answer them.

## What it leaves out

Passwords, access keys, tokens and connection strings, even when pasted into the conversation. Remarks about a
person's performance, health or private life.

## Settings

Memories are extracted every 30 messages or 12,000 tokens, or after 15 minutes of silence. Before each
extraction the engine reads the 10 most recent stored memories, so that a decision which replaces an earlier one
is recorded as a replacement.
