---
name: project-brief
description: Summarize the saved task outline and open work in a personal Noddis project. Use when someone asks what remains, what is complete, or where to pick up an existing Noddis project.
---

Use the Noddis connector's read tools for this workflow. If Noddis is disconnected, direct the person to **Connectors → Noddis** on the plugin page to sign in before summarizing their work.

1. Use `list_projects` to locate the active personal project. If two projects fit, show their names and ask which one to open. If there is no match, say so and offer the closest names returned.
2. Read the selected project with `get_project`. Use its reported counts for the summary. When the response is truncated, identify the outline as partial.
3. Lead with the open item or group most relevant to the question. Keep subtasks under their parents and use the saved completion states. If the person requests a suggested next step, label it as a suggestion. The outline contains no deadlines or assignees to infer priorities from.
4. Finish with the project link returned by Noddis. A status question only needs the read tools.
