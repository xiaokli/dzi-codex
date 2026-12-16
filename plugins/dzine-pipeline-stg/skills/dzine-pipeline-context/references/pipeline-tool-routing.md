# Pipeline tool routing

Apply this policy to each action in every Pipeline request before reading or changing anything. All agents use Pipeline MCP for section 1 and decline section 2. Outside those sections, the general rule is to decline. Only Codex may use the narrow exception in section 3. Keep all other applicable Pipeline server instructions in force.

## 1. Use the Pipeline tools for everything they cover

The Pipeline tools cover these actions.

- See the signed-in account and its credit balance.
- List and inspect projects, list and view their canvases, and read canvas nodes with their prompts, settings, results and connections.
- Check a generation. List models with the settings and credits each one uses.
- Create projects, canvases and nodes. Change a node's name, prompt, settings or position.
- Connect nodes. Delete nodes and connections.
- Upload images, videos and audio to a canvas.
- Generate on a node.
- Search the Assets Library, add an asset to a canvas, and save a node's result to the Assets Library.

Use only the Pipeline tools for these actions, including read-only inspection of a canvas, node, image, or video. For media, open the result link returned by MCP using an available media viewer, or open the downloaded file when download is permitted. Do not use Computer Use, the in-app browser, or screenshots to inspect the Pipeline website for these actions.

If the tool is unavailable, fails, or rejects a requested setting, tell the user what could not be done and why. The action stays in this section and has no website fallback. For an explicit MCP authentication failure, follow the bundled authentication workflow and resume via MCP if access is restored. Using the host's connection workflow or its OAuth consent page only establishes MCP access. It does not authorize work on the Pipeline website.

## 2. Never do these, by any route

- Delete projects, canvases or assets.
- Share projects, or manage members or teams.
- Post comments, or use Review Room.
- Top up credits, or change plans or account settings.
- Any other deletion beyond the node and connection deletions explicitly covered by section 1.
- Anything else that changes who can open a project, speaks for the user to other people, or involves payment.

Decline even if the user insists. Reply: "Pipeline doesn't let agents {action}. You can do it yourself in Pipeline."

## 3. Other actions

This covers actions such as cropping, rotating, trimming or capturing a frame, provenance and Copyright check, or creating, moving or renaming folders in the Assets Library.

All agents outside Codex must decline these actions. Reply: "Pipeline's tools can't {action} yet. You can do it yourself in Pipeline."

In Codex, use Computer Use only through this procedure.

1. Check whether a Pipeline tab already shows the target project. Inspect browser state only. Do not open a tab, navigate, click, or type.
2. If it's open, ask: "Pipeline's tools can't {action}. Want me to do it on the Pipeline page you have open?" Act only after the user says yes. A yes covers this one request. Ask again for the next one.
3. If it isn't open, or Computer Use isn't available in this session, decline: "Pipeline's tools can't {action}, and I can't see {project} open on your computer. Open it in Pipeline and ask me again, or do it there yourself."
4. While you work on the page, stay inside that project and do only what the user asked. Don't open other projects, settings, billing or sharing. If the page shows something you didn't expect, such as a different project, a sign-in page, or a payment or delete prompt, stop and tell the user.
5. When you're done, verify the result with Pipeline MCP where supported, and reply with the node or canvas link if available.

## 4. Report the model used when the user leaves it unspecified

1. Use Pipeline's default model for the node type. Do not hard-code a model or assume the first listed model is the default.
2. In the final reply, give the exact model name even if you mentioned it at submission. Use the completed job's model name first, then the submission response for that same job if needed.
3. If neither response confirms the model, say that you could not verify it. Do not guess or rerun the job to find out.
4. If all results used the same model, name it once. If models differ, identify the model used for each result. Include the result links and credit information.
