# Verification

This project uses three kinds of evidence. A black-box comparison checks compatibility with the original build. Blood and SimHost cover boundary cases and lifecycle behavior. Live Minecraft runs check the real event path. A lack of visible mobs alone counts as no evidence of a veto.

## Reference build

The [pinned public binary](provenance.md) was run in an isolated Minecraft 1.21.1 GameTest environment with NeoForge 21.1.266 and Java 21. A separately authored probe created test mobs, moved them to fixed positions and posted the public placement, position, finalization and level-join events. It recorded the results alongside the time, weather, light channels, biome, difficulty and spawn reason. Another pass called NeoForge’s public spawn-finalization hook and attempted `addFreshEntity`, recording the returned boolean before discarding each test mob.

The 38 configuration runs produced 82,570 event observations and 3,978 insertion attempts. The event observations included 28,277 vetoes and the insertions included 33 rejections. A local comparison fed the recorded inputs and corresponding rules to the Blood evaluator and compared every result with the recorded decision. All 86,548 matched. As a negative control, changing the first expected decision caused the comparison to fail on that row. This comparison measures the rule model with known inputs. Live Marrow event routing is tested separately.

To reproduce the insertion grid, use three dimensions, an open cell and a cell under a roof, zombie, slime and cow, and all 17 `MobSpawnType` values. Set clear weather and midnight. The table counts rejected additions out of 306 per configuration.

| Rule configuration | Rejected | Observation |
| --- | ---: | --- |
| Default | 1 | Only the open Overworld zombie with reason NATURAL |
| Disabled | 0 | All additions succeeded |
| Default with altitude checking above Y 0 | 2 | Both Overworld zombie cells |
| Same altitude check without the dimension filter | 6 | Both zombie cells in each dimension |

The remaining reasons in this build were breeding, bucket, chunk generation, command, conversion, dispenser, event, jockey, mob summoned, patrol, reinforcement, spawner, spawn egg, structure, trial spawner and triggered. Those controls passed through. Placement and position checks retained their default result. A rejected finalization set both the canceled and spawn-canceled flags.

The light experiment placed a roof four blocks above the samples, with a glowstone source off to one side. Traversing the edge in one-block steps produced the following default zombie observations.

| Conditions | Raw sky | Block | Effective | Veto |
| --- | ---: | ---: | ---: | --- |
| Clear noon | 15 | 0 | 15 | Yes |
| Clear midnight | 15 | 0 | 4 | Yes |
| Clear midnight | 12 | 0 | 1 | Yes |
| Clear midnight | 11 | 0 | 0 | No |
| Clear midnight | 8 | 0 | 0 | No |
| Clear midnight | 1 | 1 | 1 | Yes |

The other reference runs varied individual light thresholds, altitude including negative Y, inverted comparisons, time and weather requirements, disabled conditions, mob categories, filter strings, multiple rules, all eight phases and four difficulties. Threshold sweeps separated the sky and block channels and identified thunder’s special light adjustment. The checked-in Blood tests exercise 144,000 clock samples against measured transition points across six combinations of rain and thunder intensity.

A separate check used Java 21’s standard regex engine with prefix matching as the oracle for 1,024 generated patterns in the supported subset. Each pattern was checked against 13 inputs, including an empty string, registry IDs and a holder-shaped string. All 13,312 comparisons agreed. This does not establish support for every construct in Java regex.

The original binary, its development environment and raw machine-specific logs are excluded from this repository. The full cross-version measurement is a separate experiment. The local command below runs the regression suite using only this repository and the indicated tools.

## Local suite

Set up the [build environment](../README.md), including `MARROW_SDK`, and run from the repository root.

```sh
python3 tools/verify.py.txt
```

The script uses disposable working directories. The `.txt` suffix keeps test helpers out of the mod’s compiled Blood package and compatible with Marrow’s source sandbox. Use `--pure` for Blood-only checks without the Marrow SDK.

The full path includes Blood checking, linting, unit tests, three seeded properties, a benchmark, a lint pass with the complete SDK, strict sandbox and wiring checks, Marrow tests with SimHost, source packaging, native fusion and artifact inspection. It verifies one server member, two permissions, five hooks, zero game assets and a valid digest. The generic Marrow item-conservation fuzzer can mount the mod but has **zero block targets** here. Its result only covers the harness and mount. The spawn-specific property tests exercise decisions and input handling.

The benchmark checks that a scalar predicate and the filter agree for every member of a 256-input mix. Both arms include input selection at noon and midnight. Neither includes SDK calls, registry construction, chunk access, world simulation or rendering. The separate test wrappers enforce zero heap allocations and zero buffer copies in the sampled default decision and matcher paths.

The development run passed 19 core tests in optimized native and AddressSanitizer builds, plus six SimHost cases in the full suite. A longer `--fuzz 8192` run passed 24,576 generated cases across three properties. In one 17-sample run on a shared x86-64 Linux host, the filter took a median 10.27 ns per iteration and the scalar predicate took 9.44 ns. These are local microbenchmarks. They cannot predict server tick time.

## Live fleet tests

These helpers require an existing authorized `marrow-fleet` setup. Supply a new output directory outside the checkout each time. Each invocation requests Marrow 0.3.25, a queue and concurrency one. Client cases use disposable worlds, strict input and log assertions and nonblank screenshot checks. Known offline account and Realms lookup messages are allowed. Windows clients currently support the cases without configuration staging.

```sh
python3 tools/fleet.py.txt server --hosts "$HOSTS" --out ../results/server
python3 tools/fleet.py.txt natural --hosts "$HOSTS" --out ../results/natural
python3 tools/fleet.py.txt fuzz --hosts "$HOSTS" --out ../results/fuzz
python3 tools/fleet.py.txt custom --hosts "$LINUX_HOST" --out ../results/custom
```

The dedicated server runs the port alone. It tests startup, freeze, stepping, unfreeze, command-created mobs, existence checks and restart. The client runs an integrated server with a separate read-only witness. The witness depends on the port, records the cancellation flag after the check and distinguishes it from a later finalization. It counts all matching callbacks and logs each distinct result once to avoid throttling.

Minecraft’s debug mob spawning command generates actual natural attempts in the controlled cells. The helper enables development commands only for these isolated clients. Random placement and later vanilla checks mean counts vary. Some permitted attempts never finalize. Each required positive control must have a finalization, each expected veto must carry the cancellation flag, and a contradictory observation fails the run.

| Client case | Required evidence |
| --- | --- |
| `natural` | Exposed midnight monster veto, dark-room, swamp slime, daylight creature and End finalizations |
| `channels` | Separate live checks at raw skylight 11 and 12 along a roof edge at midnight |
| `block` | An inverted Nether dimension selector and block-light rule allow level 0 and veto level 1 at the same location |
| `nether` | Nether finalization under positive block light alongside the two Overworld controls |
| `sources` | A command creates a skeleton, a dispenser uses a zombie spawn egg, and a spawner creates a creeper. Each reason is recorded and all three mobs must exist. |
| `guard` | An additional mod vetoes daytime creatures before this port runs, and the observer still sees its veto |
| `disabled` | An explicit empty array lets both dark and exposed natural spawns reach finalization |
| `explicit` | A custom JSON equivalent to the default policy exercises both name filters |
| `custom` | Two rules, including a monster veto in plains at midnight, daylight, moon and forest controls, and a separate creature veto |
| `weather` | A dry veto with rain and thunder exemptions |

The observer and the independent guard exist only in the temporary client fixtures. No player data is needed. SimHost covers the full reason and event-kind matrix, exact filter inputs, missing-data handling, malformed reloads and lifecycle transitions. Live tests do not force every special vanilla spawn path or every possible mod interaction.
