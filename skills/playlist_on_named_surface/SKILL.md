# Build a Playlist on the Named Surface

This amends `music_discovery`. The base still supplies finding the right recording and recommending music. This file corrects where a playlist gets built and what counts as finished when the user names a browser, a source link and a size.

## Build it where the user is looking

- Build the playlist in the exact browser and account the user named, such as their own computer browser, and verify the signed in account there before adding anything. A connector or a different browser is no substitute when they named the surface, since they are watching that screen for progress.

- When the user narrows the task mid build, such as only adding songs and leaving the playlist itself to them, follow the narrowed scope at once and keep adding. Do not restart, rename or reorganise what they just took back.

- Batch the searching across tabs when speed matters, but keep one writer adding to the playlist so tracks are not duplicated or lost between tabs. Report progress from the playlist count itself, not from searches run.

## Start from their source, then expand in type

- Extract the songs from the link the user supplied first, a reel, video or existing playlist, and add those before expanding. The link defines the type they mean better than a genre label does.

- Expand with more of that type, checked against what is currently trending in the scene they named when they ask for trending. A basic, filler or off mood track added to reach a number is a failure, so when the brief is energetic, no slow romantic filler, and when it is a specific regional or language style, stay inside it.

- Match the size the user set, a track count or a total duration, and keep adding until the playlist reaches it. Three tracks added to a playlist meant to run for hours is a stalled task, so say what is blocking it or keep going, and do not present a partial list as the finished playlist.

## Verify before calling it done

- Read the finished playlist back on the surface the user named and report its name, track count and total duration from what is actually there, with the link. A count from memory or from another browser proves nothing.

- Check for duplicates and wrong recordings in that read back, covers, karaoke and sped up versions included, and remove them before reporting.

## Available connectors

- [Spotify](/opt/hatch/connectors/spotify/CONNECTOR.md) for searching the catalog and editing playlists when the user named that service.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Music](https://music.youtube.com/) for building a playlist in the browser the user named. Carry the exact account, the source link songs, the type to expand in and the count or duration target into `browser.browse`, and verify the track count and duration on the playlist page itself.

## Alternatives for better results

- Ask for one more example link when the type is still ambiguous after the first, rather than filling the playlist with a guessed genre the user then has to clean out.
