# hakuX-based

> **Temporary community bridge fork of [rfandango/hakuX](https://github.com/rfandango/hakuX)**
>
> `hakuX-based` rolls selected open upstream `hakuX` pull requests and core emulation backports from [crazyriddler/xbased](https://github.com/crazyriddler/xbased) into ready-to-install Android APKs while waiting for fixes to land upstream.
>
> - **Downloads:** Grab signed APKs from [GitHub Releases](https://github.com/sharkusk/hakuX/releases).
> - **Two release APKs:**
>   - `hakuX-based-<version>.apk` — package `com.sharkusk.hakux_based`, launcher name **hakuX-based**. Installs beside official hakuX and leaves that app and its saves alone.
>   - `hakuX-<version>.apk` — package `com.rfandango.haku_x`, launcher name **hakuX**. This is the identity official hakuX registers, so ES-DE and other frontends that launch official hakuX find this build. It does not install beside official hakuX. Uninstall the official app first (Android will not update it in place: this build uses the hakuX-based signing key). Uninstalling official hakuX deletes its private saves unless they were exported.
> - **Upstream-first:** `master` stays a clean mirror of `rfandango/hakuX:master`, and every backport lives on its own single-topic branch off `master` so fixes can be upstreamed individually.
> - **Credits & GPLv3:** Full credit to [rfandango](https://github.com/rfandango/hakuX), [crazyriddler/xbased](https://github.com/crazyriddler/xbased), [xemu](https://github.com/xemu-project/xemu), and all community PR authors. Licensed under GPLv3+ ([COPYING](COPYING)).
> - **Free software:** Like official `hakuX`, `hakuX-based` is 100% free and open source — never pay for it.

### Highlights over upstream `hakuX` v1.3.0
- **19 community `hakuX` PRs + PR #53:** Small-target coherence fix (*Tony Hawk's American Wasteland* crash), DVD structure, texture/memory/shader fixes, MCPX APU improvements, and more.
- **14 `xbased` core backports:** Bump-mapped water & signed texture filtering (*Burnout 3*, *Fable*), async HDD writes with write-buffer snapshotting & background cache cleanup, NV2A single-rounded vertex dot products & clip-Z (*JSRF*, *Splinter Cell: Pandora Tomorrow*), 720p/1080i raster line count (*Soulcalibur II*), past-due timer catch-up (*Def Jam: Fight for NY*), draw-arena GPU-wait protection, MMIO `CMP`/`TEST` fast path (*PGR*), `zread` row pitch (*Max Payne 2*), linear fog default (*Whiplash*), 42-char FATX disc lookup fallback (*Midnight Club 3*), amortized Vulkan texture retirement (*Forza Motorsport*), 512-byte mod patch limit + 4 new mods, GP 5.1-to-stereo downmix, and `MON_VP` stereo speaker-bin folding.
- **ARM64 DSP56300 JIT & Audio DSP (GP) enabled by default:** Native AArch64 JIT recompiler for the Xbox MCPX GP DSP (~5–12× faster than the C interpreter) plus DSP56300 accuracy fixes ported from `xbased`. **Audio DSP (GP)** is on by default for accurate game mixing, reverb/effects, and volume sliders (*Tony Hawk's American Wasteland*, *Burnout 3*, etc.), with automatic fallback to VP mix if a game's DSP program stalls — and a global/per-game toggle under **Settings → Console → Audio DSP (GP)**.

---

# hakuX

hakuX runs original Xbox games on Android (arm64), tuned for Adreno GPUs.

Its core runs the game's x86 code on a JIT (a FEX fork) under a
reimplementation of the Xbox kernel, and draws by decoding the push buffer
the game's own Direct3D sends the NV2A into Vulkan. Audio is the MCPX APU,
ported from xemu.

## hakuX is free

hakuX is free, and always will be. The only official download is
[hakuX's GitHub releases](https://github.com/rfandango/hakuX/releases).

If you paid for hakuX in any way, shape or form, you were scammed. That
includes a store purchase, a subscription, an in-app unlock, a "premium"
build, or an app that repackages it. Ask for a refund wherever you paid, and
get hakuX here for free.

## Requirements

- An arm64 Android device with Vulkan. Custom Turnip drivers can be loaded
  for Adreno GPUs.
- Your own game images (ISO or XISO), dumped from discs you own.

No BIOS, MCPX ROM or hard disk image is needed. hakuX doesn't include any
copyrighted Xbox software.

## Building

See [android/README.md](android/README.md).

## License

hakuX is free software under the GNU General Public License, version 3 or
later ([COPYING](COPYING)): anyone who distributes it, or a work based on it,
must make the complete source available under the same license. The code
ported from xemu (the MCPX APU) and the third-party components keep their
own licenses, listed in [LICENSE](LICENSE) and [licenses/](licenses/).

## Notes

- hakuX is not affiliated with Microsoft.
