# Sprint 5 Report: Link Degradation, Stateful Reconnection, and Architecture Retrospective

**Course:** CS 457
**Written by:** Landon Holland
**Server hostname:** `server.holland.edu` -> `192.168.20.100`, TCP port 5000

| Deliverable | File |
| ----------- | ---- |
| This report (Part A and Part B) | `sprint_5_report.md` |
| Degraded network capture | [sprint_5_degraded_network.pcap](sprint_5_degraded_network.pcap) |
| Video walkthrough | TO FILL (link to `sprint_5_video_walkthrough.mp4`) |
| Reconnection code | [server.py](../server.py), [game.py](../game.py), [client.py](../client.py) |
| Reconnection spec | [Protocol Blueprint](../docs/sprint_1_protocol.md) #5 Reconnection, `PLAYER_DISCONNECTED` and `STATE_RESUME` in #2; [FSM](../docs/sprint_1_fsm.md) `WAITING_FOR_RECONNECT` |

---

# Part A: Impairment and Stateful Reconnection Testing

## A.1 CML Link Condition Parameters

The impairment is on the link between `LH-R1` `Gi0/3` and `LH-Server` `eth0` (Subnet C). Every game packet between either client and the server crosses this link, so one impaired link degrades both players' connections at once.

| Parameter | Required | Set to |
| --------- | -------- | ------ |
| Latency | 100 ms to 250 ms RTT | TO FILL ms |
| Jitter | 20 ms | 20 ms |
| Packet loss | 5% to 10% | TO FILL % |

![CML Link Condition on the LH-R1 Gi0/3 to LH-Server link](screenshots/cml_link_condition.png)

**Checking the RTT from a client.** `ping` from `LH-Client1` to the server crosses the impaired link, so it shows the round trip time and loss the game sees:

```text
TO FILL: LH-Client1:~$ ping -c 20 192.168.20.100
```

![LH-Client1 ping across the impaired link](screenshots/client1_ping_impaired.png)

TO FILL: one sentence on the result, e.g. "The average RTT is X ms (it was about 3 ms without impairment in Sprint 4 #5.1), and N of 20 replies were lost."

---

## A.2 Wireshark Link Degradation Analysis

`sprint_5_degraded_network.pcap` was captured in CML on the same `LH-R1` `Gi0/3` to `LH-Server` link while two clients played under the impairment above. Display filter for the game traffic: `tcp.port == 5000`.

**What to expect from this game's traffic.** The game is a light, bursty TCP workload: a `MOVE` is 94 bytes and a `STATE_UPDATE` is about 550 bytes, so each turn is a handful of small segments with long idle gaps while players think. That shapes how TCP recovers from loss:

- **Retransmissions are mostly timeout or tail-loss-probe driven, not fast retransmit.** Fast retransmit needs 3 duplicate ACKs, which needs several segments in flight behind the lost one. With one small message per turn there usually is not one, so a lost segment is resent when the retransmission timer (RTO) or Linux's tail loss probe fires. On a 100 ms+ path the RTO is a few hundred ms, which is the stall a player feels.
- **Duplicate ACKs appear mostly after spurious retransmissions.** Jitter and the 100 ms+ delay make some ACKs arrive after the sender's timer already fired. The resent copy reaches a receiver that already has those bytes, and the receiver answers with a duplicate ACK (with a D-SACK block). Jitter can also reorder segments, which Wireshark flags as out-of-order.
- **The game is unaffected.** TCP delivers every byte in order, and the newline framing (blueprint #6) does not care how the bytes were grouped or how late they came. The only effect a player sees is delay.

### A.2.1 TCP Retransmissions (`tcp.analysis.retransmission`)

![Wireshark: tcp.analysis.retransmission](screenshots/wireshark_retransmissions.png)

| Packet | Time | Direction | What it shows |
| ------ | ---- | --------- | ------------- |
| TO FILL | TO FILL | e.g. `192.168.20.100:5000` -> `192.168.10.2` | The original segment carrying a `STATE_UPDATE` (Follow TCP Stream shows the JSON) |
| TO FILL | TO FILL | same | `[TCP Retransmission]` of the same sequence number, TO FILL ms later (the RTO) |

TO FILL: total count from the status bar with the filter applied ("Displayed: N"), and one sentence explaining which message was resent and why (the original or its ACK was dropped by the 5 to 10% loss).

### A.2.2 Duplicate ACKs and Out-of-Order Segments (`tcp.analysis.duplicate_ack`, `tcp.analysis.out_of_order`)

![Wireshark: tcp.analysis.duplicate_ack](screenshots/wireshark_duplicate_acks.png)

| Packet | Time | Direction | What it shows |
| ------ | ---- | --------- | ------------- |
| TO FILL | TO FILL | TO FILL | `[TCP Dup ACK N#1]`: the receiver repeats its last ACK number because it got bytes it already had, or a segment past a gap |
| TO FILL | TO FILL | TO FILL | The segment the dup ACK points back to (Wireshark's "This is a dup ACK to frame N" link) |

TO FILL: count, and one sentence per highlighted packet. If out-of-order segments were captured, add `tcp.analysis.out_of_order` to the filter and explain one.

### A.2.3 Timeouts and RTT Delays During Message Exchanges

![Wireshark: delta time and ACK RTT during a turn](screenshots/wireshark_rtt_delay.png)

Columns added: `frame.time_delta_displayed` (time since the previous shown packet) and `tcp.analysis.ack_rtt` (time from a segment to the ACK that covers it).

| Packet | Time | Message | Delta | ACK RTT | What it shows |
| ------ | ---- | ------- | ----- | ------- | ------------- |
| TO FILL | | `MOVE` from the client | | | |
| TO FILL | | `STATE_UPDATE` from the server | | TO FILL ms | About the configured RTT, compared with about 3 ms unimpaired in Sprint 4 |
| TO FILL | | Retransmission after a loss | TO FILL ms | | The gap is the retransmission timeout: the turn took this much longer for the player |

TO FILL: a short paragraph. Suggested points: the ACK RTT clusters around the configured latency, spread out by the 20 ms jitter; a turn with a lost segment takes one RTO longer; and the Statistics > TCP Stream Graphs > Round Trip Time graph (optional screenshot) shows the spread.

---

## A.3 Stateful Disconnect and Reconnect

How it works (blueprint #5 Reconnection, FSM `WAITING_FOR_RECONNECT`):

1. **State preservation.** When a seated player's socket drops during fleet placement or turns (`recv()` returns `b""`, or `ConnectionResetError`, `ConnectionAbortedError`, or `BrokenPipeError`), the server does not crash or end the game. It closes the dead socket, marks the player `TEMPORARILY_DISCONNECTED`, keeps the whole session in memory (both fleets, every shot, so every board and score, and `active_player`), pauses the 500 s timers, starts a 60 s grace timer, and sends the other player `PLAYER_DISCONNECTED`.
2. **Re-connection handshake.** The player runs `client.py` again and types the same display name. The server matches the name to the held seat, attaches the new socket to it with the same player ID, and sends `STATE_RESUME`.
3. **Resumption.** Both clients get `STATE_RESUME` with their own boards, the scores, and the active turn, and the game continues. If the player does not return in 60 s, the opponent wins by forfeit.

A deliberate `quit` still ends the game at once: the client sends `DISCONNECT`, which tells the server it was not a network problem. Ctrl+C sends no `DISCONNECT`, so it counts as a drop.

### A.3.1 CML Run (Under Impairment)

TO FILL: the server and client consoles from the CML run. The filled in sections below should show the drop, the held state with the countdown, and the resume.

**Client 1 (`LH-Client1`), stopped with Ctrl+C mid-game:**

```text
TO FILL
```

**Server (`LH-Server`): the drop is caught, the state is held, the countdown, the reconnection:**

```text
TO FILL
```

On the Alpine nodes, Ctrl+C makes the client exit normally, so its OS sends a FIN and the server logs `recv() returned b'' (EOF)` (#5 row 3). A killed process or a reset shows `caught ConnectionResetError` instead (#5 row 4). Both are handled the same way.

**Client 2 (`LH-Client2`), notified and resumed:**

```text
TO FILL
```

**Client 1 relaunched (`python3 client.py -i server.holland.edu -p 5000`), resumed with nothing lost:**

```text
TO FILL
```

![Server console during the drop and reconnection](screenshots/reconnect_server.png)

![Client 1 relaunched, STATE_RESUME](screenshots/reconnect_client1.png)

![Client 2 notified and resumed](screenshots/reconnect_client2.png)

### A.3.2 Scripted Verification Run (localhost)

Before CML, the feature was tested on localhost with the server and six client processes, with each player's input typed by a script (like the Sprint 3 execution log). Clients were stopped by killing the process, which on Windows reaches the server as a TCP RST, so the server logged `ConnectionResetError`. These are the real logs from that run.

**Server log, from the 6th shot to the end of game 1.** Player_1 (`alice`) is killed at her turn and rejoins after 3 s, is killed again while `bob` sits at his prompt (his shot during the pause is rejected, a 3rd client `eve` is turned away), rejoins, and is killed a 3rd time without coming back:

```text
[15:45:49] Player_2 fires at J3: MISS
[15:45:49] [FSM] EVALUATE_MOVE -> CHECK_WIN
[15:45:49] [FSM] CHECK_WIN -> PLAYER_TURN
[15:45:50] Player_1 dropped in PLAYER_TURN: caught ConnectionResetError
[15:45:50] closed connection Player_1
[15:45:50] [FSM] PLAYER_TURN -> WAITING_FOR_RECONNECT
[15:45:50] Player_1 is TEMPORARILY_DISCONNECTED. Seat held for 60 s, game state kept in memory (6 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:45:53] accepted connection from 127.0.0.1:60456
[15:45:53] Player_1 (alice) reconnected from 127.0.0.1:60456 after 3 s
[15:45:53] [FSM] WAITING_FOR_RECONNECT -> PLAYER_TURN
[15:45:53] STATE_RESUME to both players (6 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:45:53] [FSM] PLAYER_TURN -> EVALUATE_MOVE
[15:45:53] Player_1 fires at A4: MISS
[15:45:53] [FSM] EVALUATE_MOVE -> CHECK_WIN
[15:45:53] [FSM] CHECK_WIN -> PLAYER_TURN
[15:45:54] Player_1 dropped in PLAYER_TURN: caught ConnectionResetError
[15:45:54] closed connection Player_1
[15:45:54] [FSM] PLAYER_TURN -> WAITING_FOR_RECONNECT
[15:45:54] Player_1 is TEMPORARILY_DISCONNECTED. Seat held for 60 s, game state kept in memory (7 shots fired, ships afloat Player_1 5, Player_2 5, Player_2 to move)
[15:45:54] ERROR WRONG_PHASE -> Player_2
[15:45:54] accepted connection from 127.0.0.1:60457
[15:45:54] ERROR ROOM_FULL -> 127.0.0.1:60457
[15:45:54] closed connection 127.0.0.1:60457
[15:45:54] accepted connection from 127.0.0.1:60458
[15:45:54] Player_1 (alice) reconnected from 127.0.0.1:60458 after 0 s
[15:45:54] [FSM] WAITING_FOR_RECONNECT -> PLAYER_TURN
[15:45:54] STATE_RESUME to both players (7 shots fired, ships afloat Player_1 5, Player_2 5, Player_2 to move)
[15:45:54] [FSM] PLAYER_TURN -> EVALUATE_MOVE
[15:45:54] Player_2 fires at J4: MISS
[15:45:54] [FSM] EVALUATE_MOVE -> CHECK_WIN
[15:45:54] [FSM] CHECK_WIN -> PLAYER_TURN
[15:45:55] Player_1 dropped in PLAYER_TURN: caught ConnectionResetError
[15:45:55] closed connection Player_1
[15:45:55] [FSM] PLAYER_TURN -> WAITING_FOR_RECONNECT
[15:45:55] Player_1 is TEMPORARILY_DISCONNECTED. Seat held for 60 s, game state kept in memory (8 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:46:05] waiting for Player_1 to reconnect: 50 s left, state still held (8 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:46:15] waiting for Player_1 to reconnect: 40 s left, state still held (8 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:46:25] waiting for Player_1 to reconnect: 30 s left, state still held (8 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:46:35] waiting for Player_1 to reconnect: 20 s left, state still held (8 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:46:45] waiting for Player_1 to reconnect: 10 s left, state still held (8 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[15:46:55] Player_1 did not reconnect within 60 s
[15:46:55] [FSM] WAITING_FOR_RECONNECT -> GAME_OVER
[15:46:55] game over: winner Player_2, OPPONENT_DISCONNECTED
[15:46:55] closed connection Player_2
[15:46:55] [FSM] GAME_OVER -> CLEANUP
[15:46:55] [FSM] CLEANUP -> WAITING_FOR_PLAYERS
```

**Relaunched client (`alice`), first drop.** It never saw `LOBBY_WAIT` or `GAME_START`. Everything on screen came from one `STATE_RESUME`: the same ID, both boards with all 6 shots, the score, and the turn:

```text
Resolved localhost -> 127.0.0.1
Connected to localhost (127.0.0.1) on port 5077.
Your display name (1 to 20 letters a-z, the same name rejoins a game you dropped out of): alice

=== RESUMED: you are Player_1 again, vs bob (Player_2). Nothing was lost. ===

==============================================================
bob fired at J3: MISS
Your fleet (alice)                   Your shots at bob
    1  2  3  4  5  6  7  8  9 10         1  2  3  4  5  6  7  8  9 10
 A  .  .  .  .  .  .  S  S  .  .      A  O  X  O  .  .  .  .  .  .  .
 B  .  .  .  .  .  .  S  S  S  S      B  .  .  .  .  .  .  .  .  .  .
 C  .  .  .  .  .  .  .  .  .  .      C  .  .  .  .  .  .  .  .  .  .
 D  S  S  S  .  .  .  .  .  S  .      D  .  .  .  .  .  .  .  .  .  .
 E  .  .  .  .  .  .  S  .  S  .      E  .  .  .  .  .  .  .  .  .  .
 F  .  .  .  .  .  .  S  .  S  .      F  .  .  .  .  .  .  .  .  .  .
 G  .  .  .  .  .  .  S  .  .  .      G  .  .  .  .  .  .  .  .  .  .
 H  .  .  .  .  .  .  S  .  .  .      H  .  .  .  .  .  .  .  .  .  .
 I  .  .  .  .  .  .  S  .  .  .      I  .  .  .  .  .  .  .  .  .  .
 J  O  O  O  .  .  .  .  .  .  .      J  .  .  .  .  .  .  .  .  .  .
S ship   X hit   # sunk   O miss   . water / not fired at
Score: ships afloat: you 5, bob 5  |  shots fired this game: 6
>>> Your Turn <<<
Fire at (e.g. B7, or quit): A4
```

**The other player (`bob`) through both drops.** At the second drop he was at his prompt, and he fired during the pause. The shot was rejected without using his turn, and he was asked again after the resume:

```text
[!] alice (Player_1) lost their connection. The server is holding the game for 60 s while they reconnect...

=== alice reconnected. The game resumes. ===
...
>>> Your Turn <<<
Fire at (e.g. B7, or quit): J4

[!] alice (Player_1) lost their connection. The server is holding the game for 60 s while they reconnect...
[server] WRONG_PHASE: The game is paused while Player_1 reconnects. You will be asked again when it resumes.

=== alice reconnected. The game resumes. ===
...
>>> Your Turn <<<
Fire at (e.g. B7, or quit): J4
```

**A drop during fleet placement** (game 2, same server). `carol` placed her fleet, `dave` was killed before placing his, rejoined, and was asked for his fleet again. Then a typed `quit` ended the game at once, because a deliberate quit is not held:

```text
[15:46:55] Player_1 fleet accepted
[15:46:56] Player_2 dropped in FLEET_PLACEMENT: caught ConnectionResetError
[15:46:56] closed connection Player_2
[15:46:56] [FSM] FLEET_PLACEMENT -> WAITING_FOR_RECONNECT
[15:46:56] Player_2 is TEMPORARILY_DISCONNECTED. Seat held for 60 s, game state kept in memory (fleet placement, fleets placed: 1 of 2)
[15:46:56] accepted connection from 127.0.0.1:60462
[15:46:56] Player_2 (dave) reconnected from 127.0.0.1:60462 after 0 s
[15:46:56] [FSM] WAITING_FOR_RECONNECT -> FLEET_PLACEMENT
[15:46:56] STATE_RESUME to both players (fleet placement, fleets placed: 1 of 2)
[15:46:56] Player_2 fleet accepted
[15:46:56] [FSM] FLEET_PLACEMENT -> PLAYER_TURN
[15:46:56] Player_1 sent DISCONNECT
[15:46:56] closed connection Player_1
[15:46:56] Player_1 lost in PLAYER_TURN
[15:46:56] [FSM] PLAYER_TURN -> GAME_OVER
[15:46:56] game over: winner Player_2, OPPONENT_DISCONNECTED
```

| Check | Result |
| ----- | ------ |
| Server enters `WAITING_FOR_RECONNECT` on an abrupt drop instead of ending the game | Pass |
| The relaunched client gets the same ID and all 6 shots back | Pass |
| The relaunched client is prompted, since it was its turn | Pass |
| A shot fired during the pause is rejected and does not count as fired | Pass |
| A 3rd client with another name gets `ROOM_FULL` during the pause | Pass |
| The server logs a countdown, then forfeits the game at 60 s | Pass |
| A typed `quit` is still a graceful quit: no seat held | Pass |

---

# Part B: Architectural Choices and Project Retrospective

## B.1 Concurrency Model: `selectors` Instead of Threads

The server is one thread running one `selectors.DefaultSelector` event loop over non-blocking sockets (concurrency design #1, #2.6). The client is a plain blocking program, because it only ever serves one person at one keyboard.

**Why.** Battleship is turn based: two players, one shot at a time, a few hundred bytes per turn. There is no CPU-heavy work to spread across cores, so threads would add no speed. What the server does need is for one authoritative game state to be changed safely by two players' sockets and several timers. A single thread gives that by construction: every handler runs to completion before the next one starts, so the check "is it this player's turn?" and the change "fire the shot, flip the turn" can never be split by another player's message.

### B.1.1 Trade-offs

| Factor | Thread per client | One-thread `selectors` loop (chosen) |
| ------ | ----------------- | ------------------------------------ |
| **Resource overhead** | One OS thread, with its own stack, per connection, plus a timer thread or `settimeout` on every socket | One thread for everything. Per connection only a small object with two buffers capped at 64 KB each (concurrency #2.7) |
| **Context switching** | The OS switches between threads at any instruction, including in the middle of game logic | None between handlers. The only wait is `select()`, and a handler never gives up control partway through |
| **Synchronization primitives** | A `threading.Lock` around the game state, a lock per socket so two `sendall` calls cannot interleave bytes mid-frame, possibly a `queue.Queue` per client for outgoing messages, and a lock order rule to avoid deadlock | None. One thread means no data races. Outgoing frames are appended whole to a per-connection send buffer and written only by the loop, so frames can never mix (concurrency #3) |
| **State isolation** | Each thread has its own stack, but the game session is shared and must be protected everywhere it is touched | Each connection's buffers live on its own selector key (`key.data`). The game session is touched only by the loop thread, so it needs no protection |
| **Timers** | A blocked `recv()` cannot check a deadline, so it needs `settimeout` or a separate timer thread touching the session | `select(timeout=1.0)` wakes the loop every second to check all five timers in the same thread |
| **Scalability** | Thread count grows with clients. Fine for 2, wasteful at thousands | `EpollSelector` on the Linux CML nodes scales to thousands of idle sockets. The limit is that one slow handler stalls everyone, which is why no handler may block |
| **Failure mode** | Races and deadlocks that show up rarely and are hard to reproduce | A handler that blocks freezes the whole server. That is avoided by a hard rule: no `sendall`, no `settimeout`, no `sleep`, no blocking call in the server |

**What it cost.** The code is more explicit than the threaded version would be. Partial reads and partial writes have to be handled by hand (the receive buffer and the receiver algorithm in blueprint #6, the send buffer in #5), and every place a socket can fail has to be named (#7). In a threaded server, `sendall` and a blocking `recv` loop hide all of that.

**How Sprint 5 confirmed the choice.** Reconnection moves a player's seat from a dead socket to a new one. In the event loop, that handoff happens inside one handler call, so nothing can run in between (concurrency #2.8). With threads, the dead client's thread (still unwinding its failed `recv()`) and the new client's thread (handling `CONNECT`) would touch the same seat at the same time, and the handoff would need a lock and careful ordering. Under impairment the choice held up too: a client whose bytes arrive slowly or in pieces only leaves a partial frame in its own receive buffer and never delays the other player.

## B.2 Library Choices and Rationale

Standard library only, by design: nothing to install on the Alpine nodes beyond `python3`, and every behavior is traceable to code I can explain.

| Library | Used in | What it does here | Why this one |
| ------- | ------- | ----------------- | ------------ |
| `socket` | `server.py`, `client.py` | TCP sockets: `bind`, `listen`, `accept`, `connect`, `recv`, `send`; `gethostbyname` for DNS; `SO_REUSEADDR` | The direct interface to the OS TCP stack, which the course is about. `gethostbyname` asks the resolver configured by DHCP, so the client really uses `LH-R1`'s DNS |
| `selectors` | `server.py` | `DefaultSelector` event loop over the listening socket and every client socket | Picks the best mechanism per OS (`epoll` on the Linux nodes) behind one API. Higher level than raw `select`, and the `data` field on each key holds that connection's buffers |
| `select` | `client.py` | Waits on the client's one socket with a 0.5 s timeout | Lets Ctrl+C interrupt the client on Windows, where a blocking `recv()` does not wake for it |
| `json` | `framing.py` | `json.dumps(..., separators=(",", ":"))` and `json.loads` for every message | Human readable in Wireshark's Follow TCP Stream, and `json.dumps` escapes newlines in strings, which is what makes newline framing safe (blueprint #6) |
| `argparse` | `server.py`, `client.py` | `-p`, `-i`, `-h`, with a custom type that checks the port range | Standard usage and error messages for free, and a bad port is rejected before any socket is opened |
| `time` | `framing.py`, `game.py`, `server.py` | `time.time()` for the envelope `timestamp`; `time.monotonic()` for every timer | `monotonic()` cannot jump when the system clock changes, so timers are never thrown off by a clock change. The client controls `timestamp`, so the server never trusts it for deadlines |
| `math` | `game.py` | `math.ceil` for the 10 s countdown steps in the grace timer log | Added in Sprint 5. The simplest way to log each 10 s step exactly once even if a loop pass runs a little late |
| `re` | `validate.py`, `client.py` | `NAME_PATTERN` for `display_name` (`[a-z]{1,20}`) | One precise rule shared by the server's check and the client's prompt. Limiting names to `a` to `z` also keeps the wire plain ASCII |
| `sys` | `server.py`, `client.py` | `sys.exit(1)` on a failed DNS lookup or bind; `sys.stdin.isatty()` | Clean exit codes instead of tracebacks |
| `collections.deque` | `client.py` | Messages that arrived together in one `recv()` and have not been handled yet | O(1) pops from the front. Coalesced messages are handled in arrival order (blueprint #6, Coalescing) |
| `random`, `string` | `client.py` | Random fleet placement (`r`); parsing `B7` | Convenience for the player. The server checks every layout anyway |
| `pathlib` | `tools/wire_example.py` | Finds the blueprint relative to the script | Not part of the game. Used by the doc check |

**Not used, on purpose:** `threading` and `asyncio` (B.1), `socketserver` (it hides the event loop and defaults to a thread or process per client), `pickle` (unsafe to load from the network, and not readable in Wireshark), and any third-party package.

## B.3 Project Retrospective

### What Went Right

- **Spec first, code second.** The protocol blueprint was finished in Sprint 1 and treated as the single source of truth, and every later change (the 10 s and 30 s timers in Sprint 2, `-p`/`-i` in Sprint 3, reconnection in Sprint 5) was written into the spec before the code. When the code was written in Sprint 3, there were almost no design questions left, and the FSM, concurrency design, and code agree.
- **A protocol that is easy to read and hard to break.** Newline-delimited compact JSON with one fixed 4-field envelope shows up in Wireshark as one readable line per message. Strict shape checks (`MALFORMED` before any game rule, `type(value) is int`, player IDs checked against the socket) mean a bad message never changes state.
- **The server is the only authority.** Clients keep no game state and only draw what they are sent. That is what made reconnection easy: a brand new client process needs nothing but one `STATE_RESUME`, because it never had any state to lose.
- **Storing the minimum.** The server stores only each fleet and each player's list of shots, and computes every board, count, and score from them when a message is built. There is nothing to keep in sync, and holding a game for a reconnect means holding two small dictionaries.
- **Every failure mode named.** EOF, reset, abort, broken pipe, silent drop, oversized frame, and a client that stops reading each have a defined outcome (blueprint #5, #7), so the server never crashed during testing, and a bad client can only end its own game.
- **The network deployment worked as designed.** One router acting as gateway, DHCP server, and authoritative DNS for `server.holland.edu` kept the topology simple, and the client resolving the name through DNS (never a hardcoded IP) meant the same command works on both client subnets.
- **Checks generated from real code.** The wire example, the `STATE_RESUME` example, and the scores in the blueprint were generated by running the real framing and game code, so the docs cannot drift from the code without a script failing.

### What Could Be Improved

- **Reconnection should have been in the design from the start.** I dropped automatic reconnects in Sprint 1 as too complex. Adding it in Sprint 5 meant changing the blueprint, the FSM, the concurrency design, and three source files late in the project. It fit cleanly only because the server was already authoritative. If I started again, the lost-player design would have had a "held" state from Sprint 1.
- **Rejoining by display name is weak identity.** Anyone who types the held player's name within 60 s takes the seat. It was the simplest way to meet the requirement (the client re-runs with only `-i` and `-p`), but a random resume token sent in `LOBBY_WAIT` and saved by the client, or typed back in, would close that gap.
- **A drop the server has not noticed yet blocks the rejoin.** If the old connection dies silently (a cut link, no FIN or RST), the server still thinks the player is connected, so the returning player's `CONNECT` gets `ROOM_FULL` until the 500 s timer notices. TCP keepalive or an application heartbeat would detect a dead peer within seconds, and a resume token would let the new connection safely replace the old one at once.
- **Turns feel slow on a lossy link.** Under 5 to 10% loss, a lost segment waits for the retransmission timer, a few hundred ms on this path. The game is correct, but it stalls. Setting `TCP_NODELAY` would stop Nagle's algorithm from holding a small message behind an unacknowledged one, but nothing at the application level can speed up TCP's recovery from the loss itself. Real games often use UDP with their own acknowledgements to avoid waiting on a lost packet, which would be a big redesign and not worth it for a turn-based game.
- **The client is sequential.** It blocks in `input()`, so a `PLAYER_DISCONNECTED` that arrives while the player is typing a shot is only shown after they press Enter. A client using `selectors` on both the socket and stdin (Linux) would show it right away. I kept the client simple because it serves one person.
- **One game at a time.** The server has exactly two seats. Supporting several rooms would mean a dictionary of sessions keyed by room and a lobby protocol. The event loop itself would not change.
- **More automated tests.** The checks this semester were real and scripted, but they live partly in one-off scripts. A `unittest` suite for `framing.py`, `validate.py`, and `game.py` (with fake connections, as in the Sprint 3 checks) would have caught regressions faster.
- **Unhandled exceptions.** An unexpected exception inside a handler (a bug) still crashes `run()` and ends both players' game. Catching it per event and treating that one connection as lost would contain a bug to one player.
