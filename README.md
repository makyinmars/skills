# Skills

Small agent skills for clearer technical work.

## Available Skills

### plain-please

Explains a new topic or rewrites the previous response in very simple
technical English. It uses short sentences, explains necessary terms, and
does not assume prior knowledge.

When a visual explanation helps, it uses a small Mermaid diagram to show
architecture, ownership, dependencies, data flow, runtime flow, or a proposed
change.

This skill follows ASD-STE100 principles where practical. It does not claim
formal ASD-STE100 compliance.

## Install

List the skills in this repository:

```sh
npx skills add makyinmars/skills --list
```

Install `plain-please`:

```sh
npx skills add makyinmars/skills --skill plain-please
```

Install it globally for OpenCode:

```sh
npx skills add makyinmars/skills --skill plain-please -g -a opencode
```

## Use

Invoke the skill after a response is difficult to understand:

```text
@plain-please
```

You can also ask it to explain something directly:

```text
@plain-please Explain dependency injection.
```

Or give it a focus when rewriting:

```text
@plain-please Explain the architecture change.
```

```text
@plain-please Show how the data moves through the system.
```

## Repository Structure

```text
skills/
└── plain-please/
    └── SKILL.md
```
