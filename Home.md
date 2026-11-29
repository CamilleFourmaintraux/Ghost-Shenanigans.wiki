# Ghost Shenanigans

Server-side haunted ambience for Minecraft **1.21.11** (Fabric) that never griefs your world.
No block is broken or placed, no item is touched. Clients need nothing installed.

## Mechanics

| Mechanic | What happens |
|---|---|
| **Intruder** | A closed door that no player can see opens, as if something walked in. After a short moment it closes again behind the intruder, unless a player looked at the door in the meantime: then it stays open. |
| **Poltergeist** | A door opens and closes several times in a row at an irregular pace, watched or not. It always ends in the state it started in. If a player grabs the door during the fit, the player's choice stays. |
| **Nearby footsteps** | A few invisible steps somewhere near the player, then silence. Each step uses the sound of the real block under it. |
| **Following footsteps** | Steps follow the player along the exact path they just walked, so the sound always matches the ground behind them. They stop when the player turns around and come back when the player moves on. |
| **Approaching mining** | Underground only (no sky light): something digs a 1x2 tunnel through the rock toward the player. Only the sounds of the real blocks are played. |

Door events behave like real doors: everyone hears them and sculk sensors react to them.
Doors powered by redstone are always left alone.

## Configuration

`config/ghost_shenanigans.json`, also editable in game with Mod Menu + Cloth Config (both optional).

| Option | Default | Description |
|---|---|---|
| `doorIntrusionsPerHour` | 1.0 | Average intruder events per hour of play, per player. 0 disables. |
| `poltergeistsPerHour` | 0.25 | Average poltergeist events per hour. 0 disables. |
| `doorSelection` | `NEAR_PLAYER` | `NEAR_PLAYER`: any door in range. `NEAR_SPAWN_POINT`: only doors also close to the player's own bed or respawn anchor. |
| `doorSearchRadius` | 16 | Max distance (blocks) between the player and a haunted door (4 to 32). |
| `homeRadius` | 32 | `NEAR_SPAWN_POINT` only: max distance between the door and the spawn point (8 to 128). |
| `allowIronDoors` | true | Whether doors that need redstone (iron doors) can be haunted. |
| `nearbyFootstepsPerHour` | 2.0 | 0 disables. |
| `followingFootstepsPerHour` | 1.0 | 0 disables. |
| `approachingMiningPerHour` | 1.5 | 0 disables. Only rolls while the player is underground. |
| `phantomSoundsHeardByEveryone` | false | Off: only the haunted player hears footsteps and mining. On: everyone nearby hears them. |

Each mechanic rolls once per second and per player with a chance of `rate / 3600`.
A player has at most one event at a time; if a mechanic cannot happen right now (no door around, not underground...), the roll is skipped.

## Building

```
./gradlew build
```

The jar is in `build/libs/`. Requires Java 21. Mappings: Yarn `1.21.11+build.3`.
