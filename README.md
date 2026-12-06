# Low Budget Dungeon

A dungeon mini-RPG that fits in under 100 KB. One action: **ENTER**.

The protagonist wakes up in a low-budget dungeon, complains about it, and fights his way out.

## Play

Open `index.html` in a browser. No build step, no dependencies, no network, no images.
Everything — rooms, sprites, palette — is drawn by code.

## Controls

| Input | Action |
|---|---|
| `ENTER` | Advance text / attack / restart |
| Tap | Same action |

Holding the key does not repeat the action.

## Status

Phase 3 of 6: combat. Rooms run `INTRO` → `ENTER_ROOM` → `EVENT` → `COMBAT` → `LEAVE_ROOM` →
`ENDING`, with `DEAD` as a retry branch.

Combat: enemies walk towards you, `ENTER` fires an instant area attack, and consecutive presses
build a combo (0.7 s window, up to ×2.0 damage). Three hearts, 1.2 s of invulnerability after a
hit, and a defeat screen that retries the room. Feedback comes from an expanding aura ring that
scales with the combo, hit-stop, camera shake, a white flash on damaged enemies, knockback and
floating multiplier text.

Current size: **9.6 KB** of the 102,400 byte budget.

## Notes

The game is in Spanish. There was no budget for an English translation.

## Built for

Minimalist Hack — The 100KB Club.
