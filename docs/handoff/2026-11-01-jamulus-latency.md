# Jamulus vs HEARASIDE: latency comparison (2026-11-01)

Read-only analysis by Opus; nothing was measured. Jamulus was cloned at depth 1 into the session scratchpad. Line numbers refer to Jamulus `src/` and to our repo at commit 6817766.

## One-way budget: Joiner mic → RoomHost → other Joiner's ears

We are estimated at about 45–80 ms end to end; Jamulus at about 20–35 ms on a good link. The biggest buckets:

| Stage | Ours | Jamulus |
|---|---|---|
| Packet size (per hop) | 5 ms, 240 frames (`apps/karaoke/JoinClient.cpp:529`) | 1.33 / 2.67 ms (`global.h:106,157`) |
| Sender wake-up | `sleep_for(1ms)` poll (`JoinClient.cpp:607`), up to ~15.6 ms if the Windows timer is coarse (unverified) | sent straight from the audio callback |
| Codec | Opus VOIP, ~2.5 ms lookahead, complexity 5 (`JoinClient.cpp:95-99`) | Opus custom (CELT), complexity 1 (`client.cpp:100-132`) |
| Jitter buffers | two FriendReader buffers (Hub and Joiner), 20 ms until 20 samples, then p95 + 2 ms + half a packet (`libs/ssengine/src/friend_reader.cpp:81-82`), ~10–40 ms total | one per end, auto-sized from a 0.025 % error target (`buffer.h:61-62`) |
| Fallback | TCP WebSocket audio (`JoinClient.cpp:595-601`) | UDP only |

## Ranked improvements (see PLAN-rust-migration R5.7 for the tasks)

1. Event-driven sender + MMCSS "Pro Audio" (`timeBeginPeriod(1)` as a fallback): saves ~0.5 ms on average, up to ~15 ms. No wire change.
2. Packets of 128 or 64 frames: saves ~5–7 ms per round. Wire already carries `frames`; confirm that ShareServer and the Hub accept any value. Costs 2–4× the packet rate.
3. Opus `RESTRICTED_LOWDELAY` (no wire change), later Opus custom mode as a new HRA3 codec id with standard Opus kept for browsers: saves ~2.5–4 ms.
4. Lower the jitter buffer floor and start-up target, sized by error rate instead of p95: saves ~3–8 ms on clean links. No wire/shm change.
5. Packet-slot jitter buffer that decodes and conceals at play time and uses Opus FEC: saves ~2–5 ms by letting item 4 run lower.
6. RoomHost mixes on its own network tick and drops the second buffer: saves ~3–10 ms.
7. TCP fallback as last resort, with a visible "high latency" warning plus TURN/UDP retry: avoids 50–300 ms stalls.
8. DSCP/QoS (EF) marking on media: a few ms on congested routers.
9. Parallel per-client mixing: prevents CPU dropouts with more than 6 singers.
10. Keepalive timeout (~2 s) and automatic re-join.

Skipped because we are already as good: wrap-safe sequence gaps, unordered unreliable channel, drift resampling, jitter stats in the UI.

Before starting: measure the current path with K2.1 net-sim and `jitterP95Ms`, check the Windows timer resolution, and check the Hub's down-packet size.
