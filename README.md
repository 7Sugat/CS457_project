# Tic-Tac-Toe

Two-player Tic-Tac-Toe over TCP sockets. 

## Files

| File | Purpose |
|---|---|
| `server.py` | Game server: one thread per client, FSM, move validation |
| `client.py` | Game client: DNS lookup, board display, keyboard input |
| `logs/` | Sprint 3 test run: server, two clients, DNS failure |
| `*.md` | Sprint 1 and 2 design documents |
| `sprint_4_*` | Sprint 4 CML topology, network report, DNS capture |
| `sprint_5_report.md` | Sprint 5 impairment, reconnection, and architecture report |
| `sprint_5_degraded_network.pcap` | Capture under CML link impairment |
| `sprint_5_video_walkthrough.mp4` | Video walkthrough |
| `screenshots/` | Figures for the Sprint 5 report |

## Run

Open three terminals:

```bash
python3 server.py -p 8080
python3 client.py -i localhost -p 8080 -n Name
python3 client.py -i localhost -p 8080 -n Name
```

`-h` shows help. Ports must be 1024 to 65535.

## CLI Flags

| Flag | Used by | Description |
|---|---|---|
| `-p` | server, client | Port (1024-65535), required |
| `-i` | client | Server DNS hostname or IP, required |
| `-n` | client | Player name (asked for if not given) |

## Play

Type a letter to claim a slot:

```
   a | b | c
  ---+---+---
   d | e | f
  ---+---+---
   g | h | i
```

`q` quits. After a game, `r` requests a rematch (30 seconds).

## Error handling

- **DNS failure:** clear error message, exit code 1, no traceback.
- **Invalid move:** server sends `OUT_OF_TURN`, `OUT_OF_BOUNDS`, or `CELL_TAKEN`; the turn does not change.
- **Bad message:** server sends `MALFORMED` and keeps running.
- **Quit mid-game (`q`):** the other player wins by forfeit.
- **Abrupt drop mid-game:** the server keeps the game for 60 seconds; re-run `client.py` with the same name to resume.