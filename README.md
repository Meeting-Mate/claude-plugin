# Meeting Mate

Meeting Mate records meetings and turns them into transcripts, summaries, and action items. This plugin connects Claude to a Meeting Mate account through the hosted MCP server at `https://meetingmateapp.com/api/mcp`.

## What the plugin does

The plugin loads three skills and one remote connector:

- `find-meeting` helps Claude locate a recording and read its summary, transcript, or action items.
- `follow-up-meeting` helps Claude turn agreed next steps into Meeting Mate tasks.
- `search-meetings` helps Claude search recordings by title, description, speaker, or participant.

The connector talks only to Meeting Mate. It does not send conversation history, Claude memory, or local files to other services. Signed audio links expire after a few minutes.

Search covers recording titles, descriptions, speakers, and participants. It does not search the full transcript text. After a recording is found, Claude can read the transcript with `get_transcript`.

Uploading a new audio file from a Claude chat needs Claude file transfer for this connector. Until that is enabled, upload recordings in Meeting Mate itself, then use this plugin to read and follow up.

## What the connector can do in your account

After you sign in, Claude can act in your Meeting Mate account:

- Read recordings, transcripts, summaries, action items, tasks, and short-lived audio links.
- Create tasks and mark tasks complete.
- Rename a recording.
- Delete a recording. A deleted recording can be restored within 30 days.
- Regenerate the summary of a recording. This replaces the current summary, key points, and action items.
- Upload an audio file and start transcription, when Claude file transfer is available for this connector.

The connector does not send email, take payments, or change who can access a workspace.

If the signed-in account is a Meeting Mate administrator, extra tools can appear. Those tools can publish or delete blog articles, and can propose or apply changes to the Meeting Mate Google Ads account. Other accounts cannot see or call those tools.

## How other people are told a recording is happening

When Meeting Mate records an online meeting, the notetaker is visible in the meeting: it waits in the waiting room, appears in the participant list as “[First name]’s Notetaker” or “Meeting Mate Notulist”, and recording starts only after someone admits it. For in-person conversations, the Meeting Mate M1 sits on the table and its OLED display shows that recording is active, and the phone app shows the recording screen. Meeting Mate’s terms require the user to tell the other participants that a recording or meeting assistant is active before recording starts.

## Requirements

- A Meeting Mate account on Solo, Pro, Pro Power, Pro Trial, or a workspace seat. Free accounts cannot use MCP.
- Sign-in through Meeting Mate OAuth when Claude asks to connect the connector.

## Connect

1. Install the plugin.
2. Open the plugin page and connect **Meeting Mate** under Connectors.
3. Sign in to Meeting Mate and approve the requested scopes.

Documentation: https://meetingmateapp.com/docs/api/mcp

Privacy policy: https://meetingmateapp.com/nl/privacy-policy

Support: support@meetingmateapp.com
