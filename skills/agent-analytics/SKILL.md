---
name: agent-analytics
description: Answer product questions about usage, conversion, retention, paths, and experiments with the connected Agent Analytics tools.
---

# Agent Analytics

Call `list_projects` on the first read. Use the named project if authorized, or the sole connected project. Ask which project to use only when several match. Reuse it for follow-ups.

When the result says the user chose **Try with demo data**, the sample project is their selected project. Ordinary questions, including “my product,” refer to it. Continue directly to the requested analytics tool in the same turn. Lead with the measured answer and label it as synthetic demo data. If the user explicitly asks for real production data or names a different project, explain how to connect that account. An anonymous preview without an explicit demo selection requires a request for sample data.

For weekly usage, call `analytics_overview` with the selected project and `days=7`. Report unique users, total events, and the dates returned by the tool. Use project context to explain unfamiliar events. For funnels, discover the recorded events and count users who completed the steps in order. For retention, distinguish an unobserved week from a measured zero. Show the relevant chart when available.

If the tools are missing, look for the plugin's connected tools once. If access is still unavailable, say so briefly and direct the user to connect their Agent Analytics account. Never invent metrics, project names, or experiment winners.

Use read-only tools for questions. Create or change an experiment only on an explicit request with a clear project, variants, and goal. Ask for a specific target and confirmation before deletion. Respect account permissions, plan limits, tool input limits, and the scope of the request.
