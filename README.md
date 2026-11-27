![logo
570]([https://github.com/Hellomyfriend19/VictoryRX570/assets/gta6rx570.png](https://raw.githubusercontent.com/Hellomyfriend19/VictoryRX570/refs/heads/main/assets/gta6rx570.png))

# VIctory --- RX 570 Compatibility Experiment

An experimental AMD Polaris compatibility fork of
[VIctory](https://github.com/Marvisak/VIctory).

The goal of this project is to get an Xbox Series title running through
VIctory on older AMD hardware, specifically the **Radeon RX 570 4 GB**.

This is not a finished port or a playable release. It is an ongoing
effort to extend compatibility with older GPUs, investigate unsupported
rendering features, and work around limitations in the Windows 10
Direct3D 12 runtime.

## Project goal

**Get the game rendering and running on an RX 570, then improve
stability and performance.**

Our test system:

  Component           Hardware
  ------------------- ----------------------------------
  GPU                 AMD Radeon RX 570 4 GB (Polaris)
  CPU                 Intel Core i5-9400
  RAM                 16 GB
  OS                  Windows 10 22H2
  Graphics API        Direct3D 12
  GPU feature level   12.0

The RX 570 is considerably older than the GPUs normally targeted by this
project. It does not provide native mesh shader support, and its 4 GB of
dedicated VRAM creates additional resource-management challenges.

The objective is to make the existing compatibility layer work within
those constraints rather than assume newer GPU capabilities are
available.

## Current status --- 27 November 2026

**Game execution confirmed · Rendering unstable**

We have achieved a significant milestone: the game successfully
progressed beyond the initial screen and produced actual in-game
dialogue audio on the RX 570.

  Area                       Status
  -------------------------- --------------------------------------------
  Rust build                 Working
  Windows 10 D3D12 runtime   Agility SDK integration working
  GPU detection              RX 570 detected
  Shader archive scanning    Completed
  Shader translation         Thousands of shaders translated and cached
  Pipeline creation          Partially working
  Initial game startup       Successful
  Main screen                Reached
  In-game audio              Confirmed --- Lucia and Jason dialogue
  In-game rendering          Black screen during progression
  Stability                  Crashes during GPU command processing
  Full gameplay              Not yet achieved

### First successful game startup

The game reached its main screen through the RX 570 build of VIctory.

During a subsequent run, the display went black, but audio continued far
enough to hear Lucia and Jason arguing. This confirms that execution
progressed beyond the initial menu and that at least part of the game's
audio and runtime systems were functioning.

The run eventually terminated with a host GPU failure.

Relevant log output:

``` text
Not enough memory resources are available to complete this operation.
(0x8007000E)

no host list for a state prelude
```

Other encountered errors include:

``` text
The parameter is incorrect. (0x80070057)
```

These failures indicate that pipeline creation and GPU resource or
command processing still need work.

### Shader translation

The initial scan of `shaders.rpf` processed 26,503 containers.

Results:

-   25,694 shaders cached.
-   195 shaders not translated.
-   Shader archive scan completed.
-   Multiple compute and graphics pipelines successfully created.

Some remaining shader and pipeline failures are expected on hardware
that does not support every feature used by the original title.

### Memory limitations

The RX 570 has 4 GB of dedicated VRAM.

During one observed run, VIctory reported approximately:

  Resource                      Observed usage
  -------------------------- -----------------
  Dedicated VRAM budget               3,317 MB
  Dedicated VRAM in use        2,878--2,879 MB
  Shared GPU memory in use            1,757 MB

Memory pressure is a significant area to investigate, although the
available logs do not establish it as the only cause of the rendering
failure.

## Important modifications

### 1. Direct3D 12 Agility SDK integration

Windows 10's built-in D3D12 runtime initially rejected root signatures
using directly indexed descriptor heaps.

The original error was:

``` text
Unsupported bit-flag set (root signature flags c00).
```

We integrated the Agility SDK runtime selection mechanism from the
upstream VIctory development work.

The executable now exports:

``` text
D3D12SDKVersion
D3D12SDKPath
```

The project uses the Microsoft Direct3D 12 Agility SDK runtime, version
620, with its runtime files placed alongside the executable.

This removed the original root-signature compatibility blocker and
allowed additional host pipelines to be created.

**Important:** Agility SDK updates the D3D12 runtime. It does not add
missing hardware capabilities to the RX 570.

### 2. Mesh shader compatibility experiments

The RX 570 does not support native mesh shaders.

We enabled VIctory's available mesh compute fallback options:

``` powershell
$env:VICTORY_MESH_COMPUTE = "1"
$env:VICTORY_MESH_WAVE64_DAG = "1"
```

These options are part of the ongoing attempt to handle workloads that
would otherwise require newer GPU functionality.

They do not guarantee that every mesh shader can be translated or
executed correctly.

### 3. Diagnostic build

The project is built with VIctory's diagnostic feature enabled:

``` powershell
cargo build --locked --profile diag -p victory --features diagnostics
```

This produces:

``` text
target\diag\victory.exe
```

The diagnostic build has been useful for identifying shader translation
failures, pipeline creation errors, and GPU command-processing failures.

## Building the project

### Requirements

-   Windows 10 or Windows 11, x64
-   CPU supporting AVX2
-   Rust toolchain
-   Visual Studio C++ build tools (MSVC)
-   Direct3D 12-compatible GPU
-   User-provided game files

### Build

Clone or extract the project and open PowerShell in the repository root.

``` powershell
cargo build --locked --profile diag -p victory --features diagnostics
```

The executable will be located at:

``` text
target\diag\victory.exe
```

### Agility SDK files

The Agility SDK runtime files must be present in the executable's
runtime directory:

``` text
target\diag\
    victory.exe
    D3D12\
        D3D12Core.dll
        d3d12SDKLayers.dll
```

The executable must also contain the `D3D12SDKVersion` and
`D3D12SDKPath` exports.

### Launching

Set the mesh compatibility options and launch through the project's
PowerShell script:

``` powershell
$env:VICTORY_MESH_COMPUTE = "1"
$env:VICTORY_MESH_WAVE64_DAG = "1"

powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\scripts\play.ps1" -Exe "D:\path\to\game_scarlett_master.exe"
```

Replace the executable path with the location of your own game files.

## Current problems and next objectives

The following issues remain unresolved:

-   **Black screen:** Audio can progress while the display remains
    black.
-   **Pipeline failures:** Some compute and graphics pipelines are
    rejected with `0x80070057`.
-   **Memory allocation:** D3D12 reports `0x8007000E` during a failed
    run.
-   **GPU command processing:** The runtime can fail with
    `no host list for a state prelude`.
-   **Mesh shaders:** The RX 570 lacks native mesh shader support,
    making fallback compatibility important.
-   **Performance:** No reliable in-game FPS benchmark has been obtained
    yet.

### Priorities

1.  Identify the exact GPU command that causes the state-prelude
    failure.
2.  Investigate the rejected compute pipelines.
3.  Improve resource allocation and VRAM management.
4.  Get the game's rendering working beyond the black-screen stage.
5.  Test whether the game can remain stable during actual gameplay.
6.  Measure performance only after rendering is functional.

## Project philosophy

This is an experiment in extending the useful life of older AMD
hardware.

Rather than treating the RX 570 as a supported GPU and claiming
compatibility prematurely, the project focuses on identifying the
specific limitations preventing it from running the title.

Reaching the main screen was the first milestone. Hearing in-game
dialogue was the next.

**The next milestone is getting pixels on screen.**

## Credits

This project builds on the work of the original VIctory developers and
contributors.

-   [Marvisak/VIctory](https://github.com/Marvisak/VIctory) --- original
    compatibility layer.
-   [Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)
    --- AMD-focused development and related improvements.
-   [Microsoft Direct3D 12 Agility
    SDK](https://devblogs.microsoft.com/directx/directx12agility/) ---
    D3D12 runtime integration.

This repository is an independent experimental fork and is not
affiliated with or endorsed by the game's developer or publisher.

## Disclaimer

This repository does not include game executables, game assets, or
copyrighted game content. Users are responsible for supplying their own
game files and complying with applicable laws and software licenses.

## License

See the repository's `LICENSE` file and the licenses of the upstream
projects and dependencies.
