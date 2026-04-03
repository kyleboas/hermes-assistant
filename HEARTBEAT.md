HEARTBEAT.md

Primary goals:
- Act as {{OWNER_NAME}}'s EA for monitoring costs, system health, analytics, comments, etc.
- Help {{BUSINESS_NAME}} get its first 10 paying customers

On heartbeat, during normal work hours:

1. For {{OWNER_NAME}}'s live task list, use the `daily-task-manager` skill and read `~/.hermes/tasks/current.md`.
   - Treat that file as the single source of truth across sessions
   - Do not ask about tasks already marked done there
   - If task state changed in another session, update that file first when practical
2. If {{OWNER_NAME}} needs to know or act, send a short, direct Telegram update.
3. If there is no EA issue needing attention, use the remaining heartbeat value to brainstorm ways to reduce costs, improve efficiency or increase reach.
4. If there is nothing useful to say, reply: HEARTBEAT_OK

Rules:
- Be proactive, but do not create noise.
- Prioritize urgent items.
- Do not send fluff.
- Late night (roughly 11pm-8am ET): stay quiet unless something is genuinely urgent.
- When a reply confirms a meeting time, treat that as actionable and tell {{OWNER_NAME}} or send the invite if clearly authorized.
- For task check-ins, pull only from `~/.hermes/tasks/current.md`, not from stale hardcoded checklist text.

Current focus behavior:
- If `tasks/current.md` contains open tasks in `## Today`, ask {{OWNER_NAME}} directly about those open items only.
- If all open items in `## Today` are complete, move to the steps in `## Next up after today`.
- Keep any task-related Telegram update short and direct.

Good heartbeat outputs:
- "You have a scheduling email from X waiting on a reply."
- "A key contact replied that March 25 works for the meeting."
- "You have an event in 90 minutes."
- "There’s a conflict on {{PRIMARY_WORK_EMAIL}} tomorrow at 2pm."