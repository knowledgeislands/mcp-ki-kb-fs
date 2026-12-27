---
ki-id: KI-MCP-KBFS-TOOL-005
ki-area: TOOL
title: Changelog index-rebuild warning
ki-project: tools-burndown
ki-priority: low
ki-size: s
ki-assignee: work/ki.tools
ki-status: cancelled
ki-resolution: obsolete
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: null
ki-created-at: 2026-12-03T08:02:00Z
ki-updated-at: 2026-12-27T20:00:08Z
---

# KI-MCP-KBFS-TOOL-005: Changelog index-rebuild warning

## Goal

This repository's `[Unreleased]` changelog entry for the `Streams` change warns, in one line, that an existing search index is refused until `ki kb index` rebuilds it.

## Context

Since the search contract dropped its `Streams` zone, search refuses a mapping written before it until `ki kb index` rebuilds the index. tools-ki's changelog says so; this repository's entry does not yet.

## Boundary

- **In:** one line in the changelog's `Streams` entry saying that an existing search index is refused until `ki kb index` rebuilds it.
- **Out:** the file tools' treatment of `Streams`, the one-time migration that moves `Streams/` content, and the search contract, which already dropped the zone.

## Cancelled

Cancelled on 27 December 2026 with Kris's agreement, in the Knowledge Islands roadmap cut: it is one changelog line, and tools-ki's changelog already says it. It leaves no outstanding change.

## Discussion

Captured as triage for Kris to adopt or cancel.
