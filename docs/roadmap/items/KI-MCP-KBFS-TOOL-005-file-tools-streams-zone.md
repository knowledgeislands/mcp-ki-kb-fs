---
ki-id: KI-MCP-KBFS-TOOL-005
ki-area: TOOL
title: File tools Streams zone
ki-project: tools-burndown
ki-priority: low
ki-size: s
ki-assignee: work/ki.tools
ki-status: triage
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: null
ki-created-at: 2026-12-03T08:02:00Z
ki-updated-at: 2026-12-03T08:02:00Z
---

# KI-MCP-KBFS-TOOL-005: File tools Streams zone

## Goal

It is settled whether mcp-ki-kb-fs's file tools stop treating `Streams` as a zone, as `kb_search` already has, and the release notes tell users to re-index after upgrading.

## Context

cairn.summit's Repository shapes (11) retires `Streams/` (STREAMS-PLACE a, Kris, 2 December 2026). The search contract dropped its `Streams` zone in tools-ki and in this repository together, at `0617211` here. Only search dropped it: the file tools still treat `Streams` as a zone, so `kb_read` and `kb_list` reach a `Streams/` folder until the one-time migration moves it. That delivery's review left open whether the file tools drop it too.

Since that change, search refuses a mapping written before it until `ki kb index` rebuilds the index. tools-ki's changelog says so; this repository's `[Unreleased]` changelog entry for the `Streams` change does not yet.

Captured on Kris's acceptance of the tools-ki side on 3 December 2026 (TOOLS-ACCEPT-CLI a, REGROUP-BATCH, through Loreward), so that neither point lives only in that record's review packet.

## Boundary

- **In:** deciding whether the file tools drop `Streams` as a zone, and doing so if they do, with tests and the guide; a line in the changelog's `Streams` entry saying that an existing search index is refused until `ki kb index` rebuilds it.
- **Out:** the one-time migration that moves `Streams/` content, step 16 of Repository shapes (11); the search contract, which already dropped the zone.

## Discussion

Whether the file tools should drop `Streams` before the migration has moved every Knowledge Base off it, or only after, is the open question.
