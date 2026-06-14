# TagPro Socket API Reference

## Group Socket (`/groups/<id>`)

### Incoming Events

| Event | Payload | Description |
|---|---|---|
| `you` | `player_id` (int) | Your own player ID, fired on connect |
| `member` | `{id, name, team, leader, auth, location, flair, mutedGroupIds}` | A player joined or was updated |
| `removed` | `{id}` | A player left or was kicked |
| `game` | `{gameServer, gameId}` | Game in progress info |
| `play` | — | Game is launching, redirect to `/games/find` |
| `setting` | `{name, value}` | A group setting changed |
| `servers` | `[{name, value}]` | Available servers list |
| `chat` | `{from, message, auth, color}` | Chat message received |
| `full` | — | Group is full |
| `banned` | — | You are banned |
| `groupKick` | — | You were kicked from the group |
| `loaded` | — | Group page is ready |
| `groupPreset` | preset string | Current preset value |
| `groupPresetResult` | bool | Whether a preset apply succeeded |

### Outgoing Events

| Event | Payload | Description |
|---|---|---|
| `chat` | string | Send a chat message |
| `team` | `{id, team}` | Move a player to a team (1=Red, 2=Blue, 3=Spectators, 4=Waiting) |
| `setting` | `{name, value}` | Change a group setting |
| `groupPlay` | — | Launch the game |
| `groupPresetGenerate` | — | Generate a preset string from current settings |
| `groupPresetApply` | preset string | Apply a preset |
| `leader` | player_id | Give leader to a player |
| `kick` | player_id | Kick a player |
| `takeover` | — | Mod/monitor takeover as leader |
| `endGame` | — | End the current game |
| `applyPersonalMute` | `{playerId}` | Mute a player |
| `removePersonalMute` | `{playerId}` | Unmute a player |
| `touch` | `"page"` | Keep-alive ping |

---

## Joiner Socket (`/games/find`)

Used to find and connect to a game after the group launches.

### Incoming Events

| Event | Payload | Description |
|---|---|---|
| `ready` | — | Joiner ready, send your selections |
| `JoinerSettings` | settings object | Joiner configuration |
| `ServerList` | `[{name, value, regions}]` | Available game servers |
| `WaitingForMembers` | `{timeLeft}` | Waiting for group members to join joiner |
| `WaitForEligibility` | `{timeLeft, loggedOut}` | Not eligible yet |
| `NotRankedEligible` | `{timeLeft}` | Not ranked eligible |
| `Full` | — | No server space available |
| `noServerSpace` | — | No space on any servers |
| `noSomeballs` | — | Someballs requirement not met |
| `FoundWorld` | `{gameId, ...}` | Game found, connect to game socket |
| `SendToPage` | `{url}` | Redirect to game URL |
| `joinerRankedReady` | `{seconds}` | Ranked match is ready |
| `GroupLeaderNotInTheJoiner` | — | Leader hasn't joined the joiner |
| `VPN` | — | VPN detected, blocked |
| `Banned` | — | You are banned |
| `serverStatsUpdated` | stats object | Server stats update |

### Outgoing Events

| Event | Payload | Description |
|---|---|---|
| `JoinerSelections` | `{regions, gameModes, spectate}` | Send region/mode preferences |
| `pings` | ping results array | Ping results to game servers |
| `leaveJoiner` | — | Leave the joiner intentionally |

---

## Game Socket (`/game`)

### Incoming Events

| Event | Payload | Description |
|---|---|---|
| `id` | `{id, ...}` | Your player ID on game connect |
| `settings` | settings object | Game settings |
| `tips` | tips array | Tutorial tips |
| `teamNames` | `{redTeam, blueTeam}` | Team name overrides |
| `gameId` | string | Current game ID |
| `ghostMode` | bool | Ghost mode state |
| `gravityWellForce` | float | Gravity well force value |
| `clientInfo` | `{host, port, ...}` | Server info |
| `map` | map object | Full map data |
| `bulk` | `{player updates, tile updates}` | Bulk state update |
| `p` | `[{id, x, y, ...}]` | Player position/state updates |
| `pr` | player object | Player position reply |
| `object` | `{id, ...}` | Dynamic object update (flags, bombs, powerups) |
| `playerLeft` | `{id}` | Player disconnected |
| `removeQuitter` | `{id}` | Player removed as quitter |
| `arrivedInGame` | — | You have successfully joined |
| `spectator` | bool | Your spectator state |
| `spectators` | int | Current spectator count |
| `eventFlairs` | flair array | Cosmetic event flairs |
| `time` | `{time, ...}` | Game clock update |
| `clocksync` | `{time}` | Clock sync |
| `sound` | `{sound}` | Play a sound |
| `stopSound` | `{sound}` | Stop a sound |
| `score` | `{r, b}` | Score update (red, blue) |
| `chat` | `{from, message, toAll, asMod}` | In-game chat message |
| `end` | `{winner, ...}` | Game ended |
| `postGameStats` | stats object | End of game statistics |
| `mapRating` | `{rating}` | Map rating update |
| `preferredServer` | string | Preferred server response |
| `sendPreferred` | — | Server preference prompt |
| `updatePersonalMute` | mute list | Your personal mute list |
| `groupId` | string | Group ID |
| `full` | — | Server full |
| `private` | — | Private server |
| `duplicate` | — | Duplicate connection detected |
| `banned` | — | You are banned |
| `vpn` | — | VPN detected |
| `disconnectReason` | `{reason}` | Why you were disconnected |
| `rankedTransition` | `{seconds}` | Ranked match starting |
| `rankedRedirectRefresh` | — | Ranked redirect |

### Outgoing Events

| Event | Payload | Description |
|---|---|---|
| `p` | `{id, k, t}` | Send player input/position |
| `chat` | `{toAll, asMod, asMonitor, message}` | Send a chat message |
| `mark` | — | Place a mark on the map |
| `resetMap` | — | Reset the map |
| `cancelVoid` | — | Cancel void |
| `spectate` | player_id | Spectate a specific player |
| `switch` | — | Switch teams |
| `mapRating` | float | Rate the current map |
| `preferredServer` | string | Set preferred server |
| `kick` | `{playerId}` | Kick a player (mod only) |
| `mute` | `{playerId}` | Mute a player (mod only) |
| `applyPersonalMute` | `{playerId}` | Personal mute a player |
| `removePersonalMute` | `{playerId}` | Remove personal mute |
| `markNewPlayerExperienced` | `{playerId}` | Mark player as experienced (mod only) |
| `modSpectate` | — | Mod spectate mode |
| `playerRankedReady` | — | Ready up for ranked match |
| `touch` | `"game"` | Keep-alive ping |

---

## Launcher Socket (`/launcher/<id>`)

Used for ranked game and group launch flow.

### Incoming Events

| Event | Payload | Description |
|---|---|---|
| `launcherStatus` | `{waitingForOTPlayer, sentToGame, mapVotingEndsAt, launchingAt, id}` | Current launcher state update |

---

## Team Values

| Value | Meaning |
|---|---|
| `1` | Red |
| `2` | Blue |
| `3` | Spectators |
| `4` | Waiting |

---

## Group Setting Names

> All values are sent and received as **strings**, including booleans (`"true"`/`"false"`) and numbers (`"3000"`).

### Core

| Setting | Default | Values | Description |
|---|---|---|---|
| `groupName` | — | any string | Group display name |
| `isPrivate` | `"false"` | `"true"` / `"false"` | Private vs public group |
| `discoverable` | — | `"true"` / `"false"` | Show in group browser |
| `selfAssignment` | — | `"true"` / `"false"` | Players can assign themselves to teams |
| `serverSelect` | — | `"true"` / `"false"` | Manual server selection |
| `server` | — | server name string | Specific server when `serverSelect` is enabled |
| `regions` | — | comma-separated region strings | e.g. `"us-e,us-w"` |
| `selectMaps` | — | `"true"` / `"false"` | Enable map selection dropdown |
| `map` | — | map name, `"random"`, `"random_ctf"`, `"random_nf"`, `"fm_id/<id>"`, `"upload/<name>"` | Active map |
| `mode` | `"classic"` | `"classic"`, `"gravity"`, `"racing"`, `"eggball"`, `"iceHockey"` | Game mode |
| `laps` | `"3"` | integer string | Lap count (racing mode only) |
| `time` | `"6"` | integer string | Time limit in minutes |
| `caps` | `"0"` | integer string | Cap limit (0 = unlimited) |
| `mercyRule` | `"3"` | integer string | Mercy rule cap difference (0 = disabled) |
| `overtime` | `"false"` | `"true"` / `"false"` | Overtime enabled |
| `analytics` | — | `"true"` / `"false"` | Analytics enabled |
| `mapTestingMode` | `"false"` | `"true"` / `"false"` | Map testing mode |
| `noScript` | `"false"` | `"false"` (Allow), `"true"` (Disable) | User scripts / competitive mode |

### Physics

| Setting | Default | Values | Description |
|---|---|---|---|
| `accel` | `"1"` | `"0.1"` to `"3"` in steps of `0.1` | Acceleration multiplier |
| `topspeed` | `"1"` | `"0.1"` to `"3"` in steps of `0.1` | Top speed multiplier |
| `bounce` | `"1"` | `"0.1"` to `"3"` in steps of `0.1` | Bounciness multiplier |
| `gravityWellForce` | `"1"` | `"-3"` to `"3"` in steps of `0.25`, skipping `"0"` | Gravity well force; negative = repulsion |
| `jumpLimit` | `"2"` | `"0"`–`"5"`, `"51"` for unlimited | Max jumps per player |
| `speedLimit` | `"true"` | `"true"` / `"false"` | Jumps restricted by speed |
| `isPlayerJumpResetEnabled` | `"false"` | `"true"` / `"false"` | Jumps reset on landing on a player |

### Respawn / Timing

The shared respawn time options (ms) are: `"0"`, `"1000"`, `"1500"`, `"2000"`, `"3000"`, `"5000"`, `"7000"`, `"10000"`, `"15000"`, `"20000"`, `"30000"`, `"45000"`, `"60000"`, `"90000"`, `"120000"`, `"180000"`, `"300000"`, `"420000"`, `"600000"`, `"900000"`, `"3600000"`.

The powerup duration options (ms) are: `"0"`, `"1000"`, `"2000"`, `"3000"`, `"5000"`, `"7000"`, `"10000"`, `"12000"`, `"15000"`, `"18000"`, `"20000"`, `"30000"`, `"45000"`, `"60000"`, `"90000"`, `"120000"`, `"180000"`, `"300000"`, `"420000"`, `"600000"`, `"900000"`, `"3600000"`.

| Setting | Default | Values | Description |
|---|---|---|---|
| `playerRespawnTime` | `"3000"` | shared respawn time options | Player respawn time in ms |
| `speedPadRespawnTime` | `"10000"` | shared respawn time options | Boost pad respawn time in ms |
| `dynamiteRespawnTime` | `"30000"` | shared respawn time options | Bomb respawn time in ms |
| `powerupRespawnTime` | `"60000"` | shared respawn time options | Powerup respawn time in ms |
| `powerupJukeJuiceDuration` | `"20000"` | powerup duration options | Juke juice active duration in ms |
| `powerupRollingBombDuration` | `"20000"` | powerup duration options | Rolling bomb active duration in ms |
| `powerupTagproDuration` | `"20000"` | powerup duration options | TagPro powerup active duration in ms |
| `overtimeRespawnIncrement` | `"3000"` | `"0"` to `"10000"` in steps of `1000` | Respawn time added per OT period in ms; `"0"` = disabled |
| `potatoTime` | `"0"` | `"0"`, then `"5000"` to `"175000"` in steps of `5000` | Potato timer in ms; `"0"` = disabled |

### Powerups

| Setting | Default | Values | Description |
|---|---|---|---|
| `powerupDelay` | `"true"` | `"true"` / `"false"` | Delay powerup spawns for 1 respawn cycle |
| `powerupTagPro` | `"true"` | `"true"` / `"false"` | TagPro powerup enabled |
| `powerupJukeJuice` | `"true"` | `"true"` / `"false"` | Juke juice powerup enabled |
| `powerupRollingBomb` | `"true"` | `"true"` / `"false"` | Rolling bomb powerup enabled |
| `pupIndicators` | `"true"` | `"true"` / `"false"` | Next powerup spawn indicators shown |
| `jukeJuiceBoost` | `"false"` | `"true"` / `"false"` | Juke juice spacebar boost enabled |
| `jukeJuiceBoostPower` | `"70"` | `"0"` to `"100"` in steps of `5` | Juke juice boost power (%) |
| `rollingBombForceMultipler` | `"1"` | `"0.5"` to `"3"` in steps of `0.1` | Rolling bomb force multiplier |
| `rollingBombDistanceMultipler` | `"1"` | `"0.5"` to `"3"` in steps of `0.1` | Rolling bomb distance multiplier |
| `rollingBombBehavior` | `"default"` | `"default"`, `"classic"` | Rolling bomb behavior mode |
| `spacebarDetonateAll` | `"false"` | `"true"` / `"false"` | Spacebar detonates all rolling bombs |
| `combinejjrb` | `"false"` | `"true"` / `"false"` | Combine juke juice and rolling bomb effects |
| `tagproMaxTags` | `"0"` | `"0"`–`"5"` | Max tags for TagPro powerup; `"0"` = unlimited |

### Game Behavior

| Setting | Default | Values | Description |
|---|---|---|---|
| `lastPossession` | `"disabled"` | `"disabled"`, `"always"`, `"tied"`, `"winnable"`, `"tiedOrWinnable"` | Last possession clutch time rule |
| `ghostMode` | `"disabled"` | `"disabled"`, `"noPlayerCollisions"`, `"noTeamCollisions"`, `"noEnemyCollisions"`, `"noMarsBallCollisions"`, `"noPlayerOrMarsCollisions"` | Ghost/collision mode |
| `gravity` | — | `"true"` / `"false"` | Gravity enabled (experimental) |
| `poosts` | `"true"` | `"true"` / `"false"` | Pop and portal boosts enabled |
| `kissingFCs` | `"true"` | `"true"` / `"false"` | Flag carriers can kiss (swap flags) |
| `kissingTPs` | `"true"` | `"true"` / `"false"` | TagPro holders can kiss |
| `respawnWarnings` | `"true"` | `"true"` / `"false"` | Respawn warnings enabled |
| `overtimeJukeJuice` | `"true"` | `"true"` / `"false"` | Bonus juke juice active during overtime |
| `eggballLosingTeamStarts` | `"true"` | `"true"` / `"false"` | Losing team starts with the egg |
