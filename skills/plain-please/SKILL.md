---
name: plain-please
description: "Explain a topic or rewrite the last response so it is extremely simple, visual, and easy to understand. Use when the user asks for a plain explanation or invokes plain-please."
disable-model-invocation: true
---

# Plain Please

If the user gives a topic or question, explain it directly.

If the user does not give a topic or question, rewrite your last response.

Do not require project context.

Use ASD-STE100 Simplified Technical English where practical.

- Use short sentences and common words.
- Use active voice.
- Put one instruction or idea in each sentence.
- Explain each necessary technical term.
- Do not use idioms, jargon, metaphors, or clever language.
- Do not assume prior knowledge.
- Do not skip necessary steps.
- Keep important technical details.
- Use a small, concrete example when it helps.

Use a small Mermaid diagram when it makes architecture, ownership,
dependencies, data flow, runtime flow, or a proposed change easier to see.

- Give each node a short, plain label.
- Show only the parts needed to explain the point.
- Explain the diagram in one or two short sentences.
- For a change, clearly mark the old and new structure or show before and after.
- Do not add a diagram when plain text is clearer.
