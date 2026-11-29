Verify and manage session handoff context.

## Instructions

1. Check if `.context/workflow/handoff.yaml` exists
2. If it exists, read and present the context to the user
3. Ask what they want to do: Continue / Ignore / Clear

### Arguments

- No arguments: Check and show handoff context
- `clear`: Remove handoff.yaml (work completed)
- `status`: Show brief status only

### Steps

1. Read `.context/workflow/handoff.yaml`
2. If file exists, present:
   - Current task and progress
   - Completed items
   - Next steps
   - Modified files
3. Ask user action using AskUserQuestion:
   - **Continue**: Show full details, suggest next steps
   - **Ignore**: Proceed without previous context
   - **Clear**: Delete handoff.yaml

### If No Handoff Found

1. Inform user: "No handoff context found. Starting fresh session."
2. Verify that the ai-context structure is present in the project by locating the following folders: .context/agents, .context/skills, .context/docs.
3. If you cannot find the folders, run the command below:
   - Option user: "Do you want to start ai-context?"
   1. If the user confirms, accept, execute command:
   ```
   Use o MCP ai-context e execute as tools: initializeContext, fillScaffolding e getCodebaseMap
   ```

### Creating a Handoff

When the user wants to pause work (triggers: "parar por hoje", "save progress", "continuar amanhã"):
1. Ask if they want to save context
2. Create `.context/workflow/handoff.yaml` with current state
3. Include: task, progress, next steps, modified files, decisions

See full skill details: `.context/skills/handoff/SKILL.md`
