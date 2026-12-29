# Spawn policy and rule reference

## When the mod runs

The port handles Marrow’s server-side `EntitySpawn` hook. It considers only the **NATURAL** reason at an ordinary check or the insomnia phantom check. A prior cancellation or chunk-generation flag causes an immediate return. Finalization notifications, general additions, patrols and village-siege setup pass through. Vanilla placement, mob caps and the other installed mods remain in force.

The original v1a build vetoed at NeoForge finalization. Marrow’s finalization callback is read-only, so this port vetoes at the preceding cancellable check. This can reject an attempt earlier, before Minecraft has finished its own checks. The phantom event can use a target player’s position instead of an eventual mob position. A mod that bypasses the normal checks or supplies only a generic addition event is outside this hook’s coverage.

World-read access supplies event data, loaded chunks, registry identifiers, weather, time, biome and light. Marrow requires world-write permission for `Core.cancel_event()`. The mod does not write to the world, file system or save data directly. It reads the scoped setting with `Core.cfg_get_str`.

## How to evaluate a rule

1. Skip disabled rules and rules whose filters exclude the candidate.
2. Check each enabled requirement. A single failed requirement vetoes the attempt.
3. Continue through the array until a rule vetoes. If none vetoes, leave the current decision alone.

The switches in a **custom** object default to false. Missing numeric thresholds default to zero. A rule with filters alone has no effect. The **built-in** rule selects the monster category, excludes `minecraft:slime`, `minecraft:the_end` and `minecraft:the_nether`, and checks `LightLevel` against zero. The three IDs use direct comparisons on a fresh install. For unusual mods adding punctuation-suffixed IDs in the Minecraft namespace, use explicit word-boundary patterns if you need v1a’s regex behavior there.

### Scope and exemptions

| Key | Effect when enabled |
| --- | --- |
| `Disabled` | Skip the entire rule. |
| `Monster` | Select the monster spawn category. This includes some neutral mobs. |
| `Living` | Select all categories except miscellaneous. |
| `Animal` | Select creature and miscellaneous categories. In the v1a tests this included villagers and iron golems and excluded fish and bats. |
| `Difficulty` | Restrict to 1 Peaceful, 2 Easy, 3 Normal or 4 Hard. |
| `MoonPhase` | Restrict to one of eight phases. 1 is full moon, 5 is new moon and 8 is waxing gibbous. |
| `DisabledWhenDay`, `DisabledWhenNight` | Skip at the specified time of day. |
| `DisabledWhenSunny`, `DisabledWhenRaining`, `DisabledWhenThundering` | Skip during the specified weather. |

Category switches intersect. For instance, `Animal` and `Living` together select only the creature category. The classification uses Marrow category ordinals and can differ for modded entities. Zero and out-of-range integer values for difficulty and moon phase impose no restriction.

### Name filters

| Enable | Pattern string | Invert |
| --- | --- | --- |
| `UseMobFilter` | `mobFilter` | `InvertedMobFilter` |
| `UseDimensionFilter` | `dimensionFilter` | `InvertedDimensionFilter` |
| `UseBiomeFilter` | `biomeFilter` | `InvertedBiomeFilter` |

Normally a match **exempts** the candidate from this rule. An inverted filter applies the rule **only to matches**. All three filters are independent. Enable only the ones you intend to use.

Matching is case-sensitive and starts at the first character. `minecraft:zom` matches `minecraft:zombie`, while `zombie` and `ombi` do not. Use `$` for an exact ending or `.*` before a substring. JSON strings need two backslashes for one regex backslash.

Biome matching in v1a starts at the display text of the biome holder. A bare `minecraft:plains` pattern misses it. Use `.*minecraft:plains\\]` in JSON to select that exact ID before the closing bracket. For example, this rule applies only to plains monsters above Y 64.

```ini
rules = {"Monster":true,"UseBiomeFilter":true,"InvertedBiomeFilter":true,"biomeFilter":".*minecraft:plains\\]","Checking_Altitude":true,"Altitude":64}
```

The port builds the stable holder shape `Reference{ResourceKey[minecraft:worldgen/biome / minecraft:plains]=net.minecraft.world.level.biome.Biome@0}`. The zero replaces a Java object identity that changes between launches. Patterns tied to that identity are not portable.

The bounded ASCII matcher supports literals, dot, bracket classes and ranges, negation, alternation, ordinary or noncapturing groups, `^`, `$`, `\A`, `\z`, `\Z`, `\b`, `\B`, `\w`, `\d`, `\s` and their uppercase complements. Repetitions include `?`, `+`, `*`, `{n}`, `{n,}` and `{n,m}`. Lazy repetitions have the same membership test. There are no captures, backreferences, lookarounds, inline flags, Unicode properties or nested character-class operations. This is a subset of Java regex syntax.

### Numeric checks

| Enable | Threshold | Invert |
| --- | --- | --- |
| `Checking_LightLevel` | `LightLevel` | `InvertedLightLevelChecking` |
| `Checking_BlockLight` | `BlockLight` | `InvertedBlockLightChecking` |
| `Checking_SkyLight` | `SkyLight` | `InvertedSkyLightChecking` |
| `Checking_Altitude` | `Altitude` | `InvertedAltitudeChecking` |

Normally a value **above** its threshold vetoes the spawn. Inversion vetoes values **at or below** the threshold. Altitude is the floored block Y coordinate and may be negative.

Block light is the local block channel. Sky light is the raw sky channel reduced by time and weather, floored at zero. Overall light is the larger of block light and adjusted sky light. In the Overworld at clear midnight, darkening is 11. Raw sky light of 11 then contributes zero and 12 contributes one. Full thunder uses a darkening of 10 for the light checks, even at midnight. The two fixed vanilla dimensions contribute zero sky light to reproduce the reference environment.

### Time and weather checks

Enabling `Day`, `Night`, `Sunny`, `Raining` or `Thundering` **requires** that condition. All enabled checks must hold. In the Overworld daylight follows the modeled sky darkening before the thunder light override. A value below 4 counts as day. Rain uses an intensity greater than 0.2 and thunder greater than 0.9. Sunny requires neither. The Nether and End are treated as dry and outside daytime. For moon filters there, the mod uses the Overworld’s day counter.

The calculation models the measured 1.21.1 solar cycle from the current world snapshot. Custom dimensions use the Overworld calculation with their own clock and weather. Custom calendars, sky renderers, weather mods, transitions between snapshots and altered dimension properties can produce differences.

## Bounds and lifecycle

* One JSON value can contain up to 64 rules and 65,536 UTF-8 bytes. Numeric inputs are signed 32-bit integers. A filter requires a pattern string when enabled. Each pattern admits up to 512 printable ASCII bytes, 16 nested groups, repetition counts through 256 and 1,024 compiled states. Inputs over 1,024 bytes do not match.
* The loader reads the single `rules` key. A parse or validation failure logs a warning and keeps the previous policy. Unknown keys are ignored. Legacy `Mob` and `Tameable` did not change the v1a probes. `DisabledUnderBloodmoon` has no effect without an integration. Enabled `UseLunarNameFilter` is rejected because named lunar events postdate this target.
* Mob and biome matches are cached by registry ID, with the lookup tables refreshed when the data revision changes. World load clears the caches. A changed valid configuration replaces all rules together. Shutdown releases server state.
* If a required dimension name, registry entry, biome, light chunk or clock snapshot is unavailable, rules depending on it are skipped. Unrelated checks in other rules still run. The mod never loads a chunk to inspect a spawn.
* Every decision is synchronous. Freeze and step require no timer, work queue or catch-up pass. The simulated tick scheduler and kit would add lifecycle work without providing a place to defer a veto. Neither is a dependency.
