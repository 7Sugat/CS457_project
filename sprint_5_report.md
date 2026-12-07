# Sprint 5 Report

**Student:** Sugat Dhar Tuladhar | **Course:** CS 457 | **Server:** `server.tuladhar.edu` (192.168.20.100)  
**Files:** `sprint_5_degraded_network.pcap`, `sprint_5_video_walkthrough.mp4` (if for some reason the video doesn't play on GitHub, [watch online](https://youtu.be/Ei5c7rSByHE))

---

# Part A: Impairment & Stateful Reconnection Testing

## 1. CML Link Condition Parameters

Applied on R1 `Gi0/3` ↔ Game Server: **150 ms latency, 20 ms jitter, 10% packet loss**.

![Link condition](screenshots/link_condition.png)

## 2. Wireshark Link Degradation Analysis

### TCP Retransmissions

![Retransmissions](screenshots/retransmissions.png)

Five segments were lost to the 10% packet loss and retransmitted after a ~0.7–0.8 s timeout.

### TCP Duplicate ACKs & Out-of-Order Delivery

![Duplicate ACK](screenshots/dup_ack.png)

The retransmitted MOVE (frame 71) arrived after the server had already acknowledged it, so the server repeated the same ACK (frame 73). No out-of-order segments occurred because the game sends one message at a time; the only sequence gap was a dropped segment (frame 79, `[TCP Previous segment not captured]`).

### Timeouts & RTT Delays

![Delays](screenshots/delays.png)

Each round trip takes ~140–156 ms, matching the 150 ms latency. A lost segment delays the update by ~0.7–1 s until TCP retransmits it.

## 3. Stateful Reconnection Console Logs

![Console logs](screenshots/console_logs.png)

```
[12:17:22] John (O) connection lost (ConnectionResetError).
[12:17:22] Game state preserved: board=[['X','O','X'],['O','',''],['','','']], scores={'Jane': 1, 'John': 0}, turn=Jane
[12:17:26] John (O) reconnected from 192.168.10.2:51132. Re-bound socket to existing session.
[12:17:26] STATE_RESUME sent: board=[['X','O','X'],['O','',''],['','','']], scores={'Jane': 1, 'John': 0}, turn=Jane
```

The server caught the disconnect without crashing, kept the board, scores, and turn for 60 s, and resumed the game with identical state.

---

# Part B: Architectural Choices & Project Retrospective

## 1. Architectural Model Selection (Threads vs. Selectors)

**Choice: `threading`, one thread per client.** The main thread accepts connections, and each client gets a worker thread that blocks on `recv()`. All shared state is protected by one `threading.Lock`. With only two players, this is simpler than one `selectors` loop that must track every socket's buffer and state by hand.

| Trade-off | Threads (chosen) | Selectors |
|---|---|---|
| Resource overhead | One thread per client; fine for 2 players | One thread for all clients |
| Context switching | OS switches between threads | None |
| Synchronization | Mutex lock required (`state_lock`) | Not needed, one thread |
| State isolation | Each thread owns its socket and buffer | Shared loop tracks all sockets |
| Scalability | Limited by thread count | Scales to many clients |

## 2. Library Choices & Rationale

| Library | Why it was used |
|---|---|
| `socket` | TCP connections and DNS lookup (`gethostbyname`) for `server.tuladhar.edu` |
| `threading` | One thread per client, a lock for shared game state, and the reconnect and rematch timers |
| `json` | Encodes each protocol message as one line of JSON, which is easy to parse and read in Wireshark |
| `argparse` | Handles the `-p`, `-i`, and `-n` CLI flags with validation |
| `sys` | Exit codes on fatal errors (DNS or bind failure) |
| `time` | Message timestamps |
| `struct` | Sets `SO_LINGER` so Ctrl+C sends a TCP RST, simulating an abrupt drop |

`selectors` was not used.

## 3. Project Retrospective

### What Went Right
- **Design:** The server owns the game state and validates every move, so clients cannot get out of sync.
- **Protocol:** Every message uses the same four JSON fields and ends with a newline, so adding `STATE_RESUME` needed no framing changes.
- **Deployment:** R1 provides routing, DHCP, and DNS, and clients connect by hostname.
- **Resilience:** Under 10% packet loss, the server never crashed and players reconnected with no state lost.

### What Could Be Improved
- **Roadblock:** The server node lost its static IP after a lab restart, causing connection timeouts. Adding the IP to the node's startup config would prevent this.
- **Future feature:** Reconnection is matched by name and IP, a session token would be more secure and allow reconnecting from a different IP.
