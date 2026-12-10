# v0.6.1 build sheet (release candidate)

Replaces v0.6.0-linux (drafted again: its APK could not translate shaders). Code at tag `v0.6.1`
on `max-perf` (Android 0.6.1, versionCode 7). Built here: Linux package, APK, source archive.
To build on the owner's machines: Windows zip, Mac zip / iPhone shell (shared fixes are in the
same tag; the Windows launcher cross-compiles with clang-cl, ~/winsdk).

## What is in it, over v0.6.0

| fix | commit | tested |
|---|---|---|
| Launcher rebuilds the game code when a new version is unpacked over an old one (#96) | 3a09904 | Linux: two updates over older installs (auto rebuild 194-203 s, game runs); Windows cross-compiled only |
| Windows mouse look: raw mouse input claimed back from SDL's thread (#93, #89) | 1273e92 | syntax-checked against the Windows SDK; **not run on Windows** |
| Ocean offset 32_32_FLOAT writeback (#105, @link2hearth) | b5d79d8 | reporter on Windows + Android; here: game runs, no beach scene |
| Phone menu x1.75 / x2 (#106) | de2990b | compiled (Android) |
| Linux launcher `--window_presenter=false` (#84, #118) | 6ef72f0 | Linux: launcher start, renders; **not run on a Deck** |
| Android XenosRecomp static + NEEDED check (#92) | 6249bca | APK's translator needs only libdxcompiler/libc/libm/libdl; S23 FE: 0 shader failures |
| Android heap tagging off in the build tools (#48) | 79f2557 | S23 FE on-phone build OK (not an S22) |
| Android CPU check (#38, #104) | 3f927f0 | S23 FE passes; no ARMv8.0 phone here |
| Android little cores from clocks (#88) | ee575a3 | already on origin/max-perf |
| Android in-pass resolves on by default (#94) | (at tag) | S23 FE, same save: gray tiles with them off, none with them on and with the final APK's default; exposure steady |

## Linux package

`gtav-recomp-linux-x64.tar.gz` 212,922,879 bytes, SHA-256
`bd5d7471640a762389f8853d6ccec69ba374916037c43248df71235cfefadb0c`; 811 files, 623 MB unpacked.
Compat container (`tools/release/compat/build.sh`, build id `v0.6.1`), packaged with
`--compat --llvm build/llvm-19.1.5-rel --licenses dist/v0.5.0/licenses --ios dist/v0.5.0/ios
--android dist/v0.6.1/android --tar`. `ios/` is still the 0.5.0 iPhone shell (the Mac builds the
0.6.1 one).

## APK

`GTAV.apk` 180,753,829 bytes, SHA-256
`98fa75c8191500675dfba922f1f0b3e098d987b4ac60e3764b22e52db0cfdbfc`, versionCode 7 / 0.6.1
(`build/android-dll` at the tag, `make_shell.sh`).

## Source

`gtav-recomp-src-v0.6.1.tar.xz` 134,313,252 bytes, SHA-256
`0b049be6805f574e35942bc95a483b9e511cd7871a6cd04d214cb156aeeb94ee`
(`make_source_archive.sh ... v0.6.1 rexglue-sdk thirdparty/XenosRecomp thirdparty/plume`).

## Checks

- **Fresh install from the discs** (Toshiba `gtav-install-0610`, `--cli --setup`, `GTAV_JOBS=4`):
  files checked, generated code matches the reference build (811 files), 407 files in 247 s,
  `data/game_built.txt` written. New game through the launcher (hidden, muted, A every 3 s):
  prologue bank, 3,667 shaders translated from an empty `data/spirv`, 3 frames with missing
  draws at the start.
- **Update over 0.6.0** (Toshiba `gtav-install-0600`, 0.6.1 test package unpacked over it): "new
  version" rebuild without discs (203 s), game runs, bank renders. **Update with the final
  tarball** over the 0.6.1 test install: rebuild 194 s, game reaches the bank (1,021 draws).
- **Phone (Galaxy S23 FE, Android 16):** 0.6.1 installed over 0.5.0 with `adb install -r`, 15 GB
  of game data kept; the app says it was updated, Install rebuilt the game on the phone (codegen
  matches, 406 files), the game started on the save; 0.5.0's shaders replaced by the stamp,
  translated again in ~7.5 min; gray tiles test above; portraits on the phone (incoming call)
  show the face; 38-43 fps in the city.
- **Taint scans** (`scan_release.sh`, the installs' `data/spirv` and `shader_cache` as sources):
  package and unpacked APK (741 files with kit.zip): **PASS, 0 failing**, the same short runs as
  0.6.0 (rexglue 112 B, librexruntime 72 B, gtav_fast / libgtav_fast 32 B, clang++ 24 B,
  gprlr_inline.h 16 B).
- **Performance:** no change on desktop hot paths (the mouse claim runs every 50 ms on Windows
  only; the writeback adds one format case). Phones run in-pass resolves again, as 0.5.0 did.

## Not tested here

Windows (mouse look, launcher update, the package itself), Mac, iPhone, Steam Deck, Mali, an
S22 (#48), an ARMv8.0 phone (#38).
