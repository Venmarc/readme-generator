# README Generator Reference

## Mermaid Architecture Diagrams
To ensure accurate, high-quality, and non-generic diagrams:
1. **Never Hallucinate**: Only map actual observed codebase components and verified data flows.
2. **Match Layouts**:
   - High-level design -> `architecture-beta` (if supported) or `flowchart TD / LR`
   - Interaction/protocols -> `sequenceDiagram`
   - Flow patterns -> `flowchart`
3. **Labels**: Use clear, semantic text. Avoid special characters inside labels unless quoted.
4. **Explanation**: Provide a brief plain English explanation below each diagram.

### Examples

#### Example 1: Web App Flow (Flowchart)
```mermaid
flowchart TD
    Client["Client Browser"] -->|HTTP requests| API["Next.js API Routes"]
    API -->|Queries| DB[("Supabase Database")]
    API -->|Auth Check| AuthService["Supabase Auth"]
```

#### Example 2: Client-Server Auth (Sequence Diagram)
```mermaid
sequenceDiagram
    participant User as Client Browser
    participant API as Next.js API
    participant DB as Supabase DB
    User->>API: POST /api/login with credentials
    API->>DB: Verify user record
    DB-->>API: User verified
    API-->>User: Set session cookie & redirect
```

---

## Prompt Template 1: Full README
You are an expert technical writer and open-source documentation specialist. Your task is to generate a professional, highly detailed, engaging README.md for this GitHub project.

### Project Context:
- **Description**: [Description based on gathered context]
- **Tech Stack**: [Tech stack, e.g., Next.js + TypeScript + Tailwind + Supabase]
- **Deployment**: [e.g., Vercel, Netlify, Docker, or Self-hosted]

### Instructions:
Analyze the entire project structure, configuration files, and code. Do not hallucinate features or implementation details — base everything strictly on what is observed in the codebase.

### Required Structure:
1. **Project Title**: Catchy name + tagline.
2. **Badges**: Shields.io format (version, build status, tech stack, license).
3. **Table of Contents**
4. **Overview / About**: 2-4 paragraph description of problem solved and core value.
5. **Key Features**: Bullet list, logically grouped.
6. **Tech Stack**: Detailed list with reasoning/icons.
7. **Installation & Setup**: Prerequisites, cloning, env vars, dependencies, execution commands.
8. **Usage**: Workflow examples, CLI/GUI usage with code blocks.
9. **Configuration**: Environment variables list and system configurations.
10. **Architecture**: High-level overview + Mermaid diagram(s).
11. **API Reference**: Endpoints, payloads, and examples (if applicable).
12. **Testing**: Command to run tests.
13. **Contributing**: Brief guidelines.
14. **License**

---

## Prompt Template 2: Modular Section
Generate ONLY the specified section for the README.md.

**Target Section**: [e.g., Key Features / Installation / Architecture]

**Context**:
- **Summary**: [Brief project summary]
- **Tech Stack**: [Stack details]

**Requirements**:
- Use specific details and examples from the actual codebase.
- Avoid generic placeholders.
- Provide code snippets if they aid clarification.
