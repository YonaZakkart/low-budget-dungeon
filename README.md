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

Phase 1 of 6: interaction prototype. Event-driven rooms, a single action and the state machine
(`INTRO` → `ENTER_ROOM` → `EVENT` → `LEAVE_ROOM` → `ENDING`) are working. Combat arrives in Phase 3.

Current size: **4.7 KB** of the 102,400 byte budget.

## Notes

The game is in Spanish. There was no budget for an English translation.

## Built for

Minimalist Hack — The 100KB Club.
