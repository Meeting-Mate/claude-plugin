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
