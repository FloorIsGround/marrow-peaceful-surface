# Provenance

The compatibility target is zlainsama’s [PeacefulSurface 1.21.1-v1a for NeoForge](https://www.curseforge.com/minecraft/mc-mods/peacefulsurface/files/6027513), CurseForge file 6027513. This project is an unofficial implementation in Blood.

| Reference | SHA-256 |
| --- | --- |
| Public v1a NeoForge archive | `1e72e9545430fa29a7f21442de1051d0b0940556280fbe63560caedeba73dd1a` |
| MIT notice in that archive | `824338dc4775263d73a96f59ece02fd432020f6a79be478dda7715d9d940a3df` |

The notice matched the [upstream license at ea479f5](https://github.com/zlainsama/PeacefulSurface/blob/ea479f5c4f38f0a7bb83afe8b2fe7615ac9e85d0/LICENSE.txt). The same [MIT notice](../LICENSE-upstream.txt) is included here. The [port license](../LICENSE) covers the new code.

The inputs were the [configuration wiki](https://github.com/zlainsama/PeacefulSurface/wiki), the [default rule documentation](https://github.com/zlainsama/PeacefulSurface/wiki/DefaultRule.json), public release metadata, the archive’s declarative rule and metadata, and black-box observations from an isolated game test. The tested release takes precedence over later additions to the wiki.

The reference mod ran as an unmodified binary. The port was written independently without consulting upstream implementation source, class files, decompiler output or translated implementations. The only upstream file included here is the license notice. The package includes no game files, reference binaries, textures, logos or audio. The release screenshots come from separate Marrow test worlds. The identifiers in the policy and fixtures refer to Minecraft’s own registries.

The runtime targets are [Marrow 0.3.25](https://github.com/MarrowMC/marrow/releases/tag/v0.3.25), Blood [0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26) and Minecraft 26.4.1. The port uses the Marrow SDK and the Blood standard library. The optional test helpers use Python’s standard library and the external commands described in [verification](verification.md).
