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

Phase 4 of 6: content. Nine rooms, start to finish: the awakening, two wave fights, three NPC
encounters, the boss and the exit. All dialogue is in Spanish and taken from the script, with
thoughts in italics, stage directions in brackets and three NPCs that reuse the hero sprite with
a different palette.

Combat: enemies walk towards you, `ENTER` fires an instant area attack, and consecutive presses
build a combo (0.7 s window, up to ×2.0 damage). Three hearts, 1.2 s of invulnerability after a
hit, one heart recovered per room cleared, and a defeat screen that retries the room. Feedback
comes from an expanding aura ring that scales with the combo, hit-stop, camera shake, a white
flash on damaged enemies, knockback and floating multiplier text.

A run takes about 5 minutes.

Current size: **13.4 KB** of the 102,400 byte budget.

## Notes

The game is in Spanish. There was no budget for an English translation.

## Built for

Minimalist Hack — The 100KB Club.
