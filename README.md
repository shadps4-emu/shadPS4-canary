# shadPS4 Canary #39

Built from [main@b485cad3d](https://github.com/shadps4-emu/shadPS4/commit/b485cad3dd86951fae0f336c22655fc5d8cfd539) with these pull requests:

| Pull Request | Commit | Title | Author | Merged? |
|----|----|----|----|----|
| [#5548](https://github.com/shadps4-emu/shadPS4/pull/5548) | [`bd77dfb50`](https://github.com/shadps4-emu/shadPS4/pull/5548/commits/bd77dfb5075d9c8cff309d470638af22247ee023) | cpu_patches: rewrite FS overrides to GS in place on Linux and FreeBSD | [mavethee](https://github.com/mavethee) | Yes |
| [#5582](https://github.com/shadps4-emu/shadPS4/pull/5582) | [`89029beb8`](https://github.com/shadps4-emu/shadPS4/pull/5582/commits/89029beb859607ea8f234b74824a8a514ac12524) | video_core: Implement hardware occlusion queries | [mavethee](https://github.com/mavethee) | No (conflicts with main) |
| [#5584](https://github.com/shadps4-emu/shadPS4/pull/5584) | [`ea0985fd6`](https://github.com/shadps4-emu/shadPS4/pull/5584/commits/ea0985fd677791eee2f666e54c7b2d11d9b52a75) | shader_recompiler: Support general scalar operands in copy shader parser | [mavethee](https://github.com/mavethee) | Yes |
| [#5585](https://github.com/shadps4-emu/shadPS4/pull/5585) | [`8b79cd74e`](https://github.com/shadps4-emu/shadPS4/pull/5585/commits/8b79cd74ef033360ca001979b0e7acd9267310fc) | video_core / renderer_vulkan: Implement PM4 and draw/compute predication | [mavethee](https://github.com/mavethee) | No (conflicts with main) |
| [#5652](https://github.com/shadps4-emu/shadPS4/pull/5652) | [`4a23cc4bf`](https://github.com/shadps4-emu/shadPS4/pull/5652/commits/4a23cc4bfd644c35b7cfbbbf3abfc8d3c6efe997) | vulkan: Combine pending transitions for identical image subresources | [w1naenator](https://github.com/w1naenator) | Yes |
| [#5700](https://github.com/shadps4-emu/shadPS4/pull/5700) | [`f2da8c687`](https://github.com/shadps4-emu/shadPS4/pull/5700/commits/f2da8c68779d4b58149eebb29c804c4545337c30) | kernel: Make sceKernelWaitEventFlag block in an alertable wait | [RikuKH3](https://github.com/RikuKH3) | Yes |
| [#5709](https://github.com/shadps4-emu/shadPS4/pull/5709) | [`e84161794`](https://github.com/shadps4-emu/shadPS4/pull/5709/commits/e8416179451739994d3fa231b65dbe72f7fc6a7c) | kernel: Fix timeout handling and overflow in CountingSemaphore on macOS | [mavethee](https://github.com/mavethee) | Yes |
| [#5738](https://github.com/shadps4-emu/shadPS4/pull/5738) | [`baaf6a387`](https://github.com/shadps4-emu/shadPS4/pull/5738/commits/baaf6a38725c3de16cdfb40f77041e1f8d21856d) | shader_recompiler: Support off-chip and DYNAMIC_HS tessellation | [vjt](https://github.com/vjt) | Yes |
| [#5739](https://github.com/shadps4-emu/shadPS4/pull/5739) | [`98505c369`](https://github.com/shadps4-emu/shadPS4/pull/5739/commits/98505c3694c23ed595aee58016d3974844a414d3) | shader_recompiler: Keep image address operands alive with a no-op | [vjt](https://github.com/vjt) | Yes |
| [#5768](https://github.com/shadps4-emu/shadPS4/pull/5768) | [`6204747a1`](https://github.com/shadps4-emu/shadPS4/pull/5768/commits/6204747a11cdb65064bc173c118ec0bafd65dda1) | shader_recompiler: Do 32_32 image atomics on an R64ui view | [vjt](https://github.com/vjt) | Yes |
| [#5770](https://github.com/shadps4-emu/shadPS4/pull/5770) | [`14ee63e3d`](https://github.com/shadps4-emu/shadPS4/pull/5770/commits/14ee63e3db98852d2ea3f9d4a9bbf86254073473) | renderer_vulkan: Add a size limit for read-only unbounded buffers | [vjt](https://github.com/vjt) | Yes |
| [#5798](https://github.com/shadps4-emu/shadPS4/pull/5798) | [`de70442be`](https://github.com/shadps4-emu/shadPS4/pull/5798/commits/de70442bec7981eed87e9265ad35642b82f2c6a3) | texture_cache: Upload a stencil plane written through a buffer | [vjt](https://github.com/vjt) | No (conflicts with main) |
| [#5800](https://github.com/shadps4-emu/shadPS4/pull/5800) | [`b2b16cefe`](https://github.com/shadps4-emu/shadPS4/pull/5800/commits/b2b16cefe287852399e66f6963e7af368024d2bf) | Make pthread_attr_getaffinity_np return a more accurate cpu mask | [kalaposfos13](https://github.com/kalaposfos13) | Yes |
| [#5801](https://github.com/shadps4-emu/shadPS4/pull/5801) | [`2d39da063`](https://github.com/shadps4-emu/shadPS4/pull/5801/commits/2d39da063d77685ca8bbb6a48b6d3cbd27663aa0) | texture_cache: Keep a meta clear when another image takes the surface | [vjt](https://github.com/vjt) | Yes |
| [#5804](https://github.com/shadps4-emu/shadPS4/pull/5804) | [`dcdd7f313`](https://github.com/shadps4-emu/shadPS4/pull/5804/commits/dcdd7f3132aa70613accdc6575ad99c7e9d72325) | shader_recompiler: Read fragment LDS stores across the quad | [vjt](https://github.com/vjt) | Yes |
| [#5805](https://github.com/shadps4-emu/shadPS4/pull/5805) | [`57feda4cc`](https://github.com/shadps4-emu/shadPS4/pull/5805/commits/57feda4cc175030f35fd9869c2b58822fb4f2326) | shader_recompiler: Accept a sample offset that is not a bitcast | [vjt](https://github.com/vjt) | Yes |
| [#5815](https://github.com/shadps4-emu/shadPS4/pull/5815) | [`0796ca101`](https://github.com/shadps4-emu/shadPS4/pull/5815/commits/0796ca101ab92ba31ff0ac076d220ba161ffd6b2) | texture_cache: Leave the mip levels below min_lod and base_level out of a sampled image | [vjt](https://github.com/vjt) | Yes |
| [#5816](https://github.com/shadps4-emu/shadPS4/pull/5816) | [`dec804065`](https://github.com/shadps4-emu/shadPS4/pull/5816/commits/dec8040655e73ac53f5a96bac8e1e69d4fd47949) | video_core: Do not track memory after the guest unmaps it | [vjt](https://github.com/vjt) | Yes |
| [#5826](https://github.com/shadps4-emu/shadPS4/pull/5826) | [`bd0c73c63`](https://github.com/shadps4-emu/shadPS4/pull/5826/commits/bd0c73c6314f90241c76cc636dcf9e1a290ed9b8) | vk_rasterizer: Bind buffers past unmapped holes | [vjt](https://github.com/vjt) | No (conflicts with #5770) |
| [#5830](https://github.com/shadps4-emu/shadPS4/pull/5830) | [`c83c9af32`](https://github.com/shadps4-emu/shadPS4/pull/5830/commits/c83c9af32b9527b2909c75db18b0bab4901adfb9) | dce gamma | [red-prig](https://github.com/red-prig) | Yes |
| [#5843](https://github.com/shadps4-emu/shadPS4/pull/5843) | [`dafa5a37e`](https://github.com/shadps4-emu/shadPS4/pull/5843/commits/dafa5a37ea93aeaaaa927e7e24a4d3f4f585927a) | shader_recompiler: Don't compile tess constants read from guest memory | [vjt](https://github.com/vjt) | No (conflicts with #5738) |
| [#5844](https://github.com/shadps4-emu/shadPS4/pull/5844) | [`8481217b2`](https://github.com/shadps4-emu/shadPS4/pull/5844/commits/8481217b2b1c0599c96363bdc820e2bc9fe31f78) | ime: Keep the keyboard separate from the controller | [Gih-pt](https://github.com/Gih-pt) | Yes |


End of merge log. The original README.md follows.

-----

<!--
SPDX-FileCopyrightText: 2026 shadPS4 Emulator Project
SPDX-License-Identifier: GPL-2.0-or-later
-->

<h1 align="center">
  <br>
  <a href="https://shadps4.net/"><img src="https://github.com/shadps4-emu/shadPS4/blob/main/.github/shadps4.png" width="220"></a>
  <br>
  <b>shadPS4</b>
  <br>
</h1>

<h1 align="center">
 <a href="https://discord.gg/bFJxfftGW6">
        <img src="https://img.shields.io/discord/1080089157554155590?color=5865F2&label=shadPS4%20Discord&logo=Discord&logoColor=white" width="275">
 <a href="https://github.com/shadps4-emu/shadPS4/releases/latest">
        <img src="https://img.shields.io/github/downloads/shadps4-emu/shadPS4/total.svg" width="140">
 <a href="https://shadps4.net/">
        <img src="https://img.shields.io/badge/shadPS4-website-8A2BE2" width="150">
 <a href="https://x.com/shadps4">
        <img src="https://img.shields.io/badge/-Join%20us-black?logo=X&logoColor=white" width="100">
 <a href="https://github.com/shadps4-emu/shadPS4/stargazers">
        <img src="https://img.shields.io/github/stars/shadps4-emu/shadPS4" width="120">
</h1>

|               Bloodborne by From Software                   |                     Hatsune Miku Project DIVA Future Tone by SEGA                         |
| :-----------------------------------------------------------: | :--------------------------------------------------------------------------------------------: |
| ![Bloodborne screenshot](./documents/Screenshots/1.png) | ![Project DIVA screenshot](./documents/Screenshots/2.png) |

|                  Yakuza 0 by SEGA                     |                 DRIVECLUB™ by Evolution Studios                    |
| :------------------------------------------------------------------------: | :------------------------------------------------------------------: |
| ![Yakuza screenshot](./documents/Screenshots/3.png) | ![DRIVECLUB screenshot](./documents/Screenshots/4.png) |

# General information

**shadPS4** is an early **PlayStation 4** emulator for **Windows**, **Linux** and **macOS** written in C++.

> [!IMPORTANT]
> This is the emulator core, which does not include a GUI. If you just want to use the emulator as an end user, download the [**QtLauncher**](https://github.com/shadps4-emu/shadps4-qtlauncher/releases) instead.

If you encounter problems or have doubts, do not hesitate to look at the [**Quickstart**](https://github.com/shadps4-emu/shadPS4/wiki/I.-Quick-start-%5BUsers%5D).\
To verify that a game works, you can look at [**shadPS4 Game Compatibility**](https://github.com/shadps4-compatibility/shadps4-game-compatibility).\
To discuss shadPS4 development, suggest ideas or to ask for help, join our [**Discord server**](https://discord.gg/bFJxfftGW6).\
To get the latest news, go to our [**X (Twitter)**](https://x.com/shadps4) or our [**website**](https://shadps4.net/).\
You can donate to the project via our [**Kofi page**](https://ko-fi.com/shadps4).

# Status

> [!IMPORTANT]
> shadPS4 is early in development, don't expect a flawless experience.

Currently, the emulator can successfully run games like [**Bloodborne**](https://www.youtube.com/watch?v=5sZgWyVflFM), [**Dark Souls Remastered**](https://www.youtube.com/watch?v=-3PA-Xwszts), [**Red Dead Redemption**](https://www.youtube.com/watch?v=Al7yz_5nLag), and many other games.

# Why

This project began for fun. Given our limited free time, it may take some time before shadPS4 can run more complex games, but we're committed to making small, regular updates.

# Building

## Docker

For building shadPS4 in a containerized environment using Docker and VSCode, check the instructions here:  
[**Docker Build Instructions**](https://github.com/shadps4-emu/shadPS4/blob/main/documents/building-docker.md)

## Windows

Check the build instructions for [**Windows**](https://github.com/shadps4-emu/shadPS4/blob/main/documents/building-windows.md).

## Linux

Check the build instructions for [**Linux**](https://github.com/shadps4-emu/shadPS4/blob/main/documents/building-linux.md).

## macOS

Check the build instructions for [**macOS**](https://github.com/shadps4-emu/shadPS4/blob/main/documents/building-macos.md).

> [!IMPORTANT]
> macOS users need at least macOS 26.0 to run shadPS4. Intel Macs are not supported.

# Usage examples

> [!IMPORTANT]
> For a user-friendly GUI, download the [**QtLauncher**](https://github.com/shadps4-emu/shadps4-qtlauncher/releases).

To get the list of all available commands and also a more detailed description of what each command does, please refer to the `--help` flag's output.

Below is a list of commonly used command patterns:
```sh
shadPS4 CUSA00001 # Searches for a game folder called CUSA00001 in the list of game install folders, and boots it.
shadPS4 --fullscreen true --config-clean CUSA00001    # the game argument is always the last one,
shadPS4 -g CUSA00001 --fullscreen true --config-clean # ...unless manually specified otherwise.
shadPS4 /path/to/game.elf # Boots a PS4 ELF file directly. Useful if you want to boot an executable that is not named eboot.bin.
shadPS4 CUSA00001 -- -flag1 -flag2 # Passes '-flag1' and '-flag2' to the game executable in argv.
```

# Debugging and reporting issues

For more information on how to test, debug and report issues with the emulator or games, read the [**Debugging documentation**](https://github.com/shadps4-emu/shadPS4/blob/main/documents/Debugging/Debugging.md).

# Keyboard and Mouse Mappings

> [!NOTE]
> Some keyboards may also require you to hold the Fn key to use the F\* keys. Mac users should use the Command key instead of Control, and need to use Command+F11 for full screen to avoid conflicting with system key bindings.

| Button | Function |
|-------------|-------------|
F10 | FPS Counter
Ctrl+F10 | Video Debug Info
F11 | Fullscreen
F12 | Trigger RenderDoc Capture (or game-only screenshot if RenderDoc is unavailable)
Alt+F12 | Capture screenshot including HUD/dialog overlays

> [!NOTE]
> Xbox and DualShock controllers work out of the box.

| Controller button | Keyboard equivalent |
|-------------|-------------|
LEFT AXIS UP | W |
LEFT AXIS DOWN | S |
LEFT AXIS LEFT | A |
LEFT AXIS RIGHT | D |
RIGHT AXIS UP | I |
RIGHT AXIS DOWN | K |
RIGHT AXIS LEFT | J |
RIGHT AXIS RIGHT | L |
TRIANGLE | Numpad 8 or C |
CIRCLE | Numpad 6 or B |
CROSS | Numpad 2 or N |
SQUARE | Numpad 4 or V |
PAD UP | UP |
PAD DOWN | DOWN |
PAD LEFT | LEFT |
PAD RIGHT | RIGHT |
OPTIONS | RETURN |
BACK BUTTON / TOUCH PAD | SPACE |
L1 | Q |
R1 | U |
L2 | E |
R2 | O |
L3 | X |
R3 | M |

Keyboard and mouse inputs can be customized in the settings menu by clicking the Controller button, and further details and help on controls are  also found there. Custom bindings are saved per-game. Inputs support up to three keys per binding, mouse buttons, mouse movement mapped to joystick input, and more.


# Firmware files

shadPS4 can load some PlayStation 4 firmware files.
The following firmware modules are supported and must be placed in shadPS4's `sys_modules` folder.

<div align="center">

| Modules                        | Modules                        | Modules                        | Modules                        |
|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
| libSceAt9Enc.sprx              | libSceAudiodec.sprx            | libSceAudiodecCpu.sprx         | libSceAudiodecCpuDdp.sprx      |
| libSceAudiodecCpuDtsHdLbr.sprx | libSceAudiodecCpuHevag.sprx    | libSceAudiodecCpuM4aac.sprx    | libSceAvPlayer.sprx            |
| libSceAvPlayerStreaming.sprx   | libSceBeisobmf.sprx            | libSceBemp2sys.sprx            | libSceCesCs.sprx               |
| libSceFont.sprx                | libSceFontFt.sprx              | libSceFreeTypeOl.sprx          | libSceFreeTypeOptOl.sprx       |
| libSceFreeTypeOt.sprx          | libSceJpegDec.sprx             | libSceJpegEnc.sprx             | libSceJson.sprx                |
| libSceJson2.sprx               | libSceLibcInternal.sprx        | libSceNgs2.sprx                | libScePngEnc.sprx              |
| libScePsmKitSystem.sprx        | libSceRtc.sprx                 | libSceRudp.sprx                | libSceSystemGesture.sprx       |
| libSceUlt.sprx                 | libSceWkFontConfig.sprx        | libSceXml.sprx                 | libSceDepth.sprx               |
| libScePadTracker.sprx          | libSceMoveTracker.sprx         |
</div>

> [!Caution]
> The above modules are required to run the games properly and must be dumped from your legally owned PlayStation 4 console.



# Main team

- [**georgemoralis**](https://github.com/georgemoralis)
- [**psucien**](https://github.com/psucien)
- [**viniciuslrangel**](https://github.com/viniciuslrangel)
- [**roamic**](https://github.com/roamic)
- [**squidbus**](https://github.com/squidbus)
- [**frodo**](https://github.com/baggins183)
- [**Stephen Miller**](https://github.com/StevenMiller123)
- [**kalaposfos13**](https://github.com/kalaposfos13)

Logo is done by [**Xphalnos**](https://github.com/Xphalnos)

<a href="https://github.com/shadps4-emu/shadPS4/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=shadps4-emu/shadPS4&max=24">
</a>

# Contributing

If you want to contribute, please read the [**CONTRIBUTING.md**](https://github.com/shadps4-emu/shadPS4/blob/main/CONTRIBUTING.md) file.\
Open a PR and we'll check it :)


# Special Thanks

A few noteworthy teams/projects who've helped us along the way are:

- [**Panda3DS**](https://github.com/wheremyfoodat/Panda3DS): A multiplatform 3DS emulator from our co-author wheremyfoodat. They have been incredibly helpful in understanding and solving problems that came up from natively executing the x64 code of PS4 binaries

- [**fpPS4**](https://github.com/red-prig/fpPS4): The fpPS4 team has assisted massively with understanding some of the more complex parts of the PS4 operating system and libraries, by helping with reverse engineering work and research.

- **yuzu**: Our shader compiler has been designed with yuzu's Hades compiler as a blueprint. This allowed us to focus on the challenges of emulating a modern AMD GPU while having a high-quality optimizing shader compiler implementation as a base.

- [**felix86**](https://github.com/OFFTKP/felix86): A new x86-64 → RISC-V Linux userspace emulator

- [**emudev.org**](https://emudev.org/): A network of people interested in the documentation, emulation, simulation and re-implementation of hardware near extinction . Belongs to my friend skmp and me (shadow) also a member of it

# License

- [**GPL-2.0 license**](https://github.com/shadps4-emu/shadPS4/blob/main/LICENSE)
