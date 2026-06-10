---
name: readme-generator
description: Use when generating, improving, updating, or auditing README.md files for any GitHub project.
---

# README Generator

## Quick Start
Always gather context interactively and analyze the codebase before generating the README.

## Workflows

### 1. Interactive Context Gathering
Ask 4-6 questions (one at a time) to clarify:
- Main purpose and problem solved.
- Key features and primary user flows.
- High-level architecture and components.
- Tech stack and deployment details.
- Required sections, visuals, or constraints.
*Allow the user to skip and use existing files only.*

### 2. Codebase Analysis
Request and analyze:
- Directory tree (`tree -L 4` or similar).
- Dependency manifest (`package.json`, `Cargo.toml`, `go.mod`, etc.).
- Critical configuration and entrypoint files.
Cross-reference all details with the actual code to prevent hallucinated features.

### 3. Generation
Generate the full README or modular sections using the templates and rules in [REFERENCE.md](REFERENCE.md).
