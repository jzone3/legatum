## 2026-12-04: check aircraft ownership before air-order messages and claims

- **Cause:** Air validation distinguished missing aircraft from rival aircraft and named rival land-unit types; ranged and raze-evacuation claims were shared by aircraft id across players.
- **Evidence:** Ranged orders resolve in player-id order, and raze evacuation seeds the later ranged phase's handled set. A lower-id rival order naming an owner's aircraft could claim it first, including after evacuation.
- **Change:** Use one refusal for missing and unowned aircraft, show land-unit types only for the ordering player, and key both claim sets by `(PlayerId, UnitId)`. Because the owner’s previously suppressed order can now resolve, bump rules 92 to 93. No sim pins or scenario hashes moved; the AI does not order aircraft it does not own.
