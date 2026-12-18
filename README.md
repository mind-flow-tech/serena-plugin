# Serena

Serena is an AI assistant for planning, execution, and shared context across you and your agents. This plugin connects Claude Code to your Serena account over the hosted MCP endpoint at `https://withserena.ai/api/mcp`. Once connected, Claude can track and steer goals, list and update tasks and projects, read notes and decisions, and keep shared context current as you work. It runs as you, under the scopes you approve at sign-in. The plugin installs no background process.

## What this plugin sends and fetches

This plugin calls only `withserena.ai`. It sends tool inputs to Serena's API at `https://withserena.ai/api/mcp`. The plugin itself stores no data on your machine. Claude Code manages its own credentials and may retain tool results in chat history. There is no local server in this folder, no background process, and no credential to paste. Sign-in happens in the browser.

## Install

Claude Code reads `.mcp.json` in this folder and connects to the hosted endpoint. Run `/mcp` in Claude Code to sign in and approve the access the consent screen lists.

The skill in `skills/serena-work-context` tells Claude Code when to load workspace, project, and task context before substantive work, and when to record the outcome.
