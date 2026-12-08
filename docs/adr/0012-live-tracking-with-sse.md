# ADR-0012: SSE for live tracking

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The customer must see their pet's position on a map in real time. Data flows only **from server to client**. The carrier app, in turn, sends positions from the road with intermittent coverage.

## Decision
- **Server-Sent Events (SSE)** push live positions and trip events to the clients (Android and web) through the Gateway.
- The carrier app **sends positions via REST in batches** (every N seconds), buffering them locally when offline and resending them when coverage returns.
- When the app is closed, important alerts arrive as **push notifications (FCM)**.

## Alternatives considered
- **WebSocket:** bidirectional, but nothing needs to go from client to server over this channel. SSE is simpler, works over plain HTTP and reconnects automatically.
- **Periodic polling:** simple, but inefficient and with more latency.

## Consequences
- ✅ Simple, well supported by Spring, Angular and OkHttp (Android), and friendly to HTTP proxies.
- ⚠️ Long-lived open connections: configure timeouts and heartbeats; use virtual threads or the reactive model to scale.
