---
name: search-meetings
description: Search Meeting Mate recordings by title, description, or speaker. Use when the user looks for a past meeting, a customer call, or a conversation with a named person.
---

When the user wants to find a past meeting:

1. Call `search_recordings` with the words the user used: meeting name, customer, topic, speaker, or participant. Search does not look inside transcript text.
2. If the search is empty, call `list_recordings` and scan recent titles. If the user quoted words spoken in the meeting, open likely recordings and use `get_transcript` or `ask_recording`.
3. Show a short list with name, date, and UUID. Ask which recording to open only when more than one match fits.
4. After the user picks a recording, use `get_summary` unless they asked for the transcript.
