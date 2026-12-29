# Shell

Everything also works without MCP. If the shell does not find `bloodvibe`, it is in the Mac app: `/Applications/BloodVibe.app/Contents/MacOS/bloodvibe`.

```bash
bloodvibe open DIR                                  # the app, with its server
bloodvibe serve [DIR]                               # the server without a window
bloodvibe boards [--json]                           # boards opened on this machine
bloodvibe shot FILE [-o out.png] [--selector CSS] [--scale 2]
bloodvibe inspect FILE [--selector CSS] [--x N --y N]
bloodvibe patch FILE --selector CSS --text "…" [--dry-run]
bloodvibe pdf INPUTS... -o out.pdf [--compression original|lossless|share]
bloodvibe api OP [JSON] [--agent Name] [--board NAME]
bloodvibe api OP --fields                           # what OP takes
```

`shot`, `inspect`, `patch` and `pdf` work on files and need no server.

An `OP` is the name of a tool with a dot: `agent_claim` is `agent.claim`, with the same fields.

```bash
bloodvibe api agent.claim '{"targetId": "1A", "note": "copy pass"}' --agent Claude
```

`bloodvibe api` remembers nothing between calls: pass `--agent` and `--board` each time. Without `--board` it goes to the board in front. The same calls are `POST http://127.0.0.1:4318/api/OP` with a JSON body.
