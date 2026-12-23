---
name: follow-up-meeting
description: Turn Meeting Mate action items into tasks or update task status. Use when the user wants follow-up after a meeting, a todo list, or to mark work done.
---

When the user wants follow-up from a Meeting Mate meeting:

1. Find the recording with `list_recordings` or `search_recordings` if the UUID is unknown.
2. Call `get_action_items` and `list_tasks` so existing tasks are not duplicated.
3. Create missing tasks with `create_task`. Link `recording_uuid` when the task comes from that meeting. Set a deadline or priority only when the user gave one.
4. Use `complete_task` when the user says a task is done or asks to change its status.
5. Reply with the task titles and statuses. Do not create tasks the user did not ask for.
