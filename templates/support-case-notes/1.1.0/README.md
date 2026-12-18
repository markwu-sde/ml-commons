# support-case-notes

Keeps what a support agent needs in order to continue a case: the problem, what was tried, the outcome, and
what was promised to the customer.

## When to use it

Use it for customer support conversations, with a person or an automated agent, where the same customer may
come back about the same case.

It is not written for sales conversations or for general chat. It ignores small talk on purpose.

## What it keeps

- The problem, the product, and the identifiers of the case and the order.
- Each thing that was tried and how it went.
- The outcome, or what an open case is waiting for.
- Promises made to the customer, with who made them and by when.
- The person or team the case was escalated or transferred to.
- Lasting contact preferences.

## What it leaves out

Payment card numbers, bank details, passwords, one-time codes, security answers, street addresses and dates of
birth, even when the customer typed them into the conversation.

## Settings

Memories are extracted every 20 messages, or after 10 minutes of silence, because customers often step away
to look up an order number or try a fix. Before each extraction the engine reads
the 5 stored memories closest to the conversation, so that a returning case is recognised. A new fact about a
case replaces the old one instead of sitting beside it.
