---
type: decision
title: The agent tool WebSocket connects to eureka-sockets, not chatic
date: 2026-12-01
sources: [lemoncloud-io/eureka-flow#138, lemoncloud-io/knowledge#1631]
---

# The agent tool WebSocket connects to eureka-sockets, not chatic

## Context

The web app opens two WebSockets. The flow socket (`VITE_WS_ENDPOINT`) already points at
eureka-sockets. The agent tool socket (`VITE_TOOL_WS_ENDPOINT`) defaulted to the chatic
socket server (`cht-d1` / `cht-v1`) and spoke its v1 protocol there.

The chatic team is removing chatic v1. The tool socket was the suspected source of the
chatic production v1 traffic (7,543 requests in 14 days, an estimate from production logs).

## Findings

Nothing in the tool socket needs chatic (`lemoncloud-io/eureka-flow#138`,
`lemoncloud-io/knowledge#1631`). The backend already sends to eureka-sockets
regardless of connection id format. The tool socket was split from the flow socket
to keep tool frames apart from flow frames, not because it needs chatic.

## Decisions

- The tool socket's fallback address is eureka-sockets: `wss-d1` in dev, `wss-v1` in prod.
  The fallbacks live in `deploy-dev.yml`, `deploy-prod.yml` and `force-deploy.yml`,
  and `apps/web/.env.example` documents the hosting address.
- Retire chatic for this socket instead of moving it to chatic v2 (owner decision,
  2026-12-01, recorded in `lemoncloud-io/knowledge#1631`).

## Rejected

- Moving the tool socket to chatic v2: the tool socket has no need for chatic, so it leaves chatic.

## Open

- The GitHub Secrets `VITE_DEV_TOOL_WS_ENDPOINT` and `VITE_PROD_TOOL_WS_ENDPOINT` override
  the fallback. A Secret that still holds a chatic address keeps the old behaviour.
  Change the Secret value, then redeploy the web with `force-deploy`. A Secret change alone
  does not start a deploy workflow.
- The current Secret values could not be read (no access). Unverified.
- Receiving generation results over the socket works only together with the
  eureka-agents-api `EP_API_GATEWAY` correction, which the backend handles separately.
- The chatic v1 removal PR waits on this change reaching production and on a chatic
  production v1 recount of 0 (owner decision, 2026-11-30). The recount is unverified.

## Provenance

- session: 2026-12-01, lemoncloud-io/eureka-flow
- PR: lemoncloud-io/eureka-flow#138, merge commit 94d21f293b625679937c50c4816add01b0c609ad
- sources: lemoncloud-io/eureka-flow#138, lemoncloud-io/knowledge#1631
