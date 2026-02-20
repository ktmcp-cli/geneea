# AGENT.md — Geneea NLP CLI for AI Agents

This document explains how to use the Geneea NLP CLI as an AI agent.

## Overview

The `geneea` CLI provides command-line access to the Geneea NLP API.

## Prerequisites

```bash
geneea config set --api-key <key>
```

## All Commands

### Config

```bash
geneea config set --api-key <key>
geneea config set --base-url <url>
geneea config show
```

### Info

```bash
geneea info              # Get API information
geneea info --json       # JSON output
```

### Resources

```bash
geneea list              # List all resources
geneea list --json       # JSON output
geneea get <id>          # Get specific resource
geneea get <id> --json
```

## Tips for Agents

1. Always use `--json` when parsing results programmatically
2. Check configuration with `geneea config show` before making API calls
3. Use `geneea list --json` to get structured data for parsing
4. The API requires an API key - ensure it's configured before use
