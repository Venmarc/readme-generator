# readme-generator

A reusable skill to guide agents in gathering context, analyzing codebase, and generating professional, accurate `README.md` files with Mermaid diagrams. Designed for the Gemini/Superpowers agent CLI.

## Features
- **Interactive Context Gathering**: Forces the agent to interview you to extract the precise scope, target audience, and architecture.
- **Accurate Codebase Analysis**: Prevents hallucination by cross-referencing your directory structure, package manifests, and main configuration files.
- **Mermaid Diagram Integration**: Automatically generates flowchart/sequence diagram structures directly mapping the physical codebase components.
- **Dope Output Styling**: Rich Shields.io badges, structured sections, installation guide, configuration variables explanation, and more.

## Installation

Add the following configuration block to your local skill registry file (typically at `~/.agents/skill-lock.json` or equivalent) under the `"skills"` object:

```json
    "readme-generator": {
      "source": "Venmarc/readme-generator",
      "sourceType": "github",
      "sourceUrl": "https://github.com/Venmarc/readme-generator.git",
      "skillPath": "SKILL.md",
      "installedAt": "2026-06-10T10:00:00.000Z",
      "updatedAt": "2026-06-10T10:00:00.000Z"
    }
```

Once added, your agent will automatically detect and trigger the skill on terms like:
- "create readme"
- "generate readme"
- "improve project documentation"
- "audit and document"

## License
Apache License 2.0
