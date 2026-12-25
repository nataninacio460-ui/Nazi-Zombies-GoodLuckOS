# Nazi Zombies: Portable for GA36-MB (goodluckOS)

An adaptation of the PortMaster port for goodluckOS. PortMaster is not needed to run it.

**Game data is not included.** You must supply your own files.

## Installation

1. Download `nazizombies-goodluckos-sem-dados.zip` from Releases.
2. Extract it to the root of the HOME partition, merging folders (`.local` is hidden).
3. Download the Nazi Zombies port from PortMaster.
4. Copy its `nazizombies/game/nzp` folder to `ports/nazizombies/game/nzp`.
5. Open **Ports > Nazi Zombies**.

## Features

- ARMv7 (armhf) engine from the original port.
- 640x480 display and controls set up on first launch.
- L1 to aim, R1 to shoot, START + SELECT to quit.
- sRGB disabled, with fallback video settings.

## Known limitations

No gamepad mouse or text input mode, so option sliders and name changing may not work.

## Troubleshooting

Open an issue and attach `ports/nazizombies/log.txt`.

## Source code

Engine: FTEQW (GPL v2), https://github.com/nzp-team/fteqw
Commit `1d0b3976d6c6fd7aa503387185984dfc28406555` with `src/nzp.patch` (inside the zip).

## Credits

- Game: NZ:P Team
- PortMaster port: RoyalJupiter and Dia
