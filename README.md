# Battleship

Landon Holland's semester project for CS 457 (Computer Networks): a two-player Battleship game played in the console over TCP, written in Python. One server and two clients run on separate nodes in a CML multi-subnet topology: `LH-Client1` (Subnet A) and `LH-Client2` (Subnet B) reach `LH-Server` (Subnet C) through one router, `LH-R1`, which is their gateway, their DHCP server, and the DNS server that resolves `server.holland.edu`.

**Status:** Sprint 5, final submission. The game survives a degraded network (100 ms+ latency, jitter, and 5 to 10% packet loss in CML) and a player who drops mid-game: the server holds the game for 60 s and the player rejoins by running the client again with the same name.

## Video Walkthrough

**Video:** [Sprint 5 video walkthrough (YouTube)](https://youtu.be/LzFo8JAkAl8)

About 10 minutes, narrated in my own voice: about 5 minutes on the network (the topology, how packets flow through `LH-R1`, DHCP and DNS, and the Wireshark traces) and about 5 minutes of the game running in CML, including a player dropping mid-game and rejoining with nothing lost.

## Requirements

- Python 3.8 or newer, standard library only (no `pip install` needed).
- Linux, macOS, or Windows. In CML, the nodes are Alpine Linux (`sudo apk add python3 git`).
- For the CML deployment: the topology in [sprint4/sprint_4_topology.yaml](sprint4/sprint_4_topology.yaml) (router configuration included).

## Running It

Start the server, then one client per player.

```text
python3 server.py -p 5000                           # on LH-Server
python3 client.py -i server.holland.edu -p 5000     # on LH-Client1 and LH-Client2
```

On one machine, use `-i localhost` instead.

| Program | Flag | Required | Meaning |
| ------- | ---- | -------- | ------- |
| `server.py` | `-p PORT` | yes | TCP port to listen on, 1024 to 65535 (5000 in CML). The server binds `0.0.0.0`, every interface |
| `client.py` | `-i SERVER_HOSTNAME` | yes | The server's DNS name (`server.holland.edu` in CML), resolved through DNS. An IP address also works |
| `client.py` | `-p PORT` | yes | The server's TCP port |
| both | `-h` | no | Print the usage and exit |

**Playing:**

- Type a display name (1 to 20 letters, `a` to `z`). The first two players are seated as `Player_1` and `Player_2`. A 3rd client is turned away with `ROOM_FULL`.
- Place ships: type a start cell and `H` or `V` for each ship (`A1 H`), or `r` for a random fleet.
- Fire: type a cell such as `B7`. Both boards, the last shot, and the score (ships afloat, shots fired) are redrawn after every valid shot.
- `quit` at any prompt leaves the game. The opponent wins by forfeit.

**Dropping out and rejoining:** if a client stops mid-game (Ctrl+C, closed terminal, killed process, or network reset), the server keeps the game in memory for 60 s and tells the opponent. Run the client again with the **same display name** within 60 s and the game resumes with the same boards, scores, and turn. After 60 s the opponent wins by forfeit.

**Errors:** if `-i` cannot be resolved, the client prints a message about the router's DNS configuration and exits with status 1. A refused or unreachable connection is reported separately.

## Sprint 5 Deliverables (Final)

| Deliverable | What it covers |
| ----------- | -------------- |
| [Combined Report](sprint5/sprint_5_report.md) | Part A: the CML link impairment settings, the annotated Wireshark analysis of retransmissions, duplicate ACKs, and delays, and the disconnect and reconnect console logs. Part B: threads vs. selectors, the libraries used and why, and the project retrospective |
| [sprint_5_degraded_network.pcap](sprint5/sprint_5_degraded_network.pcap) | Gameplay captured on an impaired CML link |
| [sprint_5_reconnect.pcap](sprint5/sprint_5_reconnect.pcap) | Supporting capture: a player dropping and rejoining on the impaired link (FIN, `PLAYER_DISCONNECTED`, new handshake, `STATE_RESUME`) |
| Video walkthrough | See [Video Walkthrough](#video-walkthrough) above |
| Stateful reconnection | [server.py](server.py), [game.py](game.py), [client.py](client.py). Spec: blueprint #5 Reconnection, the `PLAYER_DISCONNECTED` and `STATE_RESUME` messages in #2, and the FSM's `WAITING_FOR_RECONNECT` state |

## Final Documentation Package

| Document | File |
| -------- | ---- |
| Statement of Work (Sprint 0) | [sprint_0_sow.md](sprint_0_sow.md) |
| Protocol Blueprint (Sprint 1) | [docs/sprint_1_protocol.md](docs/sprint_1_protocol.md) |
| FSM Specification (Sprint 1) | [docs/sprint_1_fsm.md](docs/sprint_1_fsm.md) |
| AI Prompts (Sprint 1, kept up to date) | [docs/ai_prompts.md](docs/ai_prompts.md) |
| Concurrency Design (Sprint 2) | [docs/sprint_2_concurrency.md](docs/sprint_2_concurrency.md) |
| Execution Log (Sprint 3) | [docs/sprint3_execution_log.md](docs/sprint3_execution_log.md) |
| Network Report (Sprint 4) | [sprint4/sprint_4_network_report.md](sprint4/sprint_4_network_report.md) |
| CML Topology (Sprint 4) | [sprint4/sprint_4_topology.yaml](sprint4/sprint_4_topology.yaml) |
| DNS Capture (Sprint 4) | [sprint4/sprint_4_dns_lookup.pcap](sprint4/sprint_4_dns_lookup.pcap) |
| Combined Report (Sprint 5) | [sprint5/sprint_5_report.md](sprint5/sprint_5_report.md) |

The protocol blueprint is the single source of truth. The other documents follow it.

## Sprint 4 Deliverables

| Deliverable | What it covers |
| ----------- | -------------- |
| [Network Verification Report](sprint4/sprint_4_network_report.md) | The topology screenshot and addressing table, the full `LH-R1` configuration, router outputs (`show ip interface brief`, `show ip route`, `show ip dhcp binding`, `show hosts`), the server's static address and route, both clients' DHCP leases, zero-loss pings and `nslookup` results, and the annotated DNS capture |
| [sprint_4_topology.yaml](sprint4/sprint_4_topology.yaml) | The CML lab export: `LH-R1`, `LH-Client1`, `LH-Client2`, `LH-Server`, and the External Connector, with `LH-R1`'s saved configuration |
| [sprint_4_dns_lookup.pcap](sprint4/sprint_4_dns_lookup.pcap) | `LH-Client1`'s DNS query to `LH-R1` on UDP port 53 and the response returning `192.168.20.100` |

## Sprint 3 Deliverables

| Deliverable | What it covers |
| ----------- | -------------- |
| [server.py](server.py) | Command line (`-h`, `-p`), the one-thread `selectors` event loop on `0.0.0.0` (concurrency #2), the socket side of every connection: accept, read, write, close, the 30 s connect timer |
| [client.py](client.py) | Command line (`-h`, `-i`, `-p`), DNS lookup with `socket.gaierror` handled, the console UI: fleet placement, both boards, turn status, scores, and the final result |
| [game.py](game.py) | The server state machine (FSM spec), each message's server handling (blueprint #2), board encoding (#4), game end, reconnection, and timers (#5) |
| [validate.py](validate.py) | The `MALFORMED` shape checks (blueprint #1, #2, #3) |
| [framing.py](framing.py) | The envelope (#1) and newline framing with the receiver algorithm (#6), shared by both programs |
| [Execution Log](docs/sprint3_execution_log.md) | Two clients and the server on localhost: 7 turns, rejected moves, a 3rd client turned away, a forfeit, then a second full game on the same server |

### Screenshots

The server and each client running in their own Command Prompt window on localhost, port 5000. Each player's keyboard input was typed by a small script, one line at a time, as each client window's first line says.

| Moment | Screenshots |
| ------ | ----------- |
| Game 1, after 5 shots: turn status, score line, rejected moves (`ALREADY_FIRED`, `INVALID_COORD`) | [Server](docs/screenshots/1-midgame-server.png), [Client 1 (alice)](docs/screenshots/1-midgame-alice.png), [Client 2 (bob)](docs/screenshots/1-midgame-bob.png) |
| Game 1 ends: bob quits, alice wins by forfeit, a 3rd client gets `ROOM_FULL`, the server runs `CLEANUP` | [Server](docs/screenshots/2-game1-end-server.png), [Client 1 (alice)](docs/screenshots/2-game1-end-alice.png), [Client 2 (bob)](docs/screenshots/2-game1-end-bob.png), [Client 3 (eve)](docs/screenshots/2-game1-end-eve.png) |
| Game 2 on the same server: a full game to `FLEET_DESTROYED` | [Server](docs/screenshots/3-game2-end-server.png), [Client 1 (carol)](docs/screenshots/3-game2-end-carol.png), [Client 2 (dave)](docs/screenshots/3-game2-end-dave.png) |
| Command line and DNS: `-h`, a bad port, a missing `-p`, an unresolvable hostname (exit 1), a refused connection | [CLI and DNS checks](docs/screenshots/3-game2-end-cli.png) |

## Sprint 2 Deliverable

| Deliverable | What it covers |
| ----------- | -------------- |
| [Concurrency Design](docs/sprint_2_concurrency.md) | The concurrency model (one-thread `selectors` event loop) and why, the full connection lifecycle with a socket state diagram and the event loop in code, multi-client capacity, the shared resources and why no locks are needed, how scores are stored and broadcast, the move, validation, and broadcast sequence diagram in Mermaid, and (Sprint 5) how reconnection fits the same loop |

## Sprint 1 Deliverables

| Deliverable | What it covers |
| ----------- | -------------- |
| [Protocol Blueprint](docs/sprint_1_protocol.md) | The message envelope, all 12 message types with field tables and sample JSON, error codes, board encoding, every way a game can end and reconnection, message framing with raw wire examples (back-to-back, fragmentation, coalescing) and the receiver algorithm, and connection termination |
| [FSM Specification](docs/sprint_1_fsm.md) | The server state machine as a Mermaid `stateDiagram-v2` diagram, what counts as a lost player, a state table, every edge case and failure path, and turn enforcement |
| [AI Prompts](docs/ai_prompts.md) | The standing system prompt that keeps Claude to the blueprint, and the constrained prompts used for each component |
| [Statement of Work](sprint_0_sow.md) | Game rules, scope, concurrency plan, and the CML topology and deployment plan |

## The Design at a Glance

- **Transport:** TCP on the port given with `-p` (5000 in the CML deployment). The client takes the server's hostname with `-i` (`server.holland.edu` on CML) and resolves it through DNS.
- **Messages:** one JSON object per message, UTF-8, ended by a single newline byte (`0x0A`).
- **Server:** one thread with a `selectors` event loop and non-blocking sockets, so no locks are needed (see [Concurrency Design](docs/sprint_2_concurrency.md)). It is the only authority on the game: clients keep no game state and only draw what the server sends. After every valid shot that does not end the game, both players get their own `STATE_UPDATE` in the same event-loop step.
- **Game flow:** both players connect, both place their fleets, then they take turns firing one shot at a time until one fleet is sunk. Every game ends the same way: the server sends `GAME_OVER` to each player it can still reach, closes both connections, and waits for the next two players.
- **Reconnection:** a dropped connection during placement or turns pauses the game for up to 60 s (FSM state `WAITING_FOR_RECONNECT`). The returning player's `CONNECT` with the same name gets the held seat back, and both players get `STATE_RESUME`.

## Repository Layout

```text
server.py                Game server (event loop, sockets, CLI)
client.py                Console client (CLI, DNS, UI, rejoin)
game.py                  Server state machine, game rules, reconnection
validate.py              MALFORMED shape checks
framing.py               Envelope and newline framing, shared by both
sprint_0_sow.md          Statement of Work
docs/                    Sprint 1 to 3 deliverables (protocol, FSM, AI prompts, concurrency, execution log)
sprint4/                 Sprint 4: network report, CML topology export, DNS capture
sprint5/                 Sprint 5: combined report, degraded network capture, screenshots
tools/wire_example.py    Checks the wire example in the protocol blueprint
github_link_LH.md        Link to this repository
```

## Checking the Docs

The raw wire example in the protocol blueprint (#6) was generated by a script, not typed by hand. To rebuild it and confirm the blueprint still matches it byte for byte, run this from the repository root (Python 3, standard library only):

```text
python tools/wire_example.py
```

It prints the stream and its byte table, and exits with an error if anything in the blueprint differs.

## AI Use

Claude (Claude Code) is the only AI tool used on this project. [AI Prompts](docs/ai_prompts.md) shows how it is held to the specification, and the Statement of Work (#4) describes the review process.
