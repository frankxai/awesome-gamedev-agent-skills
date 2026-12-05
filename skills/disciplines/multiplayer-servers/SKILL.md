---
name: multiplayer-servers
description: >
  Design and implement multiplayer game servers across edge async APIs, Durable Object rooms, and
  authoritative tick servers. Use for matchmaking, WebSockets, netcode, or state sync.
license: Apache-2.0
compatibility: Engine-agnostic (Cloudflare Workers/DO, Colyseus, Nakama, Godot/Web/Unity clients)
metadata:
  engine: any
  category: disciplines
  difficulty: intermediate
---

# Multiplayer Game Servers & Netcode

Select the lightest server architecture that matches the game's simulation rate and cheating
surface, then pair it with deterministic state reconciliation.

## When to use / when not to use

- **Use** when choosing between REST edge APIs, WebSocket room servers, or authoritative tick
  loops, or when implementing client prediction, entity interpolation, or disconnect recovery.
- **Do not use** for purely local save slots (`save-systems`) or Godot-specific `@rpc` syntax alone
  (`godot-multiplayer` owns Godot's high-level RPC API).

## Core workflow

1. **Classify the simulation tier before writing netcode:**
   - **Tier 0 (Edge Async):** Solo progression, daily seeds, leaderboards, cloud saves, D2C receipt
     verification. Run stateless HTTP handlers + relational/KV store (e.g., Cloudflare Workers + D1).
   - **Tier 1 (Edge Real-Time Rooms):** Turn-based tactics, 1v1 card battlers, 2–16 player party
     rooms. Run stateful room actors with Hibernatable WebSockets (Cloudflare Durable Objects).
   - **Tier 2 (Authoritative Tick Server):** Fast action, shooters, racing, 5v5 MOBA (`20–30 TPS`).
     Run dedicated stateful game loops (Colyseus, Nakama, or Agones/Hathora on VPS/Cloud Run).
2. **Keep authority server-side:** Never trust client-reported damage, currency deltas, or win
   claims. Clients send *inputs* (`moveDir`, `castSlot`, `seq`); the server validates and emits
   authoritative state snapshots.
3. **Mask latency on the client:** Apply local input prediction for the controlled actor and
   buffer remote actors by `50–100 ms` for smooth snapshot interpolation.
4. **Design for reconnects and offline tolerance:** Use idempotent action sequence IDs and short
   reconnect grace windows (`30–90 s`) before forfeiting a match slot.

## Patterns / recipes

### Pattern 1: Tier 1 Hibernatable Room Actor (Cloudflare Durable Object, 2026)

```typescript
// Room actor stays in memory only while players are connected; $0 idle when hibernating
export class MatchRoom extends DurableObject {
  async fetch(request: Request): Promise<Response> {
    const pair = new WebSocketPair();
    const [client, server] = Object.values(pair);
    this.ctx.acceptWebSocket(server);
    return new Response(null, { status: 101, webSocket: client });
  }

  async webSocketMessage(ws: WebSocket, message: string | ArrayBuffer) {
    const cmd = typeof message === "string" ? JSON.parse(message) : null;
    if (!cmd || typeof cmd.seq !== "number") return;
    // Validate turn ownership in DO SQLite before broadcasting delta
    this.broadcast({ type: "state_delta", seq: cmd.seq, action: cmd.action });
  }

  private broadcast(payload: unknown) {
    const encoded = JSON.stringify(payload);
    for (const socket of this.ctx.getWebSockets()) {
      socket.send(encoded);
    }
  }
}
```

### Pattern 2: Client Prediction + Snapshot Interpolation Buffer (TypeScript)

```typescript
// Render remote entities slightly in the past (interpDelayMs) to eliminate jitter
export function sampleSnapshotPair(
  snapshots: Array<{ ts: number; x: number; y: number }>,
  renderTimeMs: number,
  interpDelayMs = 80,
) {
  if (snapshots.length === 0) return { x: 0, y: 0 };
  const targetTs = renderTimeMs - interpDelayMs;
  // Hold the oldest snapshot until the interpolation buffer accumulates enough history
  if (targetTs <= snapshots[0].ts) {
    return { x: snapshots[0].x, y: snapshots[0].y };
  }
  for (let i = snapshots.length - 2; i >= 0; i--) {
    const a = snapshots[i];
    const b = snapshots[i + 1];
    if (a.ts <= targetTs && targetTs <= b.ts) {
      const span = Math.max(1, b.ts - a.ts);
      const t = (targetTs - a.ts) / span;
      return { x: a.x + (b.x - a.x) * t, y: a.y + (b.y - a.y) * t };
    }
  }
  const latest = snapshots[snapshots.length - 1];
  return { x: latest.x, y: latest.y };
}
```

## Pitfalls & gotchas

- **Using serverless request functions for 30 TPS loops:** Cold starts and stateless HTTP timeouts
  break continuous tick simulation; move real-time physics/MOBAs to Tier 2 stateful servers.
- **Trusting P2P hosts in competitive modes:** Peer-hosted lobbies expose enemy fog-of-war state and
  allow host-quit abuse; reserve P2P for trusted co-op only.
- **Unbounded JSON payloads:** Sending full world state every tick saturates mobile cellular links;
  emit compact binary or delta frames (`seq` + changed fields).
- **Skipping server receipt verification:** Client-side IAP flags are trivially spoofed; always
  verify store receipts or D2C webhooks fail-closed on a server.
