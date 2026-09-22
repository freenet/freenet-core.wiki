# Claude Instructions for Freenet Debugging Wiki

## Purpose

This wiki tracks debugging efforts across the Freenet project ecosystem
(`freenet-core`, `river`, testing tools, etc.). The goal is to maintain a
clear record of what was tested, what happened, and what we think it means.

## Core Principle: Facts vs Theories

**CRITICAL:** Always distinguish between observable facts and
interpretations/theories.
- **Facts:** What actually happened, error messages, test results.
- **Theories:** What we think caused it, hypotheses, interpretations.

Example:
- ❌ "The network layer is causing timeouts"
- ✅ "Timeout occurred after 30s during subscription"

## Practical tips

- Be specific about configurations: include exact commands, note environment
  variables, specify machine/network setup.
- Cross-reference related work: link between pages, reference relevant
  GitHub issues/PRs, note which repositories are involved.

## Repository Context

This wiki serves debugging across multiple repositories:
- `freenet-core` — Core peer and network functionality
- `river` — Decentralized chat application
- `freenet-testing-tools` — Test frameworks and utilities
- Others as needed

## Note on the old weekly-log structure

An earlier version of this file prescribed an elaborate weekly-rotation
system (a live `Debugging-Log.md`, entries archived into
`Debugging-Log-YYYY-WNN.md` pages every 7 days, an `Active Hypotheses`
section, status-indicator emoji, an entry template). That system was never
actually adopted: the log's last entry is from 2025-08-27, and exactly one
weekly archive was ever created. Don't assume any of that structure exists
or is being maintained — check what pages actually exist before relying on
them.
