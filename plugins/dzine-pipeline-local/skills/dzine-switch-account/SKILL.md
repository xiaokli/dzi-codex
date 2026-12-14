---
name: dzine-switch-account
description: >
  Safely switch the Dzine account connected to Codex.
  Use when the user wants to switch accounts, log out,
  clear cached MCP OAuth credentials, or authenticate
  with a different Dzine account.
---

# Dzine Switch Account

Read the [Pipeline routing policy](../dzine-pipeline-context/references/pipeline-tool-routing.md) first. This workflow applies only to the current Codex MCP connection.

## Purpose

Switch the Dzine account used by the current Codex MCP
connection through a supported client-side logout and
fresh OAuth authorization.

This skill must not revoke server-side OAuth grants.

## Security Rules

1. Never expose, print, log, or export OAuth tokens,
   refresh tokens, authorization codes, or client secrets.
2. Never directly read, modify, or delete credential stores.
3. Never modify credentials belonging to unrelated MCP servers.
4. Never assume reinstalling a Plugin removes OAuth credentials.
5. Never assume Plugin-managed MCP servers support CLI logout.
6. Never revoke server-side authorization as an agent action.
7. Never claim that credentials were cleared without verification.
8. Never silently reuse an existing session when fresh
   authentication was explicitly requested.
9. Stop if no supported credential-disconnect mechanism exists.

## Workflow

### Step 1: Inspect the Current Connection

Determine:

- Whether the Dzine MCP server is available.
- Whether it is managed by Codex CLI or a Plugin.
- Whether the current account identity can be retrieved.
- Whether a supported logout mechanism exists.

If available, retrieve the current account identity using
the Dzine MCP identity tool.

Display only non-sensitive identity information.

Do not infer the current identity from conversation history.

### Step 2: Display the Security Notice

Before changing authentication state, display:

**You are about to switch your Dzine account.**

- Your current Dzine MCP connection may be temporarily interrupted.
- You will need to complete OAuth authorization again.
- Your browser may automatically reuse an existing Dzine login session. Verify that you select the intended account.
- This operation will not automatically revoke the previous account's authorization on the Dzine server.
- Other Codex instances sharing the same credential store may also be affected.

### Step 3: Request Confirmation

Ask:

"Do you want to disconnect the current Dzine account
and start a new OAuth authorization?"

Wait for explicit user confirmation.

Do not treat invocation of this skill as permission to
clear credentials.

If the user declines, stop without making changes.

### Step 4: Disconnect the Existing Account

Prefer officially supported client-side credential
management mechanisms.

#### Codex CLI-Managed MCP Server

If the Dzine server is registered with Codex CLI:

1. Run `codex mcp list`.
2. Identify the exact Dzine MCP server name.
3. Verify that it belongs to Dzine.
4. Execute:

   codex mcp logout dzine-pipeline-local

5. Check the command result.

Do not log out unrelated MCP servers.

A successful command does not necessarily prove that
all credential caches were cleared.

#### Plugin-Managed MCP Server

If the Dzine server is managed by a Codex Plugin:

1. Check whether a supported disconnect mechanism exists.
2. Use the supported mechanism if available.
3. Otherwise, stop the automated workflow.
4. Provide instructions for disconnecting the account
   through the available client interface.

Never invent internal APIs or credential storage paths.

### Step 5: Initiate Fresh OAuth Authorization

Proceed only if the disconnect step succeeded.

For a CLI-managed server:

    codex mcp login dzine-pipeline-local

For a Plugin-managed server, use its supported reconnect
or authentication mechanism.

Remind the user to:

- Verify the account selected in the browser.
- Review the requested OAuth permissions.
- Use the account chooser or a separate browser session
  if the previous account is automatically selected.

Never request passwords or OAuth credentials in chat.

### Step 6: Verify the Account

After authorization, retrieve the current Dzine identity
using an available MCP identity tool.

Compare it with the previously observed identity.

Report:

- Previous account, if known.
- Current account, if verified.
- Whether the account changed.
- Whether authentication completed successfully.

If the same account is still active, do not report
a successful account switch.

If identity verification is unavailable, report that
the account switch could not be verified.

### Step 7: Report the Result

Use one of the following outcomes:

**SUCCESS**
- Fresh OAuth authorization completed.
- The new account identity was verified.
- The account differs from the previous account.

**SAME_ACCOUNT**
- Authorization completed.
- The previous account was selected again.

**PARTIAL**
- Some steps completed.
- Authentication or identity verification is incomplete.

**BLOCKED**
- No supported credential-disconnect mechanism exists.
- No credentials were intentionally changed.

**FAILED**
- The operation failed.
- Explain the failed step.
- Do not claim rollback unless verified.

## Prohibited Actions

Never:

- Read or expose raw OAuth credentials.
- Delete credential files or directories.
- Modify unrelated MCP configurations.
- Revoke all sessions of the previous account.
- Assume an HTTP 401 automatically triggers OAuth login.
- Assume reinstalling a Plugin guarantees fresh authorization.
- Modify project files as part of account switching.

## Trigger Examples

- Switch my Dzine account.
- Log out of Dzine and sign in with another account.
- Reset Dzine MCP OAuth authentication.
- Clear my cached Dzine authorization.
- Authenticate Dzine with a different account.
- Force a fresh Dzine OAuth login.
