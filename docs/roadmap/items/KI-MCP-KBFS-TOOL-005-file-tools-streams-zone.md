---
ki-id: KI-MCP-KBFS-TOOL-005
ki-area: TOOL
title: Changelog index-rebuild warning
ki-project: tools-burndown
ki-priority: low
ki-size: s
ki-assignee: work/ki.tools
ki-status: triage
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: null
ki-created-at: 2026-12-03T08:02:00Z
ki-updated-at: 2026-12-27T13:32:21Z
---

# KI-MCP-KBFS-TOOL-005: Changelog index-rebuild warning

## Goal

This repository's `[Unreleased]` changelog entry for the `Streams` change warns, in one line, that an existing search index is refused until `ki kb index` rebuilds it.

## Context

Since the search contract dropped its `Streams` zone, search refuses a mapping written before it until `ki kb index` rebuilds the index. tools-ki's changelog says so; this repository's entry does not yet.

## Boundary

- **In:** one line in the changelog's `Streams` entry saying that an existing search index is refused until `ki kb index` rebuilds it.
- **Out:** the file tools' treatment of `Streams`, the one-time migration that moves `Streams/` content, and the search contract, which already dropped the zone.

## Discussion

Captured as triage for Kris to adopt or cancel.
