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

Phase 2 of 6: rendering and style. Event-driven rooms, a single action and the state machine
(`INTRO` → `ENTER_ROOM` → `EVENT` → `LEAVE_ROOM` → `ENDING`) work, and the dungeon is drawn from
code: a 12-colour palette, brick walls, stone tiles, torches, a hooded hero and two enemy
archetypes, with walk, idle and torch animations. Combat arrives in Phase 3.

Current size: **6.3 KB** of the 102,400 byte budget.

## Notes

The game is in Spanish. There was no budget for an English translation.

## Built for

Minimalist Hack — The 100KB Club.
