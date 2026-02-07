# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an n8n workflow automation project for **Axki** focused on discovery call handling. n8n is a workflow automation platform — this repo manages the workflow definitions, configurations, and related code for automating discovery call processes.

## Workspace Layout (Git Worktrees)

This repo uses **git worktrees** to allow parallel development across branches. Each branch has its own directory on disk:

```
n8n_discovery_call/
├── main/          ← master branch (you are here) — primary integration branch
├── lane-logic/    ← feat/logic branch — workflow logic and automation rules
├── lane-testing/  ← feat/testing branch — test workflows and validation
└── lane-ui/       ← feat/ui branch — UI-related configurations and customizations
```

All worktrees share a single `.git` object store in `main/.git/`. When working on a feature, navigate to the corresponding `lane-*` directory rather than switching branches.

## n8n Workflow Development

n8n workflows are JSON files exported from the n8n editor. When working with workflow files:
- Workflow JSON files define nodes, connections, and credentials references
- Avoid hardcoding credentials or API keys — use n8n credential stores or environment variables
- Node configurations should reference environment-specific settings via expressions where appropriate
