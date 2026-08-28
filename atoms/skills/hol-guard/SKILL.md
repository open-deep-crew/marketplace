---
name: hol-guard
description: Install and run HOL Guard as a local safety boundary for supported AI coding harnesses before mutation-bearing work.
---

# HOL Guard

Use HOL Guard when a local AI coding harness is about to perform mutation-bearing work and the harness is supported by Guard. Keep the harness, provider, sandbox, confirmation, and authorization controls authoritative; HOL Guard adds a local protection layer rather than replacing them.

## Setup and verification

1. Check whether `hol-guard` is available. If installation is needed, ask before changing the machine, then prefer an isolated CLI install:

   ```bash
   pipx install hol-guard
   ```

2. Discover the local harnesses Guard actually supports on this machine:

   ```bash
   hol-guard detect --json
   ```

   Use only a harness identifier returned by Guard. Do not claim protection for an unrecognized harness.

3. Initialize Guard with its guided setup when needed:

   ```bash
   hol-guard init
   ```

   For a manual setup path, use `hol-guard bootstrap` and then install Guard in front of the detected harness, for example:

   ```bash
   hol-guard install codex
   ```

4. Verify the harness before relying on it for protected work:

   ```bash
   hol-guard run codex --dry-run
   hol-guard doctor codex
   hol-guard status
   ```

   Replace `codex` with the detected supported harness identifier.

## Protected execution

Launch the supported harness through Guard:

```bash
hol-guard run codex
```

Do not fall back to an unprotected launch when Guard reports a deny, queued review, unhealthy state, malformed state, or runtime error. If review is required, use Guard's approval flow instead:

```bash
hol-guard approvals
hol-guard diff codex
```

After a decision, use Guard-owned evidence rather than inventing approval state:

```bash
hol-guard receipts
hol-guard status
hol-guard events
```

## Important boundaries

- `hol-guard command test '<command>'` and `hol-guard command explain '<command>'` inspect command coverage; they do not execute the command and are not enforcement by themselves.
- HOL Guard protects only runtimes and surfaces it reports as supported. This skill does not claim that OpenDeepCrew, arbitrary MCP servers, remote providers, or unrelated processes are automatically intercepted.
- Guard Cloud is optional. Local protection does not require a cloud account.
- Never bypass the underlying harness or provider's own permissions, sandboxing, confirmations, or policy controls.

Project documentation: https://github.com/hashgraph-online/hol-guard/blob/release/3.0/docs/guard/get-started.md
