---
name: add-tasks
description: Append follow-up tasks or a nested checklist to a named personal Noddis project. Use when someone wants new tasks saved to work that already exists.
---

1. Find the destination with `list_projects` and use its returned ID. Ask for a choice if more than one project fits. A missing project needs clarification before saving anything.
2. Extract the action items the person asked to save. Keep the order and any parent-child relationships among the new items. Use `get_project` when the person asks to compare against existing work. Existing tasks cannot be edited or used as a new item's parent with this tool.
3. Use `add_tasks_to_project` with `project_id` and either `tasks` or `outline`. Submit only the new items. Keep an outline draft in chat if the person is still deciding what to add.
4. Use the returned count and project link in the reply. If the server identifies a repeat, tell the person the items were already saved. After an uncertain response, read the project before retrying the same payload.
