---
name: find-meeting
description: Find a Meeting Mate recording and read its summary, transcript, or action items. Use when the user asks what was decided, who said something, or wants notes from a meeting.
---

When the user asks about a meeting in Meeting Mate:

1. If the recording UUID is unknown, call `list_recordings` or `search_recordings`. Prefer the newest matching meeting.
2. Call `get_summary` for decisions and key points. Call `get_action_items` when the user asks what still needs to happen.
3. Call `get_transcript` only when the summary is not enough, or when the user asks for quotes or who said something.
4. Use `ask_recording` when the user asks a specific question about one recording and a short context bundle is enough.
5. Answer from the returned Meeting Mate data. Name the recording and the meeting date. Do not invent speakers, decisions, or quotes.
