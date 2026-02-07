# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an n8n workflow automation project for **Axki** focused on discovery call handling. n8n is a workflow automation platform — this repo manages the workflow definitions, configurations, and related code for automating discovery call processes.

## Repository Structure

- **Main branch**: `main` (primary integration branch)
- **Feature branches**: `feat/logic`, `feat/testing`, `feat/ui` — organized by concern area

## Branch Strategy

- `feat/logic` — workflow logic and automation rules
- `feat/testing` — test workflows and validation
- `feat/ui` — UI-related configurations and customizations

## n8n Workflow Development

n8n workflows are typically JSON files exported from the n8n editor. When working with workflow files:
- Workflow JSON files define nodes, connections, and credentials references
- Avoid hardcoding credentials or API keys — use n8n credential stores or environment variables
- Node configurations should reference environment-specific settings via expressions where appropriate
