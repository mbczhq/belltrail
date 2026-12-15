# ✦ Belltrail
**A scavenger hunt through the town your players built**  
by mattbaconz · 1.0.0 · Paper · Java 21 on Minecraft 1.21.11

You hear a low bell. Your clue says *Where the bread rises*. Your friend runs straight to the harbour. Do you follow them?

Each player gets a private trail. A higher, faster chime means you're getting close. Walk into the sparks to find the next clue. The first player across the line gets bragging rights. Everyone who finishes gets 30 XP by default.

## Host your first hunt

1. Put `Belltrail-1.0.0.jar` in `plugins/` and start Paper. Belltrail runs on its own.
2. As an operator, **stand at the first destination**. Run one mark command there. Move to the next place before entering the next command.
3. Once you have three marks, run `/belltrail list` and `/belltrail start`. Click **Join the hunt** or type `/belltrail join`.

| Stand here | Enter this command |
|---|---|
| Bakery counter | `/belltrail mark Where the bread rises` |
| End of the pier | `/belltrail mark Last dry step before the sea` |
| Top of the clock tower | `/belltrail mark Look down on the town at noon` |

Leave at least five blocks between marks in the same world at the default radius. Try 20 to 50 blocks apart for a compact spawn. Add six or more and most players will visit a different mix. Belltrail never places blocks, changes inventories or teleports players. Use accessible landmarks and your existing travel rules. Flying or teleporting can shorten a route.

## During the round

- `/belltrail clue` repeats the current clue. The action bar also shows progress, temperature and remaining time. Stop briefly at the sparks. The plugin checks once a second.
- `/belltrail leave` pauses your route while the round clock keeps ticking. Rejoin or reconnect in the same round to keep your progress.
- `/belltrail stop` ends the round for everyone. `/belltrail undo` removes the most recent mark between rounds.
- `belltrail.play` defaults to everyone. `belltrail.admin` defaults to operators. The command alias is `/btrail`.

The first group gets different starting points until all marks have been used. Routes can overlap. A route never repeats a mark. Rank follows the order the server detects finishes, including finishes in the same second.

## Make it yours

Edit `plugins/Belltrail/config.yml` and restart. Default rounds last ten minutes with three stops. Set 2–64 stops and mark at least that many places. Keep clues under 73 characters. Short hints read best on smaller screens. Marks stay in `marks.yml` across restarts. An active hunt ends on restart.

Rewards are trusted console commands with `{player}` replaced by the finisher's name. Use `rewards: []` to disable them. Each finisher triggers the commands once per round. The plugin does not retry failed commands. Test custom payouts on a private server.

## Optional WorldEvents round

**Start [WorldEvents Core](https://modrinth.com/plugin/worldevents) once first** and let its normal event files generate. Then stop Paper. Copy the supplied `belltrail.yml` to `plugins/WorldEvents/events/belltrail.yml` alongside the existing files. Keep existing files intact. Start Paper, confirm your marks, then use `/wevent start belltrail` and `/wevent stop belltrail`. The preset is enabled and has weight 1. Review your event rotation before installing. Keep the duration in both files in sync.

Core 1.10.0 can run the included preset. If you'd like players to vote on the night's events, see [WorldEvents PRO](https://builtbybit.com/resources/worldevents-pro-scheduled-events.88756/). Belltrail works without a paid plugin.
