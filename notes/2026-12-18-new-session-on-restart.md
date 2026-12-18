# 2026-12-18: unit creates new sessions instead of reattaching

Symptom: after some restarts the concierge came back as a brand-new session
(empty chat history) instead of reattaching to the previous one.

## Evidence (journal-2026-12-02_to_2026-12-18.log, system-events-*.log)

Two kinds of restart show up in the journal:

1. Pointer present (reboots on Dec 11, Dec 14, Dec 15): the script reads the
   session ID from bridge-pointer.json and `--session-id` fails with
   `Error: Couldn't reach the server to look up session session_...`,
   followed by `claude-rc: reattach to session_... failed on the network;
   retrying later`. Once the network is up the same session is reattached.
   This path works.

2. Pointer gone: the server exits on its own about 10 minutes after the
   network drops, and the next start prints only
   `Error: getaddrinfo EAI_AGAIN api.anthropic.com` (exit 69). There is no
   `claude-rc: reattach ...` line, so the script found no session ID and took
   the fresh path (`--name`). When the network came back, a new session was
   created:

   | server exit                    | network lost before        | new session started |
   |--------------------------------|----------------------------|---------------------|
   | Dec 13 03:47 (exit 0, 1d3h)    | 03:36 resume from hibernate, CONNECTED_LOCAL | Dec 13 08:39 (session_01A3PUXjWWqYhEUiYCJZtsL6; previous was session_01A3PUXjbAdugvVMkrse936A) |
   | Dec 16 08:24 (exit 0, 4h)      | 08:15 CONNECTED_LOCAL      | Dec 16 09:42 (local 5ce4e346-...) |
   | Dec 16 22:44 (exit 4, 7h)      | 22:33 CONNECTED_LOCAL      | Dec 17 01:10 (session_01A3PUXkEEpUTnAzYRRcmcRw, still running, PID 75373 `claude remote-control --name zorya-concierge`, i.e. the fresh path) |

   Local transcript folders under ~/.claude/projects/-home-ponder-projects/
   match: 98d3c343 (to Dec 13), a23f43d0 (Dec 15), 5ce4e346 (Dec 16 09:42),
   2a4ac9be (current, first message Dec 18 09:57).

The claude 2.1.351 binary contains the log strings `[bridge:pointer] cleared`,
`[bridge:pointer] stale mtime, clearing:` and `[bridge:pointer] invalid
schema, clearing:`: claude deletes the pointer itself. The exact exit paths
that clear it could not be read (the bundled JS is not readable as source);
the Dec 14 12:59 exit 4 did not clear it.

## Root cause

claude-rc-start used Claude Code's own bridge-pointer.json as its only record
of the session. claude removes that file when the server exits after losing
the network, so the following restart had nothing to reattach to and started
a fresh session.

## Fix

claude-rc-start keeps its own copy of the session ID in
~/.local/state/claude-rc/session-id (StateDirectory=claude-rc in the unit),
refreshed every 5 s from the pointer while the server runs (only when the
pointer's pid is the server it started). Reattach uses that file; the pointer
is adopted only on the first run. A refused session leaves the file empty so
the dead ID is not re-adopted. tests/run-tests covers these cases with a
fake claude.

The state file was pre-seeded with session_01A3PUXkEEpUTnAzYRRcmcRw (the
current concierge) so the first restart on the new script reattaches to it.
