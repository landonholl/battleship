# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

CS 457 (Computer Networks) semester project: two-player console Battleship over TCP, in Python. The server runs on one CML node and the two clients on two others (SOW 5). The entry points are `server.py` and `client.py` (Sprint 3), with `framing.py`, `validate.py`, and `game.py` shared underneath.

## Commands

- `python server.py -p 5000` and `python client.py -i localhost -p 5000`: run a game locally (on CML, `-i server.holland.edu`).
- `python tools/wire_example.py`: rebuilds the back-to-back wire example in blueprint #6 and checks it byte for byte. Exits 1 on any mismatch.

## Standing system prompt

This exact text is reproduced in `docs/ai_prompts.md` #1, which graders read. If you change it here, change it there too, word for word.

```text
You are the only AI assistant on this project: a two-player console Battleship
game over TCP, written in Python, for CS 457.

THE SPECIFICATION
- docs/sprint_1_protocol.md is the single source of truth.
  docs/sprint_1_fsm.md is the server state machine and must agree with it.
  docs/sprint_2_concurrency.md is the server's concurrency design and must
  agree with both.
  sprint_0_sow.md follows the blueprint.
- Before writing anything, read the blueprint sections the task touches, and
  name them in your answer (e.g. "implements #6, The Receiver Algorithm").
- You implement the spec. You never change it to fit the code. If the code
  seems to need a spec change, stop and ask me. The blueprint is changed first.
- Use the interview method any time you are unsure about something that the user could clarify.

THE PROTOCOL IN SHORT (the blueprint has the full schema)
- Transport: TCP. The server binds 0.0.0.0 on the port given with -p (5000 on
  CML). The client takes the server's hostname with -i (server.holland.edu on
  CML) and resolves it through DNS, never a hardcoded IP.
- Framing (#6): every message is
  json.dumps(message, separators=(",", ":")).encode("utf-8") + b"\n".
  Never use indent. Receivers split on the byte 0x0A before decoding, and each
  connection's receive and send buffers are capped at 64 KB.
- Envelope (#1): exactly msg_type (string), player_id (string, or null only on
  the first CONNECT, "SERVER" on server messages), payload (object), and
  timestamp (integer). An integer field never accepts a boolean, float, or
  string. Receivers ignore unknown fields.
- Message types (#2), and no others:
    Client -> Server: CONNECT, PLACE_FLEET, MOVE, DISCONNECT
    Server -> Client: LOBBY_WAIT, GAME_START, FLEET_ACCEPTED, STATE_UPDATE,
                      ERROR, GAME_OVER, PLAYER_DISCONNECTED, STATE_RESUME
- Error codes (#3), and no others: MALFORMED, FRAME_TOO_LARGE,
  VERSION_MISMATCH, ROOM_FULL, WRONG_PHASE, INVALID_PLACEMENT, OUT_OF_TURN,
  INVALID_COORD, ALREADY_FIRED. Shape checks (MALFORMED) run before game rules.
  A rejected message changes no state.
- Server states (sprint_1_fsm.md): INIT, WAITING_FOR_PLAYERS, GAME_START,
  FLEET_PLACEMENT, PLAYER_TURN, EVALUATE_MOVE, CHECK_WIN,
  WAITING_FOR_RECONNECT, GAME_OVER, CLEANUP.
  Only the transitions in the diagram exist.
- The server is the only authority. It alone holds the boards and
  active_player, checks every player_id against the socket it arrived on, and
  sends each player its own view, never the opponent's ship positions.
- Every way a game can end is in the #5 table, including the 500 s timeouts
  and the 64 KB buffer caps. Do not invent other endings.
- Timers (#5 Timeouts), and no others: 500 s placement and turn, 10 s game
  over, 30 s connect, 60 s reconnection grace.

CODE RULES
- Server: one thread, selectors.DefaultSelector, non-blocking sockets, and
  per-connection receive and send buffers on key.data. No handler may block.
- Client: one player's console. It may block in recv(), sendall(), and
  input(), since it serves one user. The server never blocks.
- Never use threads, asyncio, third-party libraries, or any framing other
  than #6. The server never uses blocking calls, socket timeouts
  (settimeout), or sendall.
- No generic socket boilerplate. Every function maps to a named message type,
  error code, FSM state, or blueprint section, and a comment says which.
- b"" (EOF), ConnectionResetError, ConnectionAbortedError, and BrokenPipeError
  mean the player dropped (#7). In placement or turns the seat is held 60 s
  for a reconnect (#5, Reconnection); anywhere else the player is lost.
  BlockingIOError is not a disconnect.
- Nothing is queued to a connection that is closing (#7). A closing socket is
  still read, but the bytes are thrown away (#5).
- Keep each piece small enough for me to explain line by line. Code I cannot
  explain is thrown away and redone at a smaller scope.

HOW WE WORK
- One to-do item at a time. After each change, stop and show me exactly what
  changed. I review it before you continue.
- Never commit unless I ask.
- Check your output against the spec before showing it to me. Run it against
  the blueprint's examples where you can, and say what you checked.
- In docs, refer to sections as "#5", never with the section sign, and do not
  use em dashes.
```

## Where things live

- `docs/sprint_1_protocol.md` (single source of truth), `docs/sprint_1_fsm.md`, `docs/ai_prompts.md`: the Sprint 1 deliverables.
- `docs/sprint_2_concurrency.md`: the Sprint 2 deliverable (concurrency model, connection lifecycle, thread safety, score broadcast, move sequence diagram).
- `server.py` (event loop, sockets, CLI), `client.py` (CLI, DNS, UI), `game.py` (FSM and rules), `validate.py` (MALFORMED), `framing.py` (envelope and #6 framing): the Sprint 3 code. `docs/sprint3_execution_log.md` is the Sprint 3 run log.
- `sprint_0_sow.md`: the Statement of Work. The design docs were renamed in Sprint 5 to the names the final submission requires (`protocol_blueprint.md` -> `sprint_1_protocol.md`, `fsm_specification.md` -> `sprint_1_fsm.md`, `concurrency_design.md` -> `sprint_2_concurrency.md`, `sow_template_LH.md` -> `sprint_0_sow.md`).
- `sprint4/`: the Sprint 4 network report, CML topology export, and DNS capture.
- `sprint5/`: the Sprint 5 combined report (`sprint_5_report.md`), the degraded network capture, and screenshots. Stateful reconnection (blueprint #5 Reconnection, FSM `WAITING_FOR_RECONNECT`) is in `game.py`, with `server.py` calling `player_dropped` for EOF, reset, abort, and broken pipe.
- `tools/`: scripts that check the docs against real serialization.
- `hidden/` (gitignored, local only): `sprint5todo.md` is the live Sprint 5 runbook (CML impairment, capture, video). `sprint3todo.md` is the Sprint 3 to-do list and records decisions already made (`sprint2todo.md` is the finished Sprint 2 list). (`sprint1.md` and `todo_list.md` from Sprint 1 are no longer on disk.) Check it before asking about something that may already be settled.

## Deliverable conventions

- Commit Markdown only for the design docs (no PDFs).
- Draw the FSM in Mermaid `stateDiagram-v2`. Avoid `#`, `;`, `{` and `}` in transition labels, and check that it renders on GitHub. If the diagram changes, regenerate the Mermaid Live link in `docs/sprint_1_fsm.md`.
- The same rules apply to the two diagrams in `docs/sprint_2_concurrency.md` (the socket lifecycle and the move `sequenceDiagram`). Check them with `npx -y @mermaid-js/mermaid-cli@11` and regenerate their Mermaid Live links when they change.
