# Battleship Server State Machine (FSM) Specification

**Course:** CS 457
**Written by:** Landon Holland

---

## 1. Overview

This is the server's game state machine. The server runs one game at a time on a single-threaded event loop, and the current state is one variable in the session. All messages, error codes, and game-end cases named here are defined in [`sprint_1_protocol.md`](sprint_1_protocol.md).

States are either **waiting** or **transient**:

- **Waiting states** (`WAITING_FOR_PLAYERS`, `FLEET_PLACEMENT`, `PLAYER_TURN`, `WAITING_FOR_RECONNECT`, `GAME_OVER`) sit in the event loop until a socket event or a timer moves them.
- **Transient states** (`INIT`, `GAME_START`, `EVALUATE_MOVE`, `CHECK_WIN`, `CLEANUP`) do their work and leave within the same event-loop step. They never read from a socket, so a lost connection is only ever noticed in a waiting state. The one exception is a send buffer overflow (blueprint #5, row 7) found while a transient state queues a message. That player is lost right there, in the same step.

Two changes from the example FSM in the assignment:

- **`FLEET_PLACEMENT` is added.** Battleship has a setup phase before any shot is fired.
- **`CHECK_WIN` replaces `CHECK_WIN_DRAW`.** A draw is impossible: players fire one shot at a time and the win check runs after every shot, so both fleets can never reach zero on the same turn.

**Added in Sprint 5: `WAITING_FOR_RECONNECT`.** When a player's connection drops during `FLEET_PLACEMENT` or `PLAYER_TURN`, the server no longer ends the game right away. It marks the player `TEMPORARILY_DISCONNECTED`, holds the session in memory, and waits up to 60 s for them to reconnect, then returns to the state it paused in (blueprint #5, Reconnection).

---

## 2. State Diagram

Each arrow is labeled `trigger / action`. The labels are kept short so the diagram stays readable. The full behavior of each state is in #4, and every failure path is in #5.

| Label                               | Meaning                                                                                                                                                                                                                                |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `1st CONNECT`, `2nd CONNECT`    | A `CONNECT` that passes every check, from the 1st or 2nd client to join. It assigns `Player_1` or `Player_2`                                                                                                                     |
| `bad message`                     | A message the server rejects without a state change: `MALFORMED` (bad JSON, a wrong-type field, a `player_id` that does not match the socket), `WRONG_PHASE` (not allowed in this state), or, from a socket without a seat, `VERSION_MISMATCH` |
| `start timers`                    | Start each player's 500 s placement timer                                                                                                                                                                                              |
| `active MOVE`, `inactive MOVE`  | A `MOVE` from the player who is or is not `active_player`                                                                                                                                                                          |
| `bad target`                      | A shot off the board (`INVALID_COORD`) or at a cell already fired at (`ALREADY_FIRED`)                                                                                                                                             |
| `ships left`, `fleet destroyed` | The defender does or does not still have unhit ship cells                                                                                                                                                                              |
| `one lost`, `both lost`         | One or both seated players were lost, as defined in #3                                                                                                                                                                                 |
| `one dropped`                     | A seated player's connection ended with EOF, `ConnectionResetError`, `ConnectionAbortedError`, or `BrokenPipeError` (blueprint #5 rows 3 and 4), and the other player is still connected. This goes to `WAITING_FOR_RECONNECT` instead of `GAME_OVER` |
| `rejoin`                          | A `CONNECT` whose `display_name` is the held player's. It gets the held ID back                                                                                                                                                    |
| `60 s grace timer`                | The held player did not reconnect within 60 s (blueprint #5, Timeouts)                                                                                                                                                             |
| `10 s timer`                      | The game over timer ran out before every `GAME_OVER` was sent (blueprint #5, Timeouts). Any socket still open is closed and its unsent bytes are dropped                                                                             |

**Mermaid link:** [Open my diagram in the Mermaid Live Editor](https://mermaid.live/edit#pako:eNqtVl1v2koQ_SsjP1aQ8h3Shyu5sGlQASNjGvVeKmuDF3BjvNauSZsb5b_fWa8d22Cnt1F5QN7xzNmdc2bG-2RsuMeMD2DImMZs7NOdoIfmQ2cdAv48X7BN7PMQpvY61LbEEdbGZD5x1gZQCclT6d2tOXEm80_utWW7i6n5ldhL7Vr1ohT5yZwRd-mYdopdWJf8rqeEOApiRGZknjqfGksRejvXWdlz7V00lDzJF3O6Mh3izqwvRPuWTSXv0Q0ZfXZvJylqvqxlxCYjaz4nI-eck_zVOSu4s10gJVmWTzIl5ny1SM-RLlLV_nn3DZrNvwpaqafEVKEJfIA7P_Qg4iKGreAHaEYZUpV7PUxbxpCmBO9hEdBHJtx2A6bWx49fXRXzFtQMBwKO-O_xiIyBDHj8FrA76sGBSUl3DKGIbVv26zB5TWJ0B2k6S7BTTlDDFcIUykmxIlTBIeZwx-M9IqK4qEHsH5iQGdJpaDWcov6BBr4HidVNPBBRe5qjEVk4ZPw7iH5YhZcwhuWELTIZn3bf_wOukABm5hSJn5ExcAG3toVCLG7MJanHLTR0Ksyv02_ktURx0j2weviXrkNwHrKs9n74YcgEhMcgqI9Nu1GlqmRVofXOlQMh3dQTPIqYh_vueeCBZDRuZImPJ8vUWcmq8YucnHPkhzppUGPthXlr5bjWdWEwvg7y--Kd4pWmKyIWDlUdUCMFUotKoCAS7h5hy8WW-XE1Qq0gp45_UoxqrNd2qeL2jM562PNOE-w790MUHqKAbtiBhYo4HDrIvk2WqxnJZs-vsMtFkOPGR4H8vw2zqOugBRLwNrJhevqpMa8VVTV11nX1oLnUuj6ipOFTyXVwuQCrSxzn8I7FmQoNkPTAkmTrIF5uAgigB5HccwVwM3EaMJsslyqR5Wr-OTtGHnF-BLn3IwkB2ybfu8CP0i5xdTpVAEU2twHDw3tMxoI_JiWLh-Fx2i6lT1QSUdEjkm_uWSxhg8wx7_WAthIvky0JAOQeqyRrs8y1_rNc3g75xjZQN9EffqR21zAhpgDC3-2xKLbnN7rknhOetkGj6NjIPatLiOJ35OTCpX6aEux4CVRgdvSehXhIDhS64uVKkPvvVC66gW3LmrnXq-k0wfbLjDI0qayMBhg74Xt4N4_FkeEKyTzQxGA8Kd-1gZQe2BoNa0Mw7_iz6VFx39zwgIu1sQ6fFUZEw785P-Qwgh93e1xuaSDV-hh5-c2_4IYHYWLEj2GMxvbgSmPh85PxE_-b7VZ3eHHZ7Q-7V8Ne97KP7x8Te_tiMBj2B-2rbr_X6Q1b_Wd89a8-Q-ei12q3Br12t9VXsZfP_wGizqeY) (Way easier to see the whole state diagram this way)

```mermaid
stateDiagram-v2
    direction LR

    state "INIT" as INIT
    state "WAITING_FOR_PLAYERS" as WAITING_FOR_PLAYERS
    state "GAME_START" as GAME_START
    state "FLEET_PLACEMENT" as FLEET_PLACEMENT
    state "PLAYER_TURN" as PLAYER_TURN
    state "EVALUATE_MOVE" as EVALUATE_MOVE
    state "CHECK_WIN" as CHECK_WIN
    state "WAITING_FOR_RECONNECT" as WAITING_FOR_RECONNECT
    state "GAME_OVER" as GAME_OVER
    state "CLEANUP" as CLEANUP

    [*] --> INIT
    INIT --> WAITING_FOR_PLAYERS : bind port from -p

    WAITING_FOR_PLAYERS --> WAITING_FOR_PLAYERS : 1st CONNECT / Player_1, LOBBY_WAIT
    WAITING_FOR_PLAYERS --> WAITING_FOR_PLAYERS : Player_1 lost / free slot
    WAITING_FOR_PLAYERS --> WAITING_FOR_PLAYERS : bad message / ERROR
    WAITING_FOR_PLAYERS --> GAME_START : 2nd CONNECT / Player_2, LOBBY_WAIT

    GAME_START --> FLEET_PLACEMENT : GAME_START to both / start timers

    FLEET_PLACEMENT --> FLEET_PLACEMENT : 1st valid PLACE_FLEET / FLEET_ACCEPTED
    FLEET_PLACEMENT --> FLEET_PLACEMENT : invalid PLACE_FLEET / ERROR INVALID_PLACEMENT
    FLEET_PLACEMENT --> FLEET_PLACEMENT : bad message / ERROR MALFORMED or WRONG_PHASE
    FLEET_PLACEMENT --> PLAYER_TURN : 2nd valid PLACE_FLEET / FLEET_ACCEPTED, Player_1 active
    FLEET_PLACEMENT --> GAME_OVER : one lost / winner null
    FLEET_PLACEMENT --> CLEANUP : both lost
    FLEET_PLACEMENT --> WAITING_FOR_RECONNECT : one dropped / hold seat, PLAYER_DISCONNECTED

    PLAYER_TURN --> PLAYER_TURN : inactive MOVE / ERROR OUT_OF_TURN
    PLAYER_TURN --> PLAYER_TURN : bad message / ERROR MALFORMED or WRONG_PHASE
    PLAYER_TURN --> EVALUATE_MOVE : active MOVE
    PLAYER_TURN --> GAME_OVER : one lost / other wins by forfeit
    PLAYER_TURN --> CLEANUP : both lost
    PLAYER_TURN --> WAITING_FOR_RECONNECT : one dropped / hold seat, PLAYER_DISCONNECTED

    WAITING_FOR_RECONNECT --> WAITING_FOR_RECONNECT : bad message / ERROR WRONG_PHASE
    WAITING_FOR_RECONNECT --> FLEET_PLACEMENT : rejoin in placement / STATE_RESUME to both
    WAITING_FOR_RECONNECT --> PLAYER_TURN : rejoin in turns / STATE_RESUME to both
    WAITING_FOR_RECONNECT --> GAME_OVER : 60 s grace timer / forfeit or winner null
    WAITING_FOR_RECONNECT --> CLEANUP : other player lost

    EVALUATE_MOVE --> PLAYER_TURN : bad target / ERROR, same turn
    EVALUATE_MOVE --> CHECK_WIN : valid shot / HIT, MISS or SUNK

    CHECK_WIN --> PLAYER_TURN : ships left / flip active_player
    CHECK_WIN --> GAME_OVER : fleet destroyed / shooter wins

    GAME_OVER --> CLEANUP : both sockets closed
    GAME_OVER --> CLEANUP : 10 s timer / close the rest
    CLEANUP --> WAITING_FOR_PLAYERS : sockets closed, session wiped

    note right of PLAYER_TURN
        In FLEET_PLACEMENT, PLAYER_TURN,
        WAITING_FOR_RECONNECT and GAME_OVER
        both seats are taken, so a 3rd CONNECT
        gets ERROR ROOM_FULL and is closed
    end note
```

---

## 3. "Player Lost"

A seated player is "lost" when any of these event happen. The FSM doesn't care which of the six it was. For simplicity, all of them lead to the same transitions. This is shown in the second table. These are the same six events as rows 2 to 7 of the game end table in [#5 of the protocol blueprint](sprint_1_protocol.md#5-game-end-and-cleanup). This will hopefully cover any events where the player disconnects either intentionally or unintentionally.

| Trigger              | How the server notices it                                                                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Graceful quit        | A `DISCONNECT` message arrives, then the client closes (TCP FIN)                                                                                                       |
| Clean close          | `recv()` returns `b""` (EOF)                                                                                                                                         |
| Unexpected drop      | `ConnectionResetError`, `BrokenPipeError`, or `ConnectionAbortedError` on a read or write                                                                          |
| Timeout              | The player's placement or turn timer reaches 500 s (blueprint #5, Timeouts)                                                                                              |
| Oversized frame      | More than 64 KB arrives without a newline. The server sends `ERROR` (`FRAME_TOO_LARGE`), then closes (this is subject to change in the future to be handlded better) |
| Send buffer overflow | More than 64 KB of messages for this player is waiting to be sent because the client is not reading them. Closed with no message (blueprint #5, Send Buffer Limit)       |

**Sprint 5: dropped is not lost yet.** A clean close or an unexpected drop (the 2nd and 3rd triggers above) during `FLEET_PLACEMENT` or `PLAYER_TURN`, with the other player still connected, first goes to `WAITING_FOR_RECONNECT`. The player only becomes "lost" if the 60 s grace timer runs out. The other four triggers are deliberate, or a client that is silent or misbehaving, so they still lose the player at once.

Where it happens will dictate what happens next:

| State                   | One player lost                                                | Both players lost                                 |
| ----------------------- | -------------------------------------------------------------- | ------------------------------------------------- |
| `WAITING_FOR_PLAYERS` | Not a game end. Wipe `Player_1`, free the slot, keep waiting | Not possible (only one seat can be filled)        |
| `FLEET_PLACEMENT`     | Dropped: `WAITING_FOR_RECONNECT`. Otherwise `GAME_OVER` to the other player, `winner: null` | Straight to `CLEANUP`, nothing sent             |
| `PLAYER_TURN`         | Dropped: `WAITING_FOR_RECONNECT`. Otherwise `GAME_OVER` to the other player, who wins by forfeit | Straight to `CLEANUP`, nothing sent             |
| `WAITING_FOR_RECONNECT` | The remaining player is lost while the other is away, so both are gone: straight to `CLEANUP`, nothing sent | Same |
| `GAME_OVER`           | Close that socket. Nothing else changes                        | Close both. `GAME_OVER` moves on to `CLEANUP` |

"Both players lost" in the table means both are noticed in the same event-loop step, Ex: both placement timers expiring together, or both send buffers overflowing while one broadcast is queued. If the second player is lost a moment later, the server is already in `GAME_OVER`, and the last row applies. not sure how often this will happen accidentally, most games will end in a `GAME_OVER`.

---

## 4. State Table

| State                   | Type      | Entered when                                                                                | Server behavior                                                                                                                                                                                                                                                                                                        | Exits to                                                                                                                                                                                                             |
| ----------------------- | --------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `INIT`                | transient | The server process starts                                                                   | Bind the listening socket on `0.0.0.0` and the port given with `-p` (5000 in the CML deployment), register it with the selector, create an empty session                                                                                                                                                                                                                         | `WAITING_FOR_PLAYERS`                                                                                                                                                                                              |
| `WAITING_FOR_PLAYERS` | waiting   | After `INIT`, or after `CLEANUP`                                                        | Accept connections. On a valid `CONNECT`, assign the next ID in join order (`Player_1`, then `Player_2`) and reply `LOBBY_WAIT`. If `Player_1` is lost, wipe the ID and free the slot. No game timer runs here. A connection that does not send `CONNECT` within 30 s is closed (blueprint #5, Timeouts)                                                                                                    | `GAME_START` once `Player_2` is assigned                                                                                                                                                                         |
| `GAME_START`          | transient | The 2nd valid `CONNECT` is accepted                                                       | Send each player `GAME_START` (opponent name, board size, fleet). Start a 500 s placement timer for each player                                                                                                                                                                                                      | `FLEET_PLACEMENT`                                                                                                                                                                                                  |
| `FLEET_PLACEMENT`     | waiting   | `GAME_START` was sent                                                                     | Validate each `PLACE_FLEET`. Store a valid layout, stop that player's timer, and reply `FLEET_ACCEPTED` (`opponent_ready: false` for the 1st layout, `true` for the 2nd). Reject an invalid one with `INVALID_PLACEMENT` (the timer keeps running). A `MOVE` or a 2nd `PLACE_FLEET` gets `WRONG_PHASE` | `PLAYER_TURN` once both layouts are stored, with `active_player` set to `Player_1`, a `STATE_UPDATE` to each player, and the turn timer started. `GAME_OVER` or `CLEANUP` if players are lost (#3)       |
| `PLAYER_TURN`         | waiting   | Both fleets stored, or `CHECK_WIN` found ships left, or `EVALUATE_MOVE` rejected a shot | Wait for a `MOVE` from `active_player`, whose turn timer is running. A `MOVE` from the other player gets `OUT_OF_TURN`                                                                                                                                                                                         | `EVALUATE_MOVE` on a `MOVE` from the active player. `GAME_OVER` or `CLEANUP` if players are lost (#3)                                                                                                        |
| `EVALUATE_MOVE`       | transient | The active player's `MOVE` passed the shape checks                                        | Check that the cell is on the board (`INVALID_COORD`) and not already fired at by this player (`ALREADY_FIRED`). For a valid shot, stop the turn timer, resolve it as `HIT`, `MISS`, or `SUNK`, and mark it on the defender's board and the shooter's tracking grid                                          | `CHECK_WIN` on a valid shot. `PLAYER_TURN` on a rejected one: same active player, timer still running                                                                                                            |
| `CHECK_WIN`           | transient | A valid shot was resolved                                                                   | Count the defender's unhit ship cells                                                                                                                                                                                                                                                                                  | `GAME_OVER` if none are left (`winner` is the shooter, reason `FLEET_DESTROYED`). Otherwise flip `active_player`, send each player a `STATE_UPDATE`, start a new turn timer, and return to `PLAYER_TURN` |
| `WAITING_FOR_RECONNECT` | waiting | A seated player dropped (EOF, reset, abort, broken pipe) in `FLEET_PLACEMENT` or `PLAYER_TURN` while the other player was still connected | Close the dead socket. Mark the player `TEMPORARILY_DISCONNECTED` and keep the whole session (fleets, shots, `active_player`, names, IDs). Pause the 500 s timers, start the 60 s grace timer, and send the remaining player `PLAYER_DISCONNECTED`. Reject `PLACE_FLEET` and `MOVE` with `WRONG_PHASE`. A `CONNECT` with another name gets `ROOM_FULL`. Log a countdown every 10 s | The state it paused in, on a `CONNECT` with the held player's `display_name`: attach the new socket to the held seat, restart the 500 s timers, send `STATE_RESUME` to both. `GAME_OVER` when the 60 s grace timer runs out. `CLEANUP` if the remaining player is lost too |
| `GAME_OVER`           | waiting   | The defender's fleet was destroyed, or one player was lost                                  | Send each reachable player `GAME_OVER` with their own view, and start the 10 s game over timer. Keep reading from both sockets, but throw the bytes away. Close each socket once its send buffer is empty                                                                                                            | `CLEANUP` once both sockets are closed, or when the 10 s timer runs out (any socket still open is closed and its unsent bytes are dropped)                                                                         |
| `CLEANUP`             | transient | `GAME_OVER` was delivered, the 10 s game over timer ran out, or both players were lost    | Unregister and close any player socket still open. Discard the session: boards, fleets, both IDs, `active_player`, shot counts, timers. The listening socket stays open                                                                                                                                              | `WAITING_FOR_PLAYERS` for the next game                                                                                                                                                                            |

---

## 5. Edge Cases and Failure Paths

Every `ERROR` goes only to the client that caused it. A rejected message is fully handled inside one event-loop step: the handler sends the `ERROR`, changes no game state, and returns, so the loop keeps running and the other player is not affected.

| Case                                                                                                                                                                                              | Where                                               | Server response                                                                                     | State after                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `MOVE` out of turn                                                                                                                                                                              | `PLAYER_TURN`                                     | `ERROR` (`OUT_OF_TURN`)                                                                         | `PLAYER_TURN`, unchanged. The active player's timer keeps running |
| Shot off the board                                                                                                                                                                                | `EVALUATE_MOVE`                                   | `ERROR` (`INVALID_COORD`)                                                                       | `PLAYER_TURN`, same player's turn. The turn is not used up        |
| Shot at a cell already fired at                                                                                                                                                                   | `EVALUATE_MOVE`                                   | `ERROR` (`ALREADY_FIRED`)                                                                       | `PLAYER_TURN`, same player's turn. The turn is not used up        |
| Invalid fleet layout                                                                                                                                                                              | `FLEET_PLACEMENT`                                 | `ERROR` (`INVALID_PLACEMENT`)                                                                   | `FLEET_PLACEMENT`. The player can send a corrected layout         |
| Malformed message: bad JSON, a missing or wrong-type field (including a boolean where an integer belongs), a `player_id` that does not match the socket, an unknown or server-only `msg_type` | Any state                                           | `ERROR` (`MALFORMED`)                                                                           | Unchanged                                                           |
| Message not allowed right now, e.g. `MOVE` during placement, a 2nd `PLACE_FLEET`, a 2nd `CONNECT` on one connection                                                                         | Any state                                           | `ERROR` (`WRONG_PHASE`)                                                                         | Unchanged                                                           |
| Unsupported protocol version                                                                                                                                                                      | Any state                                           | `ERROR` (`VERSION_MISMATCH`), then that client is closed                                        | Unchanged. The client never had a seat                              |
| 3rd client while both seats are taken                                                                                                                                                             | `FLEET_PLACEMENT`, `PLAYER_TURN`, `GAME_OVER` | `ERROR` (`ROOM_FULL`), then that client is closed                                               | Unchanged. The client never had a seat                              |
| Player lost in the lobby                                                                                                                                                                          | `WAITING_FOR_PLAYERS`                             | Nothing sent. ID wiped, slot freed                                                                  | `WAITING_FOR_PLAYERS`                                             |
| Player lost during placement                                                                                                                                                                      | `FLEET_PLACEMENT`                                 | Other player gets `GAME_OVER` (`OPPONENT_DISCONNECTED`, `winner: null`)                       | `GAME_OVER`, then `CLEANUP`                                     |
| Player lost during turns                                                                                                                                                                          | `PLAYER_TURN`                                     | Other player gets `GAME_OVER` (`OPPONENT_DISCONNECTED`) and wins by forfeit                     | `GAME_OVER`, then `CLEANUP`                                     |
| Silent drop (cut link, power loss: no FIN or RST)                                                                                                                                                 | `FLEET_PLACEMENT`, `PLAYER_TURN`                | Caught by the 500 s timer, then handled as a lost player                                            | As the two rows above                                               |
| Client floods messages and never reads the replies                                                                                                                                                | Any state                                           | Once more than 64 KB is waiting to be sent to it, the client is closed and handled as a lost player | As the three "player lost" rows above                               |
| Both players lost                                                                                                                                                                                 | `FLEET_PLACEMENT`, `PLAYER_TURN`                | Nothing sent                                                                                        | `CLEANUP`                                                         |
| Client stops reading after the game ends, so its `GAME_OVER` can never be sent                                                                                                                  | `GAME_OVER`                                       | The 10 s game over timer closes its socket and drops the unsent `GAME_OVER`                       | `CLEANUP`                                                         |
| Client connects but never sends a `CONNECT` that gets a seat | Any state | Closed with no message when its 30 s connect timer runs out (blueprint #5, Timeouts) | Unchanged. The client never had a seat |
| Post-game reset                                                                                                                                                                                   | `CLEANUP`                                         | Both player sockets closed, session discarded                                                       | `WAITING_FOR_PLAYERS`. Two new `CONNECT`s start the next round  |
| Player's connection drops (Ctrl+C, closed terminal, killed process, TCP RST) with the opponent still connected | `FLEET_PLACEMENT`, `PLAYER_TURN` | Seat held 60 s, opponent gets `PLAYER_DISCONNECTED` | `WAITING_FOR_RECONNECT` |
| Dropped player runs the client again with the same display name within 60 s | `WAITING_FOR_RECONNECT` | Same ID back, `STATE_RESUME` to both, 500 s timers restarted | The state it paused in |
| Remaining player fires or places a fleet while the other is away | `WAITING_FOR_RECONNECT` | `ERROR` (`WRONG_PHASE`), nothing changes | `WAITING_FOR_RECONNECT` |
| Dropped player does not come back in 60 s | `WAITING_FOR_RECONNECT` | Remaining player gets `GAME_OVER` (`OPPONENT_DISCONNECTED`): forfeit in turns, `winner: null` in placement | `GAME_OVER`, then `CLEANUP` |
| Remaining player is lost too while the other is away | `WAITING_FOR_RECONNECT` | Nothing sent | `CLEANUP` |

---

## 6. Turn Enforcement

The session holds one `active_player` field, and only the server reads or writes it.

1. **Who sent it.** Before any game rule is checked, the server compares the message's `player_id` with the ID it assigned to the socket the message arrived on. A mismatch is `MALFORMED`, so a client cannot act as its opponent by copying the other player's ID.
2. **Whose turn it is.** In `PLAYER_TURN`, a `MOVE` whose sender is not `active_player` gets `OUT_OF_TURN` and changes nothing.
3. **When the turn changes.** `active_player` is flipped only in `CHECK_WIN`, after a valid shot that did not end the game. A rejected shot never flips it, so a mistyped coordinate does not cost the player their turn.
4. **How clients learn it.** Every `STATE_UPDATE` carries `active_player`. A client only prompts for a shot when that field names it, but that is for usability. The enforcement is entirely on the server, so a modified client still cannot fire out of turn.
5. **How long a turn can last.** Only `active_player` has a running turn timer. If it reaches 500 s without a valid `MOVE`, that player is lost (#3) and the opponent wins by forfeit.
6. **A reconnection keeps the turn.** `active_player` is never changed in `WAITING_FOR_RECONNECT`. If the active player drops and comes back, it is still their turn, with a fresh 500 s turn timer. Every `MOVE` during the pause gets `WRONG_PHASE`, so neither player can gain a shot while the other is away.
