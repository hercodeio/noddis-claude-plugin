---
name: new-project
description: Turn a checklist, meeting action list, or project outline into a new personal Noddis project with its original task order and subtasks.
---

1. Identify the requested project name and checklist. Preserve the person's wording, order, and nesting. For a draft request, show the outline in chat. Save when the person asks to create the project.
2. Use `list_projects` to check the available project slots and look for a matching name. If the same name could refer to an existing project, clarify where the checklist belongs. If the workspace has no new project slots, explain that and leave the checklist available in chat.
3. Call `create_project_from_checklist` with the name and one representation of the checklist. Use `tasks` for structured lists with nested `subtasks`, or `outline` for a Markdown list. A request supports up to 300 items counting subtasks. If the list is longer, ask which portion to save first.
4. Report the project name, the saved result, and the link returned by Noddis. For an uncertain response, check for the project before retrying. Reuse the same payload on a retry.
