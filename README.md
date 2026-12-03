# Noddis Projects

Use Claude to pick up where you left off in a personal Noddis project. Ask what is still open, turn a checklist into a new project, or add the action items from a conversation to an existing project.

## Connect your workspace

Add the plugin in Claude. Under **Connectors**, select **Noddis** by **693 Labs**. Sign in to Noddis and approve access to your personal projects. If you already connected Noddis in Claude, the plugin uses the same published connector. [Noddis connector](https://claude.ai/directory/noddis) · [Setup guide](https://noddis.com/connect/assistants)

## Try it

- **Project brief.** “What is still open in my Website refresh project?” Claude reads the saved outline, groups open tasks under their parent tasks, and links back to the project.
- **New project.** “Make a Noddis project called Studio move. Under Plan the move, add Book movers and Confirm the date.” Claude preserves the nesting when it saves the checklist.
- **Add tasks.** “Add Review mobile navigation and Check the signup form to Website refresh.” Claude identifies the existing project and reports what Noddis saved.

## Data and permissions

The plugin uses the Noddis connector over HTTPS. Read requests return personal project names and links, task text and completion state, counts, and plan availability. For a write, Claude sends the selected project or new project name and the checklist to Noddis. Saved tasks stay in the Noddis workspace. The bundle consists of workflow instructions, the connector configuration, and a project-folder icon. It runs no local scripts and has no separate data store or analytics endpoint.

For help, email hello@noddis.com. [Privacy policy](https://noddis.com/privacy-policy) · [Terms of service](https://noddis.com/terms-of-service)
