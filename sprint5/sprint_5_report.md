# Sprint 5 Report: Link Degradation, Stateful Reconnection, and Architecture Retrospective

**Server hostname:** `server.holland.edu` -> `192.168.20.100`, TCP port 5000

| Deliverable(s) | File(s) |
| ----------- | ---- |
| This report (Part A and Part B) | `sprint_5_report.md` |
| Degraded network capture | [sprint_5_degraded_network.pcap](sprint_5_degraded_network.pcap) |
| Reconnection capture (supporting, also impaired) | [sprint_5_reconnect.pcap](sprint_5_reconnect.pcap) |
| Video walkthrough | [YouTube: Sprint 5 video walkthrough](https://youtu.be/LzFo8JAkAl8) |
| Reconnection code | [server.py](../server.py), [game.py](../game.py), [client.py](../client.py) |
| Reconnection spec | [Protocol Blueprint](../docs/sprint_1_protocol.md) #5 Reconnection, `PLAYER_DISCONNECTED` and `STATE_RESUME` in #2; [FSM](../docs/sprint_1_fsm.md) `WAITING_FOR_RECONNECT` |

---

# Part A: Impairment and Stateful Reconnection Testing

## A.0 CML Network Topology

![CML Network Topology showing LH-Client1 and LH-Client2 (players alice and bobert), LH-R1 (network router), and LH-Server (game server)](screenshots/cml_network_topology.png)
Figure 1: CML Network Topology showing LH-Client1 and LH-Client2 (players alice and bobert), LH-R1 (network router), and LH-Server (game server)

## A.1 CML Link Condition Parameters

The impairment is on the link between `LH-R1` `Gi0/3` and `LH-Server` `eth0`. Every game packet between the client and the server crosses this link, so one impaired link will degrade both player connections at once.

|  | Condition | Set to |
| --------- | -------- | ------ |
| Latency | 100 ms to 250 ms RTT | 60 ms each way, measured RTT 93 to 137 ms (avg 114 ms) |
| Jitter | 20 ms | 20 ms |
| Packet loss | 5% to 10% | 10% |
| Bandwidth | | 0 (no limit) |

![CML Link Condition on the LH-R1 Gi0/3 to LH-Server link](screenshots/cml_link_condition.png)
Figure 2: CML Link Condition on the LH-R1 Gi0/3 to LH-Server link

**Checking the RTT from a client.** `ping` from `LH-Client1` to the server crosses the impaired link, so it shows the round trip time and loss the game sees:

```text
lh-c1:~/battleship$ ping -c 20 192.168.20.100
PING 192.168.20.100 (192.168.20.100): 56 data bytes
64 bytes from 192.168.20.100: seq=0 ttl=42 time=93.437 ms
64 bytes from 192.168.20.100: seq=1 ttl=42 time=120.511 ms
64 bytes from 192.168.20.100: seq=2 ttl=42 time=113.256 ms
64 bytes from 192.168.20.100: seq=3 ttl=42 time=98.518 ms
64 bytes from 192.168.20.100: seq=4 ttl=42 time=124.354 ms
64 bytes from 192.168.20.100: seq=5 ttl=42 time=105.688 ms
64 bytes from 192.168.20.100: seq=8 ttl=42 time=127.830 ms
64 bytes from 192.168.20.100: seq=9 ttl=42 time=114.891 ms
64 bytes from 192.168.20.100: seq=10 ttl=42 time=110.755 ms
64 bytes from 192.168.20.100: seq=11 ttl=42 time=122.016 ms
64 bytes from 192.168.20.100: seq=13 ttl=42 time=122.145 ms
64 bytes from 192.168.20.100: seq=15 ttl=42 time=117.128 ms
64 bytes from 192.168.20.100: seq=16 ttl=42 time=93.403 ms
64 bytes from 192.168.20.100: seq=17 ttl=42 time=109.260 ms
64 bytes from 192.168.20.100: seq=18 ttl=42 time=121.536 ms
64 bytes from 192.168.20.100: seq=19 ttl=42 time=136.558 ms

--- 192.168.20.100 ping statistics ---
20 packets transmitted, 16 packets received, 20% packet loss
round-trip min/avg/max = 93.403/114.455/136.558 ms
```

![LH-Client1 ping across the impaired link](screenshots/client1_ping_impaired.png)
Figure 3: LH-Client1 ping across the impaired link

**Ping results**

- **Latency is applied in each direction.** A 60 ms setting gave an average RTT of 114 ms, so CML adds the delay once on the way to the server and once on the way back (60 + 60 = 120 ms, minus a little for the 20 ms jitter averaging out). Without impairment the same ping averaged about 3 to 6 ms (Sprint 4 #5.1).
- **Jitter influences the RTT.** The replies range from 93 ms to 137 ms.
- **Loss compounds over a round trip.** 4 of 20 replies were lost (seq 6, 7, 12, 14), which is 20%. A ping is lost if either the request or the reply is dropped, and with 10% loss each way that happens with probability 1 - 0.9 x 0.9 = 19%. A TCP segment and its ACK are exposed in the same way.

---

## A.2 Wireshark Link Degradation Analysis

`sprint_5_degraded_network.pcap` was captured in CML on the same `LH-R1` `Gi0/3` to `LH-Server` link while two clients played under the impairment above. Display filter for the game traffic: `tcp.port == 5000`.

**What to expect from this game's traffic.** The game is a light, bursty TCP workload: a `MOVE` is 94 bytes and a `STATE_UPDATE` is about 550 bytes, so each turn is a handful of small segments with long idle gaps while players think. That shapes how TCP recovers from loss:

- **Retransmissions are mostly timeout or tail-loss-probe driven, not fast retransmit.** Fast retransmit needs 3 duplicate ACKs, which needs several segments in flight behind the lost one. With one small message per turn there usually is not one, so a lost segment is resent when the retransmission timer (RTO) or Linux's tail loss probe fires. On a 100 ms+ path the RTO is a few hundred ms, which is the stall a player feels.
- **Duplicate ACKs appear mostly after spurious retransmissions.** Jitter and the 100 ms+ delay make some ACKs arrive after the sender's timer already fired. The resent copy reaches a receiver that already has those bytes, and the receiver answers with a duplicate ACK (with a D-SACK block). Jitter can also reorder segments, which Wireshark flags as out-of-order.
- **The game is unaffected.** TCP delivers every byte in order, and the newline framing (blueprint #6) does not care how the bytes were grouped or how late they came. The only effect a player sees is delay.

### What is in the capture

83 s, 695 packets, 671 of them game traffic on port 5000: three games between `alice` (`LH-Client1`, `192.168.10.2`) and `bobert` (`LH-Client2`, `192.168.11.2`), with two drops and reconnections during play.

To get enough traffic for loss to show up, each player's keyboard input was typed by a shell pipeline, as in the Sprint 3 execution log: `bobert` placed his fleet in rows A to E, and `alice` fired at those cells (with one repeated cell and one off-board cell, which show up as `ALREADY_FIRED` and `INVALID_COORD`), so a game takes about 33 shots instead of 100 or more. The game, the server, and the network are unchanged. Only the typing is automated.

| Time (s) | TCP streams | What happened |
| -------- | ----------- | ------------- |
| 0 to 18 | 0, 1 | Game 1: `alice` sinks `bobert`'s fleet, `GAME_OVER` (`FLEET_DESTROYED`) |
| 32 to 60 | 2, 3, then 4 | Game 2: `alice` drops at 41.95 s (Ctrl+C, FIN in frame 289), rejoins on a new connection (stream 4, SYN in frame 300), gets `STATE_RESUME` in frame 307, and wins at 60.5 s |
| 64 to 79 | 5, 6, then 7 | Game 3: `bobert` drops at 71.40 s (FIN, frame 544), rejoins (stream 7, SYN in frame 556), and both players get `STATE_RESUME` (frames 563, 564). `alice`'s scripted input had spent one move on a `WRONG_PHASE` during the pause, so it ran out one shot short of winning. Running out of input counts as typing `quit`, so her client sent `DISCONNECT` (frame 683) and `bobert` won by forfeit (frame 688): #5 row 2, working as specified |

Wireshark's TCP analysis over the whole capture:

| Display filter | Count | Meaning here |
| -------------- | ----- | ------------ |
| `tcp.analysis.retransmission` | **22** | Segments sent again after a loss (one is also flagged spurious: the original had arrived) |
| `tcp.analysis.duplicate_ack` | **14** | ACKs that repeat the previous ACK number: the receiver is missing bytes, or got bytes it already had |
| `tcp.analysis.out_of_order` | **6** | Segments that arrived with a lower sequence number than one already seen, mostly retransmissions filling a gap |
| `tcp.analysis.lost_segment` | **13** | "Previous segment not captured": a gap in the sequence numbers where a segment was dropped |
| `tcp.options.sack.dsack` | **11** | ACKs carrying a D-SACK block: the receiver telling the sender it got the same bytes twice |
| `tcp.analysis.fast_retransmission` | 0 | As expected for this traffic: never 3 dup ACKs in a row (see above) |

### A.2.1 TCP Retransmissions (`tcp.analysis.retransmission`)

![Wireshark: a lost segment (frame 32, previous segment not captured), the duplicate ACK it causes (frame 33), and the retransmission of the lost FLEET_ACCEPTED + STATE_UPDATE (frame 34)](screenshots/wireshark_retransmissions.png)
Figure 4: Wireshark: a lost segment (frame 32, previous segment not captured), the duplicate ACK it causes (frame 33), and the retransmission of the lost FLEET_ACCEPTED + STATE_UPDATE (frame 34)

The clearest one is the first, at the very start of game 1 on `bobert`'s connection (stream 1). After both fleets were placed, the server wrote `FLEET_ACCEPTED` and the first `STATE_UPDATE` to `bobert` in one step (the coalesced 591 bytes from blueprint #6, Coalescing), then the `STATE_UPDATE` after `alice`'s first shot:

| Frame | Time (s) | Direction | Seq | Len | What it shows |
| ----- | -------- | --------- | --- | --- | ------------- |
| (not captured) | about 7.3 | server -> `bobert` | 419 | 591 | `FLEET_ACCEPTED` + `STATE_UPDATE`, dropped by the impairment |
| 32 | 7.585 | server -> `bobert` | 1010 | 549 | The next `STATE_UPDATE` (after `alice` fired at A1). Wireshark flags `[TCP Previous segment not captured]`: bytes 419 to 1009 are missing |
| 33 | 7.635 | `bobert` -> server | | 0 | `[TCP Dup ACK 21#1]`: `bobert` still acknowledges only up to 419, with a SACK block 1010-1559 saying "I have the segment after the gap" |
| 34 | 8.010 | server -> `bobert` | 419 | 591 | **`[TCP Retransmission]`** of the lost 591 bytes. Wireshark gives its RTO as 424.6 ms, measured from frame 32, the last segment it saw before the resend (the original itself was never captured, so its exact send time is unknown). Follow TCP Stream shows it is `FLEET_ACCEPTED` then `STATE_UPDATE` |

So for 425 ms, `bobert`'s client had the second `STATE_UPDATE` in its OS buffer but could not see it: TCP holds back bytes after a gap until the gap is filled. Once frame 34 arrived, the client got all three messages in order, and the game went on as if nothing happened. Most of the other 21 retransmissions follow the same pattern, with Wireshark RTO values of 300 to 450 ms.

### A.2.2 Duplicate ACKs and Out-of-Order Segments (`tcp.analysis.duplicate_ack`, `tcp.analysis.out_of_order`)

![Wireshark: duplicate ACKs (frames 33 and 247, with the SACK block of 247 expanded) and the out-of-order segment that fills the gap (frame 248). 20 packets match: 14 duplicate ACKs and 6 out-of-order](screenshots/wireshark_duplicate_acks.png)
Figure 5: Wireshark: duplicate ACKs (frames 33 and 247, with the SACK block of 247 expanded) and the out-of-order segment that fills the gap (frame 248). 20 packets match: 14 duplicate ACKs and 6 out-of-order

| Frame | Time (s) | Direction | What it shows |
| ----- | -------- | --------- | ------------- |
| 33 | 7.635 | `bobert` -> server | `[TCP Dup ACK 21#1]`, from A.2.1: a duplicate of the ACK in frame 21 (ack 419), because the segment at 419 was lost and a later one (1010) arrived. Its SACK block (1010-1559) names exactly what arrived past the gap |
| 247 | 38.315 | `alice` -> server | `[TCP Dup ACK 236#1]` on `alice`'s game 2 connection (stream 2): the same situation on a different player's connection, with SACK 1561-2111 |
| 248 | 38.378 | server -> `alice` | `[TCP Out-Of-Order]`: the missing segment (seq 1012, a 549-byte `STATE_UPDATE`) arriving after the later one, filling the gap the dup ACK in frame 247 reported |
| 546, 547 | 71.447, 71.486 | server -> `bobert` | `[TCP Dup ACK 536#1]` and `[TCP Dup ACK 536#2]`: two duplicates in a row, during `bobert`'s drop in game 3. His client's FIN arrived before his last `MOVE` (the `MOVE` was lost and resent in frame 548), so the server kept acknowledging only up to the gap |
| 296 | 42.399 | `bobert` -> server | `[TCP Dup ACK 290#1]`: `bobert` is missing the `PLAYER_DISCONNECTED` (bytes 5960 to 6091) but has the `WRONG_PHASE` `ERROR` after it (SACK 6092-6312). This is the start of the timeout sequence in A.2.3 |

**Why no fast retransmit.** Fast retransmit needs 3 duplicate ACKs, so 3 segments sent after the lost one. The most this game ever had in flight behind a lost segment was 1 or 2 (a `STATE_UPDATE` plus a `PLAYER_DISCONNECTED` or `ERROR`), so every recovery here waited for the retransmission timer. Frames 546 and 547 (`#1`, `#2`) are as close as it got.

**What TCP did for the game in frame 548.** `bobert`'s last `MOVE` was lost, and his FIN went out after it. The server's TCP would not hand the FIN (EOF) to the game until the `MOVE` was retransmitted and delivered, so the server handled the shot first and the drop second, in the same order the client sent them. In-order delivery kept the game logic right even under loss.

### A.2.3 Timeouts and RTT Delays During Message Exchanges

![Wireshark: PLAYER_DISCONNECTED retransmitted with exponential backoff (frames 297 to 312) and finally ACKed after 5.02 s (frame 313)](screenshots/wireshark_rtt_delay.png)
Figure 6: Wireshark: PLAYER_DISCONNECTED retransmitted with exponential backoff (frames 297 to 312) and finally ACKed after 5.02 s (frame 313)

Columns added: `frame.time_delta_displayed` (time since the previous shown packet), `tcp.analysis.ack_rtt` (time from a segment to the ACK that covers it), and `tcp.analysis.rto` (Wireshark's RTO: time from the last new segment it saw on that connection to the retransmission; here that is frame 294, since the original was not captured). Filter: `tcp.stream eq 3 && frame.number >= 286 && frame.number <= 319`.

**Normal RTT.** Over the whole capture, 391 ACKs give an ACK RTT of 41 ms minimum, **67 ms median**, and 91 ms at the 90th percentile. That is about half of ping's 114 ms in A.1 because Wireshark measures from the capture point, and the tap sits partway along the impaired link, so each measured round trip crosses only one of the two 60 ms delays. Either way it is 10 to 20 times the unimpaired RTT from Sprint 4 (3 to 6 ms), and the 20 ms jitter shows as the spread between minimum and 90th percentile.

**A timeout with exponential backoff.** When `alice` dropped in game 2, the server sent `bobert` a `PLAYER_DISCONNECTED`, and it took 5 s to get through:

| Frame | Time (s) | Direction | Seq | What it shows |
| ----- | -------- | --------- | --- | ------------- |
| (not captured) | about 42.1 | server -> `bobert` | 5960 | `PLAYER_DISCONNECTED` (132 bytes), dropped. Frame 293 is flagged `[TCP Previous segment not captured]` |
| 294 | 42.346 | server -> `bobert` | 6092 | `ERROR` (`WRONG_PHASE`, "The game is paused while Player_1 reconnects"), the reply to the shot `bobert`'s script fired during the pause |
| 296 | 42.399 | `bobert` -> server | | Dup ACK: has 6092-6312 (the `ERROR`), still missing 5960 |
| 297 | 42.453 | server -> `bobert` | 5960 | 1st resend of `PLAYER_DISCONNECTED` |
| 302 | 43.478 | server -> `bobert` | 5960 | **`[TCP Retransmission]`**, RTO 1.13 s (from frame 294) |
| 309 | 44.752 | server -> `bobert` | 5960 | **`[TCP Retransmission]`**, RTO 2.41 s (from frame 294) |
| 312 | 47.317 | server -> `bobert` | 5960 | **`[TCP Retransmission]`**, RTO 4.97 s (from frame 294) |
| 313 | 47.370 | `bobert` -> server | | ACK of everything up to 6312, with a D-SACK for 5960-6091 (he had received one of the copies before, but its ACK was lost). ACK RTT **5.02 s**, the longest in the capture |
| 314 | 49.108 | server -> `bobert` | 6312 | `bobert`'s `STATE_RESUME` (829 bytes) |

The gaps between the resends roughly double (1.0 s, 1.3 s, 2.6 s): this is TCP's exponential backoff, where every timeout without an ACK doubles the retransmission timer so a congested or broken path is not flooded. Here it was bad luck at 10% loss: the original, then copies or their ACKs, were dropped several times in a row.

**What this meant for the game.** `alice` had already rejoined and received her `STATE_RESUME` at 44.01 s (frame 307), but `bobert`'s `STATE_RESUME` could not be delivered ahead of the stuck `PLAYER_DISCONNECTED`, since TCP delivers bytes in order. It reached the wire at 49.11 s (frame 314), 5 s after `alice`'s, and `bobert`'s next `MOVE` followed 0.14 s later (frame 316). The game state was never at risk: the server had already moved on, and the client simply saw both messages late, in the right order. This head-of-line blocking is the cost of using TCP, and is discussed in Part B.3.

---

## A.3 Stateful Disconnect and Reconnect

How it works (blueprint #5 Reconnection, FSM `WAITING_FOR_RECONNECT`):

1. **State preservation.** When a seated player's socket drops during fleet placement or turns (`recv()` returns `b""`, or `ConnectionResetError`, `ConnectionAbortedError`, or `BrokenPipeError`), the server does not crash or end the game. It closes the dead socket, marks the player `TEMPORARILY_DISCONNECTED`, keeps the whole session in memory (both fleets, every shot, so every board and score, and `active_player`), pauses the 500 s timers, starts a 60 s grace timer, and sends the other player `PLAYER_DISCONNECTED`.
2. **Re-connection handshake.** The player runs `client.py` again and types the same display name. The server matches the name to the held seat, attaches the new socket to it with the same player ID, and sends `STATE_RESUME`.
3. **Resumption.** Both clients get `STATE_RESUME` with their own boards, the scores, and the active turn, and the game continues. If the player does not return in 60 s, the opponent wins by forfeit.

A deliberate `quit` still ends the game at once: the client sends `DISCONNECT`, which tells the server it was not a network problem. Ctrl+C sends no `DISCONNECT`, so it counts as a drop.

### A.3.1 CML Run (Under Impairment)

This run is in CML, with the link impairment from A.1 active, and the packets are in [sprint_5_reconnect.pcap](sprint_5_reconnect.pcap) (captured on the impaired `Gi0/3` link). `alice` (Player_1, `LH-Client1`) and `bobert` (Player_2, `LH-Client2`) placed their fleets, then `alice` pressed Ctrl+C at her first turn and ran the client again 5 s later. (The server clock is UTC.)

**Server (`LH-Server`): the drop is caught, the state is held, the reconnection is recognized, and play continues:**

```text
lh-c3:~/battleship$ python3 server.py -p 5000
[01:01:48] listening on 0.0.0.0:5000
[01:01:48] [FSM] INIT -> WAITING_FOR_PLAYERS
[01:01:56] accepted connection from 192.168.10.2:58652
[01:02:05] Player_1 joined as alice
[01:02:08] accepted connection from 192.168.11.2:56648
[01:02:12] Player_2 joined as bobert
[01:02:12] [FSM] WAITING_FOR_PLAYERS -> GAME_START
[01:02:12] [FSM] GAME_START -> FLEET_PLACEMENT
[01:02:18] Player_2 fleet accepted
[01:02:19] Player_1 fleet accepted
[01:02:19] [FSM] FLEET_PLACEMENT -> PLAYER_TURN
[01:02:31] Player_1 dropped in PLAYER_TURN: recv() returned b'' (EOF)
[01:02:31] closed connection Player_1
[01:02:31] [FSM] PLAYER_TURN -> WAITING_FOR_RECONNECT
[01:02:31] Player_1 is TEMPORARILY_DISCONNECTED. Seat held for 60 s, game state kept in memory (0 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[01:02:34] accepted connection from 192.168.10.2:58430
[01:02:36] Player_1 (alice) reconnected from 192.168.10.2:58430 after 5 s
[01:02:36] [FSM] WAITING_FOR_RECONNECT -> PLAYER_TURN
[01:02:36] STATE_RESUME to both players (0 shots fired, ships afloat Player_1 5, Player_2 5, Player_1 to move)
[01:02:49] [FSM] PLAYER_TURN -> EVALUATE_MOVE
[01:02:49] Player_1 fires at B3: MISS
[01:02:49] [FSM] EVALUATE_MOVE -> CHECK_WIN
[01:02:49] [FSM] CHECK_WIN -> PLAYER_TURN
[01:02:54] [FSM] PLAYER_TURN -> EVALUATE_MOVE
[01:02:54] Player_2 fires at B8: MISS
[01:02:54] [FSM] EVALUATE_MOVE -> CHECK_WIN
[01:02:54] [FSM] CHECK_WIN -> PLAYER_TURN
```

On the Alpine nodes, Ctrl+C makes the client exit normally, so its OS sends a FIN and the server logs `recv() returned b'' (EOF)` (#5 row 3). A killed process or a reset shows `caught ConnectionResetError` instead (#5 row 4), as in the localhost run in A.3.2. Both are handled the same way. `alice` was back 5 s later, before the first countdown line. In an earlier CML test the rejoin took 17 s, and the server logged `waiting for Player_1 to reconnect: 50 s left, state still held (...)` while it waited.

![LH-Server console: Player_1 dropped (EOF), seat held as TEMPORARILY_DISCONNECTED, reconnected after 5 s, STATE_RESUME to both players](screenshots/reconnect_server.png)
Figure 7: LH-Server console: Player_1 dropped (EOF), seat held as TEMPORARILY_DISCONNECTED, reconnected after 5 s, STATE_RESUME to both players

**Client 1 (`LH-Client1`): Ctrl+C at her turn, then relaunched with the same name.** It never saw `LOBBY_WAIT` or `GAME_START` on the new connection. Its ID, the opponent's name, the fleet, the score, and the turn all came from one `STATE_RESUME`. The fleet is the same one she placed before the drop ([before](screenshots/reconnect_client1_before.png)):

```text
>>> Your Turn <<<
Fire at (e.g. B7, or quit): ^C
Client stopped (Ctrl+C). If a game was running, run the client again with the same display name to rejoin it.
lh-c1:~/battleship$ python3 client.py -i server.holland.edu -p 5000
Resolved server.holland.edu -> 192.168.20.100
Connected to server.holland.edu (192.168.20.100) on port 5000.
Your display name (1 to 20 letters a-z, the same name rejoins a game you dropped out of): alice

=== RESUMED: you are Player_1 again, vs bobert (Player_2). Nothing was lost. ===

==============================================================
Your fleet (alice)                   Your shots at bobert
    1  2  3  4  5  6  7  8  9 10         1  2  3  4  5  6  7  8  9 10
 A  .  .  .  .  .  .  .  .  .  .      A  .  .  .  .  .  .  .  .  .  .
 B  .  .  .  S  S  .  .  .  .  .      B  .  .  .  .  .  .  .  .  .  .
 C  .  .  .  .  .  .  .  .  .  .      C  .  .  .  .  .  .  .  .  .  .
 D  .  .  .  .  .  .  .  .  .  .      D  .  .  .  .  .  .  .  .  .  .
 E  .  .  .  .  .  .  .  .  .  .      E  .  .  .  .  .  .  .  .  .  .
 F  S  .  .  S  .  S  S  S  .  .      F  .  .  .  .  .  .  .  .  .  .
 G  S  .  .  S  .  .  .  .  .  .      G  .  .  .  .  .  .  .  .  .  .
 H  S  .  .  S  .  .  .  .  .  .      H  .  .  .  .  .  .  .  .  .  .
 I  S  .  .  .  S  S  S  S  .  .      I  .  .  .  .  .  .  .  .  .  .
 J  S  .  .  .  .  .  .  .  .  .      J  .  .  .  .  .  .  .  .  .  .
S ship   X hit   # sunk   O miss   . water / not fired at
Score: ships afloat: you 5, bobert 5  |  shots fired this game: 0
>>> Your Turn <<<
Fire at (e.g. B7, or quit): b3

==============================================================
You fired at B3: MISS
...
Score: ships afloat: you 5, bobert 5  |  shots fired this game: 1
Waiting for bobert (Player_2) to fire...
```

![LH-Client1 relaunched with the same name: STATE_RESUME restores Player_1's fleet, score, and turn](screenshots/reconnect_client1.png)
Figure 8: LH-Client1 relaunched with the same name: STATE_RESUME restores Player_1's fleet, score, and turn

**Client 2 (`LH-Client2`): notified of the drop, then resumed.** It stayed connected the whole time and got `PLAYER_DISCONNECTED`, then `STATE_RESUME`, and the turn order carried on (alice's B3, then bobert's B8):

```text
Waiting for alice (Player_1) to fire...

[!] alice (Player_1) lost their connection. The server is holding the game for 60 s while they reconnect...

=== alice reconnected. The game resumes. ===

==============================================================
Your fleet (bobert)                  Your shots at alice
...
Score: ships afloat: you 5, alice 5  |  shots fired this game: 0
Waiting for alice (Player_1) to fire...

==============================================================
alice fired at B3: MISS
...
Score: ships afloat: you 5, alice 5  |  shots fired this game: 1
>>> Your Turn <<<
Fire at (e.g. B7, or quit): b8
```

![LH-Client2 notified with PLAYER_DISCONNECTED while the server holds the game](screenshots/reconnect_client2.png)
Figure 9: LH-Client2 notified with PLAYER_DISCONNECTED while the server holds the game

![LH-Client2 after the resume: the game continues in turn order](screenshots/reconnect_client2_resumed.png)
Figure 10: LH-Client2 after the resume: the game continues in turn order

**The same reconnection on the wire** (`sprint_5_reconnect.pcap`, filter `tcp.port == 5000`):

| Frames | Time (s) | What it shows |
| ------ | -------- | ------------- |
| 39, 40, 42 | 41.55 to 41.70 | `alice`'s old connection (`192.168.10.2:58652`) closes with FIN, FIN, ACK: Ctrl+C made the client exit, and its OS closed the socket cleanly |
| 41 | 41.64 | `PLAYER_DISCONNECTED` (`"player_id":"Player_1","grace_period":60`) to `bobert` (`192.168.11.2:56648`), in the same event-loop step as the close |
| 45, 46, 47 | 44.69 to 44.80 | A new 3-way handshake from a new source port, `192.168.10.2:58430`: the relaunched client |
| 49 | 46.81 | `CONNECT` with `"player_id":null` and `"display_name":"alice"`: an ordinary first message, which the server matches to the held seat |
| 51, 52 | 46.90, 46.91 | `STATE_RESUME` to both players, 758 and 757 bytes (each with its own view), 10 ms apart |
| 56 to 58 | 59.27 to 59.33 | `alice`'s `MOVE` (B3) on the new connection and a `STATE_UPDATE` to each player: the game goes on |

Even this short capture shows the impairment: frame 29 is a **retransmission** of a `FLEET_ACCEPTED` 690 ms after the original (frame 28), and in frame 30 the client answers with a **D-SACK** block, which tells the server it already had those bytes. The original got through, and only its ACK was lost or late, so the retransmission was spurious.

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

### B.1.1 Trade offs

| Factor | Thread per client | One-thread `selectors` loop (chosen) |
| ------ | ----------------- | ------------------------------------ |
| **Resource overhead** | One OS thread, with its own stack, per connection, plus a timer thread or `settimeout` on every socket | One thread for everything. Per connection only a small object with two buffers capped at 64 KB each (concurrency #2.7) |
| **Context switching** | The OS switches between threads at any instruction, including in the middle of game logic | None between handlers. The only wait is `select()`, and a handler never gives up control partway through |
| **Synchronization primitives** | A `threading.Lock` around the game state, a lock per socket so two `sendall` calls cannot interleave bytes mid-frame, possibly a `queue.Queue` per client for outgoing messages, and a lock order rule to avoid deadlock | None. One thread means no data races. Outgoing frames are appended whole to a per-connection send buffer and written only by the loop, so frames can never mix (concurrency #3) |
| **State isolation** | Each thread has its own stack, but the game session is shared and must be protected everywhere it is touched | Each connection's buffers live on its own selector key (`key.data`). The game session is touched only by the loop thread, so it needs no protection |
| **Timers** | A blocked `recv()` cannot check a deadline, so it needs `settimeout` or a separate timer thread touching the session | `select(timeout=1.0)` wakes the loop every second to check all five timers in the same thread |
| **Scalability** | Thread count grows with clients. Fine for 2, wasteful at thousands | `EpollSelector` on the Linux CML nodes scales to thousands of idle sockets. The limit is that one slow handler stalls everyone, which is why no handler may block |
| **Failure mode** | Races and deadlocks that show up rarely and are VERY hard to reproduce | A handler that blocks freezes the whole server. That is avoided by a hard rule: no `sendall`, no `settimeout`, no `sleep`, no blocking call in the server |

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

### Improvements to be made

- **Reconnection should have been in the design from the start.** I dropped automatic reconnects in Sprint 1 as too complex. Adding it in Sprint 5 required me to change the blueprint, the FSM, the concurrency design, and three source files late in the project. It fit only because the server was already authoritative. If I started again, the design would have had a "held" state from beginning.
- **Rejoining by display name is VERY weak identity.** Anyone who types the held player name within 60 s will get the seat. It was the easiest way to meet the requirement. A random resume token sent in `LOBBY_WAIT` and saved by the client, or typed back in, would close this gap.
- **A drop the server has not noticed yet will block the rejoin.** If the old connection dies silently, the server still still thinks the player is connected, so the returning player's `CONNECT` gets `ROOM_FULL` until the 500 s timer notices. TCP keepalive or an application heartbeat would detect a dead peer within seconds, and a resume token would let the new connection safely replace the old one at once.
- **The client is sequential.** It blocks in `input()`, so a `PLAYER_DISCONNECTED` that arrives while the player is typing a shot is only shown after they press Enter. A client using `selectors` on both the socket and stdin (Linux) would show it right away. The client is simple because it serves one person.
- **One game at a time.** The server has exactly two seats. Supporting several rooms would mean a dictionary of sessions keyed by room and a lobby protocol. The event loop itself would not change.
- **More automated tests.** The checks this semester were real and scripted, but they live partly in one-off scripts. A `unittest` suite for `framing.py`, `validate.py`, and `game.py` (with fake connections, as in the Sprint 3 checks) would have caught regressions faster.
- **Unhandled exceptions.** An unexpected exception inside a handler (a bug) still crashes `run()` and ends both players' game.
