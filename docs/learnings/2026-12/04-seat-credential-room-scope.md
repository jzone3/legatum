# 2026-12-04: Scope saved seat credentials to their socket room

A per-tab seat credential belongs to the room the client's socket actually reaches. Never trust a host-supplied room ID to decide credential scope: the default socket factory routes to this tab's host when present, even if its URL is stale from a previous guest visit. Hosting after a guest visit must also clear the remembered guest room. Legacy records without a room match only the in-tab host's empty room, never a relay room.
