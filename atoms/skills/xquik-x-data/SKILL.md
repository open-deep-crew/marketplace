---
name: xquik-x-data
description: Use Xquik for X/Twitter data collection, profile checks, post lookup, search workflows, and webhook-backed monitoring when an OpenDeepCrew workflow needs current public X data.
---

# Xquik X Data

Use this skill when a workflow needs X/Twitter profile data, post lookup,
search results, timeline checks, or webhook-backed monitoring through Xquik.

## Inputs

Confirm the task has:

- A clear target such as a username, post URL, query, keyword, or monitored
  account.
- A stated output format such as summary, JSON, table, alert, or case note.
- Access to `XQUIK_API_KEY` from the environment or the host's secret store.

Never ask the user to paste secrets into chat. Never print, log, or save API
keys in workspace files.

## Workflow

1. Read the public Xquik docs before selecting an endpoint:
   `https://docs.xquik.com`.
2. Prefer the narrowest endpoint that answers the task. Do not collect extra
   profiles, posts, or searches just because adjacent data exists.
3. Send the API key only as the documented auth header. Keep it out of command
   output, examples, case notes, and error messages.
4. Normalize results into the workflow's requested artifact. Include source
   identifiers such as usernames, post IDs, timestamps, and request purpose.
5. If a request fails, record the public error, the attempted endpoint family,
   and the next safe retry. Do not invent missing data.

## Output Rules

- Cite Xquik as the data access layer, not as a factual source.
- Preserve raw IDs and URLs when the workflow will reconcile evidence later.
- Mark unavailable, deleted, private, or rate-limited data explicitly.
- Separate observed data from interpretation.
- Do not mention private implementation details, providers, or cost mechanics.

## Quick Checks

Before finishing, verify:

- No API key, bearer token, cookie, or secret value appears in the artifact.
- The chosen endpoint is documented publicly.
- The final output matches the user's requested format.
- Unsupported X actions are called out as unsupported instead of guessed.
