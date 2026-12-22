---
title: FAQ
description: Quick answers about TokenSave setup and data.
---

## Where is the index stored?

In the project-local `.tokensave/` directory. Do not commit this generated data; add `.tokensave/` to `.gitignore`.

## Does TokenSave upload my source code?

Indexing and retrieval are local. Optional worldwide token-count telemetry is distinct from repository source; see the [privacy guide](/guides/privacy/).

## How do I refresh the index?

Run `tokensave sync` from the indexed project. See [indexing and freshness](/guides/indexing/) for behavior and options.

## Why does my worktree have no index?

Starting with 8.0.0-rc.5, each linked Git worktree needs its own index. Run `tokensave init` in the worktree. To use the main checkout's index instead, see [Linked worktrees](/guides/configuration/#linked-worktrees).

## Why does my worktree show another branch's symbols?

It is probably using the index of another checkout. This happens in 7.19.1 for a worktree inside its main checkout, and in later versions when the main checkout sets `share_with_worktrees`. Run `tokensave init` in the worktree to give it its own index.

## Where are command errors explained?

Run `tokensave doctor` and consult the [troubleshooting guide](/guides/troubleshooting/).
