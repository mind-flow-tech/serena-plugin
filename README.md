# Serena

Serena is an AI assistant for planning, execution, and shared context for you and your agents. This plugin connects Claude Code to your Serena account over Serena's hosted MCP service. Once connected, Claude can track and steer goals, list and update tasks and projects, read notes and decisions, and keep shared context current as you work. It runs as you, under the access scopes you approve during browser sign-in, with no local server or background process.

## What this plugin sends and fetches

This plugin communicates only with `withserena.ai`. It sends tool inputs to Serena's hosted API and returns your requested goals, tasks, projects, notes, and decisions. The plugin itself stores no data on your machine, and sign-in happens in the browser via OAuth.

## What is included

- **Hosted MCP connection** to your Serena account for reading and updating goals, tasks, projects, notes, and decisions.
- **Work context skill (`serena-work-context`)** that guides Claude Code on when to load workspace, project, and task context before substantive work and when to record outcomes afterward.
