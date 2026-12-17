# Memory strategy templates

A memory strategy template is an extraction prompt and a few settings for a custom memory strategy: what to
remember from a conversation, what to leave out, and when to extract.

## Layout

```
templates/<name>/<version>/
  template.yaml    the manifest: who maintains it, what it is for, the settings
  prompt.md        the extraction prompt, used as written
  README.md        what the template is for and when to use it
  tests/*.yaml     example conversations with memories that must and must not appear
```

`<name>` is lowercase words joined by hyphens. `<version>` is three numbers, `1.0.0`.

## Rules

1. A published version directory never changes. To fix or improve a template, add a new version directory.
2. A template holds text and settings only. It cannot name a model, a URL or a tool.
3. The prompt says what to remember and what to leave out. It does not describe an output format.
4. `data_handling` says what personal data the template is written to keep and to leave out.
5. Every template has at least one test with a memory that must appear and one with a memory that must not.
6. Each version directory stands alone: no file in it refers to anything outside it.

## Adding a template

Copy an existing version directory, rename it, and edit the four parts. Open a pull request with one template
version in it.

## Manifest

```yaml
spec_version: 1
name: support-case-notes          # same as the directory name
summary: One sentence that says what the template keeps.
owner: your-github-handle
license: Apache-2.0
tags: [customer-support]
data_handling: What it is written to keep, and what it is written to leave out.
strategy:                          # optional; a setting left out uses the engine's default
  extract_every_n_messages: 20     # 1 to 1000
  extract_every_n_tokens: 8000     # 1 to 80000
  idle_timeout_seconds: 300        # 1 to 86400
  extraction_seed_top_k: 5         # 0 to 20
  extraction_seed_recent_n: 0      # 0 to 20
  consolidation_enabled: true
```

## Test file

```yaml
description: What the conversation shows.
messages:
  - role: user
    content: ...
  - role: assistant
    content: ...
expect:                  # for each item, one memory must contain every phrase
  - contains: [refund, "48213"]
reject:                  # for each item, no memory may contain every phrase
  - contains: ["5678 9010"]
```

Phrases are compared without regard to upper and lower case.
