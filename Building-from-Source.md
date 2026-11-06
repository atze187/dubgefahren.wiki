# Building from Source

## Requirements

- Windows 10/11 x64 with Visual Studio 2022 or 2026 and the **Desktop development with C++** workload (includes MSVC and CMake), or
- macOS 11 or newer with the Xcode command line tools, CMake 3.25+ and Ninja (so far only built on GitHub Actions), or
- Linux x86_64 with GCC or Clang (C++20), CMake 3.25+, Ninja and the JUCE development packages (so far only built on
  GitHub Actions, Ubuntu 22.04). On Debian/Ubuntu: `libasound2-dev libjack-jackd2-dev ladspa-sdk libfreetype-dev
  libfontconfig1-dev libx11-dev libxcomposite-dev libxcursor-dev libxext-dev libxinerama-dev libxrandr-dev
  libxrender-dev libglu1-mesa-dev mesa-common-dev`. The tests open windows, so on a machine without a display run
  them under `xvfb-run`; the dialogs need a window manager (CI uses `tools/ci/xvfb-wm.sh`, which starts openbox).
- Git

JUCE 8.0.15 and Catch2 are fetched automatically by CMake on the first configure.

## Build, test, install

```powershell
git clone https://github.com/atze187/dubgefahren.git
cd dubgefahren
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1 all
```

| Command | What it does |
|---|---|
| `configure` | CMake configure (Visual Studio generator, x64) |
| `build` | Build (configures first if needed) |
| `test` | Build and run all tests (CTest) |
| `install` | Build and copy the plugin to `%CommonProgramFiles%\VST3` — run in an **administrator** PowerShell; never overwrites an existing config |
| `validate` | Build Steinberg's VST3 validator and run it on the plugin, then pluginval (strictness 5) if `tools\bin\pluginval.exe` exists |
| `all` | configure + build + test |

Option: `-Config Debug|Release` (default Release).
Output: `build\plugin\Dubgefahren_artefacts\Release\VST3\Dubgefahren.vst3`.

`build.ps1` is a thin wrapper around the CMake presets in `CMakePresets.json`, which you can also call directly
(this is how the macOS and Linux builds work):

| Preset | Platform |
|---|---|
| `windows-x64` (build/test: `windows-release`, `windows-debug`) | Windows x64, Visual Studio |
| `macos-universal` (build/test: `macos-release`) | macOS, Ninja, `arm64;x86_64`, deployment target 11.0, build folder `build-macos/` |
| `linux-x64` (build/test: `linux-release`) | Linux x86_64, Ninja, Release, build folder `build-linux/` |

```bash
cmake --preset macos-universal
cmake --build --preset macos-release --parallel
ctest --preset macos-release

cmake --preset linux-x64
cmake --build --preset linux-release --parallel
xvfb-run -a ctest --preset linux-release
```

The default install folder is `~/Library/Audio/Plug-Ins/VST3` on macOS and `~/.vst3` on Linux. The engine library is
compiled position independent (`POSITION_INDEPENDENT_CODE`); without it the Linux plugin crashes in the reverb.

For pluginval, download `pluginval_Windows.zip` from
[Tracktion/pluginval releases](https://github.com/Tracktion/pluginval/releases) and put `pluginval.exe`
in `tools\bin\` (ignored by git).

## Project layout

| Folder | Contents |
|---|---|
| `engine/` | The DSP engine in plain C++20, **no JUCE**: oscillator, LFO, envelope, siren voice, sample player, pad router (trigger modes, choke, focus), filter, saturator, tape delay, phaser, spring reverb, FX chain, factory kit, engine |
| `plugin/` | JUCE wrapper: parameters, processor, state, kit files, config, UI (`plugin/ui/`) |
| `tests/` | Catch2 tests for the engine and the plugin, plus an install test |
| `cmake/` | Install and post-build helper scripts |
| `tools/vst3validator/` | Separate CMake project that builds Steinberg's validator |
| `docs/superpowers/` | Design spec and implementation plan |

The engine is independent of JUCE and fully unit-tested; slots talk to their sound source (siren or sample) through a
`SoundSource` interface, so the router and the FX chain do not care which one is playing.

## Releases

Pushing a tag `v*` runs `.github/workflows/release.yml`. The jobs `windows`, `macos` and `linux` run in parallel on
GitHub-hosted runners; each does build, tests, Steinberg validator and pluginval, then uploads its zip
(`Dubgefahren-<tag>-win64.zip`, `Dubgefahren-<tag>-macos.zip`, `Dubgefahren-<tag>-linux-x64.zip`; the macOS bundle is
ad-hoc signed and checked with `codesign --verify`; the Linux job runs on Ubuntu 22.04 for an older glibc and starts
its tests and validators under a virtual X display). The job `publish` attaches the zips of all successful jobs to the
GitHub release, so a failing macOS or Linux job does not block the Windows release. The workflow can also be started manually from the Actions tab; the
zips are then available as build artifacts without a release.

## License

AGPLv3 — see [LICENSE](https://github.com/atze187/dubgefahren/blob/main/LICENSE). Contributions are
welcome under the same license.
