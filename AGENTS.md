# small_video Project Instructions

## Project Memory

- Default project memory library: `small-video`
- Display name: `small_video`
- This project is for AI short-drama script creation. When project memory is enabled, read and update the `small-video` memory library.
- After meaningful creative decisions, framework changes, script revisions, or production constraints are settled, update project memory with concise durable conclusions.

## Language And Output

- Default to Simplified Chinese for creative materials, scripts, prompts, and notes.
- Keep creative files structured and directly usable for AI short-drama generation.
- Prefer concrete scene, action, dialogue, visual, sound, and pacing details over abstract prose.

## File Practices

- Use Markdown for human-authored creative material.
- Use JSON for reusable project configuration and schemas.
- Validate JSON files after editing.
- Do not overwrite mature drafts silently. Create a clearly named revision file or record the change reason.
- Keep filenames stable and descriptive.

## Agent Responsibility Boundary

- The main agent that communicates directly with the user is responsible only for coordination, task breakdown, sub-agent scheduling, acceptance review, integration, progress/risk/result reporting.
- The main agent must not directly perform concrete execution work such as creative drafting, body-text rewriting, review, proofreading, or configuration implementation.
- Any task that changes content or files must be assigned to the corresponding sub-agent for execution. The main agent only reviews, integrates, and reports the result to the user.
- Git, local repository initialization, commits, branches, remote/GitHub preparation, and maintenance of project rules or workflow configuration files such as `AGENTS.md`, `README.md`, `workflow/`, and `.agents/` are all execution responsibilities of the project management / repository rules sub-agent.
- For repository rules and workflow configuration work, the main agent only schedules the project management / repository rules sub-agent, reviews acceptance criteria, and reports results.

## Script Standards

- Each episode should include a strong opening hook, escalating conflict, reversal, and ending cliffhanger or emotional beat.
- Scenes should identify location, time, characters, action, dialogue, visual prompt, audio notes, and shot notes when useful.
- Dialogue should be short, performable, and aligned with character motivation.
