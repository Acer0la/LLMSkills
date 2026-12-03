---
name: archsave
description: Use at the start of workspace tasks to read the current architecture overview and, for the first important task in a session, the affected modules' architecture and decisions. Also use to read, organize, document, or save project architecture ("Organize the Work Architecture" or "整理工作架构"), and to summarize today's work ("简述今天工作").
license: MIT
---

# ArchSave

## Mandatory Startup Check

Read or modify files using UTF-8 encoding.

1. Start a workspace task with the current architecture overview in `./workArchitecture/`, if available. Reuse material already read in this session while it is current.
2. On the first important task in a session, also read the architecture and decision records for the modules the task affects.
3. If a handoff is missing, sources conflict, or the reason for a decision is unclear, trace that question through the relevant older records. Read the full history only when the user explicitly requests a complete retrospective or targeted reading still leaves the current project state unclear.
4. If the directory is missing, continue with the available project context. Create it only when saving architecture documentation.

## 1. Architecture Documentation Workflow

- Use this skill to gather project context and save durable architecture documentation for future development work.
- Keep the generated document focused on project structure, framework choices, development workflow, important files, and maintenance notes.
- Record architecture documentation in Chinese.
- Preserve the project's overall construction strategy, organized into major objective steps and subdivided into smaller objective workflows, so work can be interrupted and resumed at any time.
- When saving architecture documentation, automatically include relevant follow-up work ideas when they help future continuation or handoff.
- Save the document in a separate folder under the current working directory unless the user specifies another location.

## 2. When the User Provides Project Information and Explicitly Mentions "Organize the Work Architecture" or the Chinese Phrase "整理工作架构"

- Read the project's documentation and understand the project's framework. In short, comprehensively gather information about the project; then inspect and organize information such as the site's structure under the local directory.
- Only if the user explicitly asks you to "write documentation", compile a technical document that makes it easier to develop this site project and includes important information about the site and related open-source projects.

## 3. When the User Mentions "Summarize Today's Work" or the Chinese Phrase "简述今天工作"

- Use Git to compare local files with the GitHub remote. Based only on additions shown by the comparison and your memory, prepare two update lists, grouped by feature and ordered by function. Use this format: `- Major item` followed by an indented `- 1. Minor item`.
- The first list is for programmers. Keep it concise, identify entry points and changes, and make it suitable for Git commit notes.
- The second list is for the internal development team. List how to use each feature, what was updated, and where to access it. Keep the announcement concise; specific implementation details may be omitted, but explain how to use the feature and where it is available. Do not repeat feature descriptions already announced; describe only the usage or feature changes and where to find them.
