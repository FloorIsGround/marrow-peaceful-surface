# Peaceful Surface for Marrow

An unofficial, server-side Blood port of [zlainsama’s PeacefulSurface v1a](https://www.curseforge.com/minecraft/mc-mods/peacefulsurface/files/6027513) for **Minecraft 26.4.1** and **Marrow 0.3.25**.

Out of the box, monsters need **zero effective light** to spawn naturally. An open field still receives light at midnight. A deep enough roof or cave can be dark enough even if some raw skylight reaches it. Slimes, the Nether and the End are exempt. Passive mobs, commands, spawn eggs and spawners keep their ordinary behavior.

The mod can veto a spawn. It never forces one, removes existing mobs or reverses another mod’s veto. It has no tick loop, custom UI, assets or network messages.

<!-- release-gallery -->
![With default rules, no monsters appear in the test field at midnight. Night vision makes the scene visible.](docs/media/meadow.png)

[Download 0.1.0](https://github.com/FloorIsGround/marrow-peaceful-surface/releases/tag/v0.1.0) · Server or single-player host · [Release checks](release/README.md)

<details>
<summary>More gameplay screenshots</summary>

![With the filter disabled, natural spawn trials populate the same open field.](docs/media/control.png)

With the filter disabled, natural spawn trials populate the same open field.

![With default rules, monsters can still appear in the dark room below the field.](docs/media/room.png)

With default rules, monsters can still appear in the dark room below the field.

</details>

<!-- /release-gallery -->

## Build and install

Use [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26) and the matching [Marrow 0.3.25 runtime and SDK](https://github.com/MarrowMC/marrow/releases/tag/v0.3.25). Put those binaries on `PATH`, set `MARROW_SDK` to the runtime’s SDK directory, and configure `BLOOD_CC` for your Blood toolchain if needed. Run from the repository root.

```sh
marrow check . --blood --sandbox --strict-wiring
marrow test .
mkdir -p ../surface-build
marrow pack . -o ../surface-build
marrow fuse . --compile --sandbox --check-sides -o ../surface-build/peaceful-surface.clot
```

Use the `.marrow` source package with a compatible Marrow pack builder, or select the compiled `.clot` in a matching native runtime. For a multi-mod source build, include this directory as one member of the mods directory before fusing. A local integrated server can use the same mod. No NeoForge installation or original JAR is required.

## Configure

The built-in policy works without a file. To replace it, put a single `rules` entry in the server or integrated game directory’s `config/peaceful-surface.bcfg`. Give it a JSON object or an array on **one line**. An empty array disables the filter. A blank or absent value restores the built-in policy.

This example applies a light limit of 1 while retaining the three default exemptions.

```ini
rules = {"Monster":true,"Checking_LightLevel":true,"LightLevel":1,"UseMobFilter":true,"mobFilter":"minecraft:slime$","UseDimensionFilter":true,"dimensionFilter":"minecraft:the_(nether|end)$"}
```

Each object starts with its switches off. An exemption applies only to its own rule. Any other applicable rule can still block the spawn. For example, these two rules restrict all monsters in every dimension above Y 90 and prevent natural creature spawns at night.

```ini
rules = [{"Monster":true,"Checking_Altitude":true,"Altitude":90},{"Living":true,"Animal":true,"Day":true}]
```

To combine existing v1a rule files, run the stand-alone converter with Python 3.10 or later. It prints one line for the config and leaves the inputs untouched.

```sh
python3 tools/convert.py.txt DefaultRule.json CaveRule.json
```

Restart the server to pick up the file, or use Marrow’s configuration reload if available. Check for `Peaceful Surface ready` and the expected rule count. If a rule fails validation the previous policy remains active, initially the built-in policy.

See [rule semantics and differences](docs/behavior.md) for all keys, prefix matching, the biome-holder quirk, compatibility limits and missing-data behavior. See [verification](docs/verification.md) for the reference measurements and reproducible tests.

## Attribution

This is an independent implementation. It is unaffiliated with zlainsama, MarrowMC, Mojang or Microsoft. The Blood code and test tools use the [MIT license](LICENSE). The [original MIT notice](LICENSE-upstream.txt) is preserved for attribution. See [provenance](docs/provenance.md) for the exact reference build and clean-room boundary.
