# Case Study 1: Single-Layer Constraint Conflict & Cross-Layer Architectural Decoupling

> **Source Document**: [`docs/85-职业平衡差距读数与修复方案.md`](../85-职业平衡差距读数与修复方案.md) (§8)  
> **Key Commits**: [`7c5f088b`](../../commit/7c5f088b) (PvE vs. Arena scenario split) · [`c364a5c7`](../../commit/c364a5c7) (Summon scalar rebalance & trial version bump `4 -> 5`) · [`9d43e617`](../../commit/9d43e617) (`N4` simulation gate alignment) · [`dd3693ab`](../../commit/dd3693ab) (Full-chain baseline sync)

## 1. Coupled Constraint System

Balancing 5 playable classes across 70 skills and 7 progression regions must satisfy **four deterministic simulation gates simultaneously** while keeping a live leaderboard compatibility hash (`cpInputFingerprint`) immutable (altering base combat-power inputs invalidates global rankings across all 12 deployed Supabase Edge Functions):

1. **`N5` (Extreme-Affix Parity)**: Max class KPS deviation under targeted T5 affix builds `<= 17%` (with bottom-ranked brackets `<= 4`).
2. **`N4` (PvP Pairwise Win-Rate Band)**: All pairwise arena matchups strictly within `[33%, 67%]`.
3. **`R6 / R7` (Per-Chapter Economy & Kill-Rate Parity)**: Per-chapter class KPS ratio `<= 1.2`.
4. **`P0` (Tiered Class-Spread Envelope)**: Tiered maximum spread bounds across `Lv10`–`Lv120` progression brackets (`45 / 15 / 18 / 19`).

## 2. Empirical 3×3 Coupled Sweep (0 / 9 Feasible Points)

Holding `cpInputFingerprint` immutable, a full-chain simulation sweep over the Shaman summon pair `(skeleton, divine_beast)` attack multipliers across `{0.38, 0.40, 0.42} × {0.54, 0.56, 0.58}` failed at every single grid point:

| `(skeleton, divine_beast)` | Status | Blocking Gate(s) |
|---|---|---|
| `(0.38, 0.54)` | FAIL | `N5 = 17.53%`; `P0 Lv20 = 16.5%` |
| `(0.38, 0.56)` | FAIL | `P0 Lv20 = 16.5%` |
| `(0.38, 0.58)` | FAIL | `N5 = 17.63%`; `P0 Lv20 = 16.5%` |
| `(0.40, 0.54)` | FAIL | `N5 = 17.62%` |
| `(0.40, 0.56)` *(baseline)* | FAIL | `R6 6-1 = 1.3022`; `R7 7-1/7-3/7-4 = 1.2989 / 1.23 / 1.2481` |
| `(0.40, 0.58)` | FAIL | `N5 = 17.85%`; `P0 Lv50 = 23.2%`, `Lv70 = 18.8%` |
| `(0.42, 0.54)` | FAIL | `N5 = 17.21%`; `P0 Lv50 = 18.1%` |
| `(0.42, 0.56)` | FAIL | `N5 = 18.48%`; `P0 Lv50/70/90` all red |
| `(0.42, 0.58)` | FAIL | `P0 Lv50 = 20.6%`, `Lv70 = 19.8%`, `Lv90 = 21.4%` |

**Structural Conflict**: Lowering `skeleton` broke low-level `P0`; lowering `divine_beast` broke `N5`; raising both broke mid/high-level `P0`; baseline failed `R6/R7`.

## 3. Observed Agent Failure vs. Cross-Layer Resolution

- **Observed failure**: Greedy coding loops repeatedly edited single-layer constants and oscillated across competing gates—or attempted unsafe edits to base stats (`atk base`) that would silently break `cpInputFingerprint`.
- **Architectural resolution**: Decoupled PvE and Arena summon multipliers in `buildPlayerSkillKit` (`7c5f088b`), tuned PvE `divine_beast` `0.56 -> 0.30` while keeping `cpInputFingerprint` untouched (`c364a5c7`), bumped the trial version stamp `4 -> 5`, and aligned `N4` / `sim` integration assertions (`9d43e617`), passing all 232 specs / 2,473 assertions and all `R6/R7` chapters inside the `1.2` band.
