# claude-rc

User systemd unit that starts `claude remote-control` on login, so sessions
on this machine can be driven from claude.ai/code or the Claude mobile app.

- Working directory: `~/projects` (must be a trusted folder; run `claude`
  there once if not).
- The session is named `<hostname>-concierge` (`--name`, from `%H` in the unit).
- Persistent session: the unit runs `claude-rc-start`, which reattaches to
  the recorded session with `--session-id`, whatever its age (`--continue`
  would refuse anything older than ~4 hours). The ID is kept in
  `~/.local/state/claude-rc/session-id` (`StateDirectory=` in the unit) and
  refreshed every few seconds from
  `~/.claude/projects/<dir>/bridge-pointer.json` while the server runs. The
  pointer alone is not enough: claude deletes it on some exits (e.g. when the
  server gives up ~10 minutes after losing the network on resume from
  hibernate), which made every such restart create a new session.
- A fresh session is created only when nothing is recorded or the reattach is
  refused for a reason other than the network or being logged out; those exit
  69 so systemd retries the same session. If the journal says `not logged in`,
  run `claude auth login` on that machine; the next retry picks it up. On first run the ID is adopted from the
  pointer if there is one.
- To pin one fixed session regardless of age, put its ID in
  `~/.config/claude-rc/env` as `CLAUDE_RC_SESSION_ID=<id>` (remove the line to
  return to the recorded session). To force a fresh session, empty
  `~/.local/state/claude-rc/session-id` and restart.
- Started without `StateDirectory=` (e.g. a second server via `systemd-run`),
  the script records its ID in `~/.local/state/claude-rc/<name>/session-id`, so
  give each server its own `CLAUDE_RC_NAME`.
- To serve a directory other than `~/projects`, override `WorkingDirectory=` in
  a drop-in (`systemctl --user edit claude-rc`).
- `tests/run-tests` exercises the script against a fake `claude`.
- Installed by symlink: `~/.config/systemd/user/claude-rc.service` ->
  `~/projects/claude-rc/claude-rc.service`.

```
systemctl --user daemon-reload
systemctl --user enable --now claude-rc
journalctl --user -u claude-rc -f
```
