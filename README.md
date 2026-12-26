# ShatteredRecomp

![ShatteredRecomp](banner.png)

An unofficial PC port of the Wii version of **Silent Hill: Shattered Memories**. It is a static recompilation, not an
emulator: the game's own code, translated to run on Windows, with a new Vulkan renderer and controls for mouse, keyboard
and gamepad.

**[Download the latest version](https://github.com/MongrelNevada/ShatteredRecomp/releases)** · [Report a problem](https://github.com/MongrelNevada/ShatteredRecomp/issues) · [Credits](CREDITS.md)

> [!IMPORTANT]
> You need your own copy of the **European (PAL) Wii disc**. None of the disc's files are included, and I can't help you
> find them. Discs from other regions don't work.

> [!NOTE]
> This is a **beta**. It has been played from start to finish, but only on one PC so far. Reports from other PCs are very
> welcome, above all with AMD and Intel graphics cards.

## What you get

- 60 or 120 FPS, at your screen's resolution, 16:10 and ultrawide included
- Photo Mode and a field of view setting
- DLSS (NVIDIA RTX cards) and FSR 3.1 (any card) upscaling
- Mouse and keyboard, Xbox and PlayStation controllers, with matching button prompts and controls you can change
- The Wii Remote's gestures (puzzles, doors, shaking off enemies, swimming) done with the mouse or the gamepad
- Softer shadows, and ambient occlusion if you want it
- The phone, the pointers and the button icons redrawn sharp, from the game's own graphics
- English, French, German, Italian and Spanish

## What you need

- Windows 10 or 11, 64-bit
- A processor with AVX2 (Intel Core from 2013 on, any AMD Ryzen)
- A graphics card with Vulkan 1.3 and an up-to-date driver
- About 4 GB of free space
- An image of your own European disc, as ISO or WBFS (disc ID `SHLPA4`)

## Installing

1. Download `ShatteredMemories-Setup-0.4.2.exe` and start it.
2. Choose a folder and your disc image. The setup checks that it is the right disc and copies the game's files from it. This
   takes a minute or two.
3. Start the game from the Start menu or the desktop.

**Windows warns about the setup** because it isn't signed with a paid certificate. Choose *More info*, then *Run anyway*.
You can check your download first: the SHA-256 checksum is on the download page.

If you'd rather not install anything, take the zip, unpack it and run `Setup.exe` in it once.

To update, run the newer setup and choose the same folder. Your saves and settings stay. To remove the game, use Windows'
list of installed apps; it asks whether your saves should go too.

## Controls

| | Keyboard and mouse | Xbox | PlayStation |
|---|---|---|---|
| Walk | W A S D | Left stick | Left stick |
| Run | Left Shift | LT | L2 |
| Flashlight and pointer | Mouse | Right stick | Right stick |
| Action | Left mouse button | A | Cross |
| Zoom | Right mouse button | RT | R2 |
| Grab an object | Both mouse buttons | A + RT | Cross + R2 |
| Turn a held object | Z / X | LB / RB | L1 / R1 |
| Flashlight on and off | F | Menu | Options |
| Phone | Tab | View | Create / Share |
| Look back in a chase | Mouse wheel click | RB | R1 |
| Light a flare | Space | LB | L1 |
| Pause | Esc | X | Square |
| Photo Mode | P | D-pad down | D-pad down |

Change any of them under **Options > Controls**. The same page in the pause menu shows what is set.

## Options worth knowing

The game starts with 60 FPS and no upscaling, which suits most PCs. Under **Options > Video**:

- **Frame Rate Cap:** 120 FPS, for faster screens and graphics cards
- **Upscaling:** DLSS or FSR, for more speed. *Quality* is a good first choice.
- **Field of View:** how much you see around Harry while playing, from 90% to 150%
- **Soft Shadows** and **Ambient Occlusion:** turn them off if the game is too slow

Under **Options > Controls**, **Stick Sensitivity** sets how fast the right stick moves the flashlight and the pointer.

Settings, saves and logs are in `%LOCALAPPDATA%\ShatteredMemories`. With an empty file called `portable.txt` beside the game,
they are kept in the game's own folder instead.

## Photo Mode

Press **P** or **down on the D-pad** while playing or in a cutscene. The game stops and you move the camera; the controls are shown
on the screen. Pictures are saved in `Pictures\Shattered Memories`, or in `UserData\Photos` beside the game with `portable.txt`.

## Texture packs

Put the pack's files (PNG or DDS, folders are fine) in `%LOCALAPPDATA%\ShatteredMemories\texture_replacements` and start the
game. With `portable.txt`, the folder is `UserData\texture_replacements` beside the game. To turn a pack off, take its files
out again. The file names must be the ones today's Dolphin uses (`tex1_...`), made from the European disc. Packs from before
2014, with names like `R5WEA4_...`, don't work.

## Known problems

- The first time a new effect appears, the game can pause for a moment. This gets rarer as you play.
- Harry's hair can flash white for an instant at some doors.
- Ultrawide screens have had little testing. Please report anything odd at the far left or right.

See the [list of reports](https://github.com/MongrelNevada/ShatteredRecomp/issues) before writing a new one. A good report says where in the game it happened, which
graphics card you have, and has the newest file from the `Logs` folder with it. Please don't ask for the game or link to it.

## Questions

**Is this the same as SHSMRe?** No. [SHSMRe](https://github.com/Trejomonster/SHSMRe) is a separate project, based on the
PlayStation 2 version with the American disc.

**Does it run on Linux or the Steam Deck?** Not tested.

**Were AI tools used?** Yes, heavily. The source code comes with every release, so you can judge it yourself.

## Source code and licence

This page is for downloads and reports. The complete source code of each version is beside its download, as
`ShatteredRecomp-0.4.2-source.zip`, under the [GPL-3.0](LICENSE), like
[WiiCompiled](https://github.com/patchzyy/Wiicompiled), which this port is built on. To build it yourself, see
`projects\shsm\BUILD-WINDOWS.md` in that archive; you need your own disc for that too.

The source code has no game code in it. The download does contain the game's program, translated; the licence above covers the
port, not the game. `nvngx_dlss.dll` is NVIDIA's, under NVIDIA's own licence. Everyone whose work is in here is named in
[CREDITS.md](CREDITS.md).

---

Silent Hill is a trademark of Konami Digital Entertainment. This is a fan project. It is free, and not affiliated with or
approved by Konami, Climax, Nintendo or NVIDIA.
