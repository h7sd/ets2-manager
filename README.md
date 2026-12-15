# ETS 2 Manager

Savegames, mods and plugins for Euro Truck Simulator 2 in one window. Written in Rust with egui. Up to version 0.3.0 the
program was called "ETS2 Save Manager".

## Getting started

There is nothing to install: download
[ETS2-Manager-portable.zip](https://github.com/h7sd/ets2-manager/releases/download/tool/ETS2-Manager-portable.zip), unpack
it and start `ets2-manager.exe`. The EXE is not signed. If Windows shows "Windows protected your PC", continue with "More
info" and "Run anyway". If you would rather not do that, build the program yourself from the included source code.

1. Quit ETS2 completely. The main menu is not enough.
2. Start `ets2-manager.exe`. It finds the profiles in "Documents" and in the Steam Cloud by itself.
3. Pick a savegame on the left, change values, click "Save changes" (or press Ctrl+S).
4. Start ETS2 and load exactly this savegame.

With profiles from the Steam Cloud, the running game remembers the old file size and therefore cannot read a changed
savegame. While ETS2 is running, the program does not change savegames, mods or plugins.

If the profile is in the Steam Cloud and Steam reports a conflict at the start, choose the files on this PC. Otherwise
Steam brings back the old state.

## Language

The program starts in the display language of Windows: German, English, French, Spanish, Italian, Polish, Dutch,
Portuguese or Turkish. For every other language it is English. Numbers, date and time follow the regional settings of
Windows.

You can set another language at the bottom left. The choice is stored in `%APPDATA%\ETS 2 Manager\settings.txt`. For a
single start, `--lang en` works too (`de`, `en`, `fr`, `es`, `it`, `pl`, `nl`, `pt`, `tr`).

## What you can change

| Tab | Contents |
| --- | --- |
| Overview | Money, loans, headquarters, level and experience points for truck and bus separately, driving time, repair, refuel and upgrade everything at once |
| Skills | Truck and bus skills, every ADR class on its own |
| Vehicles | Trucks, buses and trailers: condition, tank, kilometres, licence plate |
| Garages | Buy, upgrade, downgrade, sell |
| Drivers | Skills and experience of your employees |
| Map | Map to click on: cities, truck dealers, recruitment agencies, garages, companies, bus stops, viewpoints |
| Statistics | Counters of the profile |
| Mods | Change the order, switch mods and plugins on and off, install a mod pack or create one for others |
| Online mods | Install, update and remove mods from the internet |
| Backups | Create, restore, delete |
| Expert | Every field of the savegame as text, with search |

The "Savegame" menu at the top right renames, duplicates and deletes savegames.

The picture at the top shows your truck with your company name. The light follows the time in the savegame, the town signs
name cities from it. If animation effects are turned off in Windows, everything stands still here too. While ETS2 is
running, the truck stops.

## Map

Choose on the right what the map should show, then click a place on the left. Yellow means unlocked, a second click locks
it again. "Unlock all of these" applies to the selected row, "Unlock the entire map" to all of them together. The mouse
wheel zooms, dragging moves the map, the search field jumps to a city.

- You can only change places that exist in the savegame. If a map DLC is missing, its cities are missing too.
- Every agency adds one driver to hire.
- For 98 bus stops at sights no position is known. They are not on the map, but they count and open with "Unlock all of
  these".
- The program does not change the roads you have driven ("map explored" in percent).

## Mods

The "Mods" tab shows the mods of the selected profile. What is at the top here is also at the top in the game's mod
manager.

- **Move:** drag the handle on the left to the new place or click the arrows on the right.
- **Switch on and off:** set or remove the check mark. Mods that are off are listed below, mods you switch on go to the
  very top.
- **Save:** "Save order" or Ctrl+S. Nothing changes before that. "Reset" brings back the state from the profile.

For some Workshop mods only Steam has the name. The program asks there without a login and sends the numbers of these mods
for it. Without internet it shows the number.

## Plugins

Plugins are DLL files that the game loads from `bin\win_x64\plugins` at the start, for example CabPlay. You find them in
the "Mods" tab under "Plugins".

- The switch applies from the next start of ETS2 and for all profiles.
- A plugin that is off stays on the PC. Its file is renamed to `<name>.dll.disabled`, its settings do not change.
- If you update a plugin that is off, it stays off.

## Online mods

The "Online mods" tab shows the mods from <https://github.com/h7sd/ets2-mods>. A click on "Install" puts the file in the
right place:

- **Plugins** go into the game, to `bin\win_x64\plugins`. On the next start ETS2 asks about the SDK features.
- **Mods** go into the mod folder. After that you switch them on in the "Mods" tab.
- **From another page** means: the button only opens the page in your browser.

Before installing, the program checks every file against its checksum. Replaced and removed files go to the backups. How a
mod gets into the list is explained in the readme of that project.

## Mods for convoys

In a convoy everyone needs the same mods in the same order. That is what `Mod-Paket.zip` (mod pack) is for.

**Create a pack** (one person from the group):

1. Set up the mods in the game's mod manager the way everyone should have them, and quit ETS2.
2. In the "Mods" tab under "Mod pack", click "Create pack from this profile". `Mod-Paket.zip` is then next to the program.
3. Pass the file on to the others.

**Use a pack** (everyone else):

1. Put `Mod-Paket.zip` next to `ets2-manager.exe`. Do not unpack it.
2. Pick the right profile on the left. On a fresh PC it first has to be created in ETS2 and saved once.
3. In the "Mods" tab under "Mod pack", click "Install and sort".

Mods from the Steam Workshop are not in the pack, Steam downloads them. If one is missing, "Subscribe in Steam" is next to
it. After that click "Install and sort" again. The order only changes once all mods are there.

The profile gets exactly the mods from the pack. Other mods are switched off but stay on the PC. Replaced mod files and the
old `profile.sii` are in the backups.

## Updates

At the start the program looks for a new version, downloads it in the background and replaces itself. "Start update" then
appears at the top right, otherwise the new version applies from the next start. If the download fails, it says "Download
update" or "Check for update" there.

The updates come from <https://github.com/h7sd/ets2-manager>. Without internet the program works as usual.

Publishing a new version:

1. Raise the number at `version` in `Cargo.toml` and build the program.
2. Pack `ETS2-Manager-portable.zip` again with the EXE, `Cargo.toml`, the source code and this readme.
3. Replace the ZIP in the release `tool`:

```powershell
gh release upload tool ETS2-Manager-portable.zip --clobber --repo h7sd/ets2-manager
```

`ETS2-Save-Manager-portable.zip` in the same release is only for versions up to 0.3.0. They look for that name, update to
0.4.0 with it and use the new file from then on.

If there is a `Mod-Paket.zip` in a release called `mods`, the "Mods" tab uses that one and only downloads the files that
are missing. Otherwise the file next to the program counts.

The address is in `src/update.rs` at `SOURCE`. Instead of a GitHub project it can also be an HTTPS address that has both
ZIP files. If it is empty, the program does not look for updates. The address of the online mods is in `src/online.rs`.

You usually may not upload other people's mods publicly without permission. In that case it is better to pass on the mod
pack privately and put it next to the program.

## Highest level

Levels go up to 78,966, separately for truck and bus. With many more points ETS2 shows level 0. If a savegame contains a
value that is too high, the overview reports it and lowers it with one click.

## Safety

- Before every saving, deleting and restoring, a backup is created in `Documents\ETS 2 Manager\Backups`.
- After writing, the program reads the new file back as a check and only then replaces the old one.
- If the game itself has rewritten the savegame in the meantime, the program asks.
- Only the "Mods" tab changes `profile.sii`, and only the mod list in it. A copy goes to the backups first.
- The "Expert" tab does not check whether a value makes sense in the game.

If you have used "ETS2 Save Manager" before, the folders for backups and settings keep their old name `ETS2 Save Manager`,
so that nothing gets lost.

Savegames are saved in the text format, which ETS2 can load as well. The next time you save in the game, it becomes the
encrypted format again.

## Building it yourself

```powershell
cargo build --release
```

The finished file is then in `target\release`. If Windows reports "path not found", the project path is too long. Move the
folder to a shorter place, for example `C:\dev\ets2-manager`.

To use other folders:

```powershell
.\ets2-manager.exe --profiles "D:\ETS2\profiles" --backups "D:\ETS2\backups"
```

## Tests

```powershell
cargo test --release
```

`tests/real_saves.rs` also checks real savegames if `ETS2_TEST_PROFILES` points to a **copy** of the profile folder. The
test overwrites the files there.
