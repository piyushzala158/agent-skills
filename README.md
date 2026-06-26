# Agent Skills

A source-controlled collection of reusable engineering skills for AI coding agents.

The goal of this repository is to turn repeatable engineering judgment into small,
focused skill folders that agents can load when they are building, refactoring,
reviewing, testing, or debugging code.

## Supported Agents

- Codex
- Cursor
- VS Code Agent
- Claude Code

## How Skills Work

Each skill folder contains a required `SKILL.md` file and optional supporting
documents such as examples, checklists, patterns, anti-patterns, and references.

`SKILL.md` should stay concise and instructional. Detailed examples and source
notes should live in supporting Markdown files so the skill remains easy to load
and maintain.

## Folder Structure

```text
agent-skills/
├── react-best-practices/
├── nextjs-best-practices/
├── typescript-style-guide/
├── express-best-practices/
├── code-comments/
├── clean-code/
├── frontend-architecture/
├── performance/
├── accessibility/
├── testing/
├── debugging/
├── security/
├── code-review/
├── git-commits/
├── ui-components/
├── tailwind-css/
├── forms/
├── tables/
├── charts/
├── animations/
├── seo/
└── api-design/
```

## Installation

### Codex

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/piyushzala/agent-skills.git ~/.codex/skills
```

### Cursor

Clone the repository locally and point Cursor rules or agent instructions at the
specific skill folder needed for the project.

### VS Code Agent

Clone the repository locally and reference the relevant skill folder from your
agent instructions or workspace documentation.

### Claude Code

Clone the repository locally and reference the relevant skill folder in your
Claude Code project instructions.

## Quality Standard

Every completed skill should:

- Use trusted sources such as official documentation, specifications, maintainers,
  and respected production engineering references.
- Explain why each recommendation exists.
- Include good and bad examples where useful.
- Provide a practical completion checklist.
- Document anti-patterns and decision rules.
- Avoid duplicating another skill.

## Roadmap

- Phase 1: Create the repository structure.
- Phase 2: Research each skill from trusted sources.
- Phase 3: Normalize every `SKILL.md` around the shared template.
- Phase 4: Split detailed guidance into supporting documents.
- Phase 5: Add realistic good and bad examples.
- Phase 6: Add practical checklists.
- Phase 7: Expand specialized skills without creating one giant frontend skill.
- Phase 8: Keep installation and contribution docs current.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
