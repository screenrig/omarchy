# screenRIG for Omarchy

Omarchy shell plugin `screenrig.omarchy`. `Service.qml` runs
`bin/screenrig-omarchy follow --notify` (project snapshot, event stream,
notifications), the agent chat and live-cast state, and runs
`bin/screenrig-omarchy setup` on load. `bin/screenrig-omarchy` owns every API
call, the menu block in `~/.config/omarchy/extensions/omarchy-menu.jsonc`, live
casts and setup.

Rules:

- Auth: the helper reads the screenRIG CLI config and never refreshes tokens
  itself; a free CLI call lets the CLI rotate the refresh token.
- No symlinks inside the plugin folder (`omarchy plugin validate`).
- Never print fleet links.
- A window cast goes through the desktop's screen-share picker. Never answer
  the portal for the person or set `custom_picker_binary`: a picker cannot
  tell which app is asking.
- Never put a login, token or the person's chat message on a command line:
  every account on the machine can read it. The recorder publishes through
  `live-capture`'s loopback gate, which holds the publishing login; a chat
  message goes to the helper in the environment and to the agent on stdin.
- The agent's brief (`AGENT_BRIEF`) is constant: nothing from the project or
  the API goes into an instruction file. The `ask` IPC call writes a draft;
  the person sends it.
- A cast lives in one process, `live-capture`: it starts mediamtx and the
  recorder as children that die with it, and it alone decides when the cast
  ends (`cast_ending`). Change `live.json` only through `claim_live`,
  `save_live` and `take_live`, which lock it and check the cast's
  `generation`. A stored pid is a process only with its start time
  (`cast_process`).
- Nothing goes to TCP 8554 except through `server_connection`, which checks
  that the connection's other end is the cast's own mediamtx.
- Fresh screenshots: `follow` asks one online screen at a time, only while the
  panel tells it `shown` on stdin (`Follower.shot_turn`); a person's press is
  `shot ID` and comes first. It never asks over a pending capture and never
  refreshes the snapshot for a screenshot event: snapshot reads count toward
  the hourly request cap, screenshot routes do not. A stored still that
  answers 404 (an offline screen never captured) is not read again until
  that screen's `screen.screenshot_ready`, a rotation capture or a resync.
- The playlist list is the snapshot's heaviest read and has no lighter form: `Follower.refresh` pulls it
  only after a `playlist.*` event, a resync or `PLAYLISTS_REFETCH_S`, and keeps the names between refreshes.
- A stored screenshot keeps the API's `ETag` beside it (`shots/ID.etag`, valid only for the image it names) and is read
  again with `If-None-Match`; a 304 keeps the image. A stream that drops resumes from its last cursor and reads
  nothing again; only `stream.resync_required`, or a gap of `STREAM_GAP_S` with no cursor, makes the next refresh pull the lists.
- Gate: `python3 -m unittest discover -s tests` and `omarchy plugin validate .`.

UI:

- Check every change from a screenshot of the real panel, not the QML.
- Size each view to its content; one primary action per view; no ellipses on
  buttons; hide tabs that are not ready.
- While a cast runs, its status and Stop replace the picker, and Stop stays on
  every tab. Remember the last tab, source and screens.
- Theme tokens only (`Color`, `Style`); motion through `root.d()` with
  ease-out; pulse only for attention states.
