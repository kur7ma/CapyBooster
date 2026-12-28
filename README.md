<p align="center">
  <img src="assets/logo.png" width="620"
       alt="CapyBooster: a Windows tuner that measures what it changed and says when it did not">
</p>

<p align="center">
  <a href="https://github.com/kur7ma/CapyBooster/releases/latest"><img src="https://img.shields.io/github/v/release/kur7ma/CapyBooster?label=release" alt="Latest release"></a>
  <a href="https://github.com/kur7ma/CapyBooster/releases"><img src="https://img.shields.io/github/downloads/kur7ma/CapyBooster/total?label=downloads" alt="Downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/kur7ma/CapyBooster" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6" alt="Windows 10 and 11">
</p>

<p align="center">
  <b>English</b> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="FAQ.md">FAQ</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="SECURITY.md">Security</a>
</p>

<p align="center">
  <a href="https://github.com/kur7ma/CapyBooster/releases/latest/download/CapyBooster-latest.zip"><img src="https://img.shields.io/badge/Download-CapyBooster--latest.zip-2ea44f?style=for-the-badge" alt="Download CapyBooster-latest.zip"></a>
</p>

CapyBooster tunes Windows for games. You press one button, and it turns on the
settings that suit your PC and keep Windows protection as it is. It asks about the
rest once, before the start, with the gain and the cost next to each setting. Then
it measures how evenly the PC responds and tells you, even when there is no
difference.

It is free, written in PowerShell, and it saves the old values before a change
([one exception](#undo)). We do not promise you FPS: check the result in your own
games.

<p align="center">
  <img src="assets/window-en.gif" width="844"
       alt="The CapyBooster window: the Optimize button, the questions before the start,
            the run, the results, the settings and the drivers page">
  <br>
  <sub>The window of version 6.0.0 with the data of a made-up PC. Since 6.2.0 the settings are on shelves. Nothing was applied during the recording.</sub>
</p>

## Download and run

1. Download
   [CapyBooster-latest.zip](https://github.com/kur7ma/CapyBooster/releases/latest/download/CapyBooster-latest.zip).
2. Optional, one minute: [check that the file is ours](#verify-your-download).
3. Unpack the **whole** archive into any folder without square brackets in its path.
   It will not run from inside the zip.
4. Run **START.cmd** and accept the administrator prompt. A black window flashes for
   a second, then you see "Opening CapyBooster…" and the main window.
5. Press **Optimize**, tick what you want from the list and press **Start**. Not
   sure? Tick nothing.

The pack creates a restore point, copies your current settings and asks nothing
after that. The one exception is Defender: if you ticked it, the pack asks you at
the very start to turn off Tamper Protection. The run takes 5 to 15 minutes. The
screen may flicker while the pack looks for the best core for the graphics card.

Changed your mind halfway? Press **Stop after this step**. The pack finishes the
current step and stops, and you decide whether to continue later.

Some settings need a restart. You choose before the start whether the pack may
restart the PC by itself, with a minute to cancel. After you sign in, it opens again
and finishes.

**For advanced users:** `START.cmd expert` opens the same settings in the console.
Press `p` there to go step by step: you can preview each step, skip it or run it.

> [!NOTE]
> We have not started real Steam games with 6.0.0 or later yet: automatic tests on
> made-up games covered installing, uninstalling and starting games. On a virtual
> Windows 11 we tested the update from 6.1.0 to 6.2.0, and undo and uninstalling from the
> console. Of the NVIDIA settings, two are tested on a real card, an RTX 3080. The clean
> driver install is not tested on a real PC yet. If something fails for you,
> [open an issue](https://github.com/kur7ma/CapyBooster/issues).

## Installing into Windows and uninstalling

The pack runs from the folder you unpacked it into. If you want it in the Start menu
and in the list of apps, install it: the window offers this once, and after that the
button stays in Settings. It installs nothing by itself.

* **What moves:** settings, the copies for going back, measurements, the list of
  games and the game profiles you added yourself. The program goes to
  `%ProgramFiles%\CapyBooster\app`.
* **The price:** other users of this PC will be able to read the reports in the
  program folder.
* **The old folder** stays where it is. The pack checks whether a game still points
  to it and whether it holds files of yours, and only then says that you can delete
  it.

You uninstall it from the Windows list of apps or in the Settings of the pack. There
are two ways:

* **"Put everything back first".** Windows and the games get their old settings
  back, then the program and the "My games" list go. The exceptions are the same as
  under [Undo](#undo). If not everything came back, the program stays.
* **"Keep the settings, uninstall only the program".** The pack takes off what does
  not work without it: game mode, separate cores, starting Steam games through the
  pack, the "My games" icon, game shortcuts, right-click entries, the task that
  checks interrupts and memory cleanup. The copies for going back stay on the PC.
  Download CapyBooster again, and it can restore the rest.

Reports and measurements are deleted with the program, and so is anything you put
into their `results` folder yourself. The window offers to open the reports folder
before that. Your files elsewhere in the program folder stay, except in `backups`:
the pack treats that folder as its own too.

## What you get

* **42 settings with a switch each.** For *Safe* settings the window shows what you
  gain, for *Your choice* and *Risky* (weaker Windows protection) what you pay.
  Point at a setting to read the other half. Each group has its own shelf, so there is
  nothing to scroll. The fourth shelf, *Quick access*, holds icons and menu entries, with
  a drawing of where each one appears. You see only the settings that fit your PC.
* **A measurement before and after**, three runs per point. The Results tab says
  *better*, *worse*, *no visible difference*, *unclear, measure again* or *cannot
  compare*, for example when one of the two runs was on battery. On a PC so quiet
  that the instrument resolves nothing, the pack skips these measurements and tells
  you why.
* **My games.** A list of the games that start in game mode and on their own cores,
  if you turned those settings on. Installed Steam games appear by themselves. You
  add others by file, by shortcut or from the running programs.
* **Profiles** for Counter-Strike 2, Valorant, Apex Legends and Delta Force: the
  pack finds the installed game and gives priority to its real executable.
* **Driver settings.** For AMD Radeon a switch turns them on, in every game. For NVIDIA
  a switch changes five settings in CS2, and on the "Drivers and BIOS" tab you can choose
  fourteen more: a frame limit, vertical sync, the shader cache and others. Everything
  there starts at "Leave alone".
* **A look after Windows updates.** When you open the pack, it names the settings
  that an update turned off and brings them back with one button. It cannot check
  all of them. It watches in the background only if you turned on the icon next to the
  clock or the check at Windows sign-in. Both need the installed program.
* **"Apply again".** You can write one setting, or all that are on, once more without
  switching them off. Changes you made in Windows since then are overwritten: the button
  for all of them lists those it can notice first, but it cannot notice all. If an old version of the pack wrote a setting and there is a new
  one, the window offers to update it.
* **An icon next to the clock.** It shows whether the settings are in place and whether a
  game started through the pack is running, and it opens your games and the pack. Off at
  first, only for the installed program. The price: up to 115 MB of memory. Not tested with
  FACEIT or Vanguard. It has two buttons:
  * **"Close extra programs"** frees memory. The first time you see a list and untick what
    you want to keep. After that it closes the rest at once, and unsaved work in those
    programs is lost. The running game and the program it was started from stay open.
  * **"Clear memory"** drops the Windows cache and shows the numbers before and after. It
    usually does not change FPS. You turn it on once in Settings.
* **Tips with buttons.** A screen or memory that runs slower than it can, a graphics
  driver that is too old: the pack tells you, and a button opens the right Windows
  screen or the maker's page. For memory it restarts the PC straight into the BIOS,
  if the PC can do that. First the pack asks you and reminds you what to save and
  where to find the recovery key.
* **The "Drivers and BIOS" tab.** Driver versions of the graphics card, chipset,
  network and Bluetooth, the BIOS version, the refresh rate of the monitor and
  buttons to the official pages. You download the files yourself. The pack does
  not know whether there is a newer version and does not guess. It can install a
  downloaded NVIDIA driver without the extra parts: it checks the signature, reads the list
  of parts from the file and ticks what you need. NVIDIA App is not ticked. You change the
  choice if you like, and the NVIDIA installer opens.
* **An HTML report.** For each tweak it says what the tweak touches, what to expect
  and how sure we are (`measured`, `likely`, `disputed`, `unknown`). The undo
  command is next to every applied module. The pack has 176 of these tweak cards:
  171 in 34 modules and 5 in the experiments.
* **Three experiments** to run by hand if you want to test a popular tweak yourself:
  TimerTool, turning off multiplane overlay, turning off memory compression.

Two settings used to turn on by themselves and now wait for your decision:

* **Stopping Windows from installing drivers.** It keeps an update from resetting
  your graphics card settings. The price: you install the driver for a new printer
  or camera yourself.
* **Memory cleanup.** It runs only when you start it, the PC is slower for the first
  seconds after it, and we have not proven any benefit in games.

If you used an earlier version, both stay on until you turn them off.

## Popular tweaks get refused, with the reason

The report lists 22 popular tweaks the pack leaves alone, each with a reason. Eight
of them:

| Refused | Why |
|---|---|
| Turning off UAC | On Windows 11 it breaks Store apps, Settings, Terminal and Start menu search |
| A timer held at maximum all the time | It skews every measurement; the pack has a precise timer that runs only during a game and only if you turn it on |
| ISLC and resident memory cleaners | The standby list is a file cache, not garbage |
| Deleting services | You get them back only by repairing Windows; the pack changes how they start and deletes none |
| Killing Windows Update | Defender stops getting new definitions along with it |
| Nagle and TCP tweaks | Game traffic runs over UDP, where Nagle does not apply |
| Removing built-in apps | An app you never open does not use the CPU |
| Turning off performance counters | Afterburner, HWiNFO and Performance Monitor stop working |

## Verify your download

Every release carries a `SHA256SUMS` file, and GitHub shows the SHA-256 next to each
file. In PowerShell, in the folder with the archive:

```powershell
Get-FileHash .\CapyBooster-latest.zip -Algorithm SHA256
```

The result must match the first line of `SHA256SUMS`, every character. In Git Bash
or on Linux: `sha256sum -c --ignore-missing SHA256SUMS`.

The archive has no publisher signature that Windows recognises, so Windows may say
the publisher is unknown. The checksum confirms your first download, and the pack
checks [later updates](#updating-and-language) itself.

### What is inside

The 6.2.0 archive holds 295 files. 288 of them are
text you can read: PowerShell scripts, settings, documentation and the C# source of
two small helpers, a game launcher and a timing benchmark. The pack builds those two
on your PC when it needs them. One more file is the icon of the program.

The other six files belong to three programs by other authors. We ship them
unchanged so that the pack also works where GitHub does not open:

| Program in `tools` | What the pack needs it for | Compare it with | Signature |
|---|---|---|---|
| PresentMon 2.5.1 by Intel | measuring frame times | [the author's release](https://github.com/GameTechDev/PresentMon/releases/tag/v2.5.1) | Intel Corporation |
| GoInterruptPolicy 1.9.0 by spddl | viewing and editing interrupts by hand, optional | [the author's release](https://github.com/spddl/GoInterruptPolicy/releases/tag/v1.9.0) | none |
| NVIDIA Profile Inspector 3.0.2.1 by Orbmu2k | viewing NVIDIA driver profiles by hand; the pack itself does not need it | [the author's release](https://github.com/Orbmu2k/nvidiaProfileInspector/releases/tag/v3.0.2.1) | none |

To check them yourself, run this in the unpacked folder:

```powershell
Get-ChildItem .\tools -Recurse -Filter *.exe | Get-FileHash -Algorithm SHA256 | Format-List Path, Hash
```

For the first two, GitHub shows the same SHA-256 on the author's page. The third
author publishes a zip, so unpack it and compare the program inside. You should see:

```
PresentMon-2.5.1-x64.exe      9BEC3083069F58F911E6A512F4806DB51A27BD096103087BC1D05EF54C80A191
GoInterruptPolicy.exe         2FA5D9467FE7BAAB9BD88274B8ABB66E21489DBDB99DD7BE38C7AC36DF093B91
nvidiaProfileInspector.exe    1EBD8129B3C564BF226291FB3344819FD59668066F0C5E03334A69A04A62859E
```

Their licenses are in `tools\THIRD-PARTY-LICENSES.txt`.

## What stays on your PC

* No service and no driver. Once the setup is done and you close the window, only what
  is listed below can run.
* The icon next to the clock or the check at sign-in, only if you turned them on. One
  shortcut in your startup folder starts them. While the icon is there, one PowerShell
  process runs without administrator rights; the check at sign-in takes a few minutes.
* Up to four scheduled tasks, all with CapyBooster in the name:
  * one comes with the *Safe* interrupt setting. At every sign-in it checks the
    interrupt layout without a window, puts it back if a driver update reset it, and
    exits;
  * a one-time task continues the run after a restart;
  * one frees memory, if the cleanup is on. It has no schedule and runs only when
    you start it yourself, with a command, your own shortcut or the "Clear memory"
    button of the icon next to the clock;
  * one runs game mode when you start a game through the pack, if you turned game
    mode on. It has no schedule either.
* A small launcher runs next to a game that you start through the pack and closes
  together with it. For Steam games the pack writes it into the launch options.
* Icons and right-click entries, only if you turned them on.
* Copies of your old settings in the pack folder and in `%ProgramData%\CapyBooster`,
  where only an administrator can change them since 6.2.0, and the scripts of the tasks
  in `%ProgramFiles%\CapyBooster`. The program itself
  is there too if you installed it, and the previous version until the new one
  opens.

The pack goes online for two things. At the start it asks this repository for the
latest version and downloads it if you agree; `START.cmd -NoUpdateCheck` turns this
check off. The icon next to the clock asks about a new version only if you turned that on
in its menu. If one of the three programs is missing from `tools`, it downloads the
same version from the author's GitHub release and deletes the file if the SHA-256
does not match. The buttons to the makers' pages open in your browser.

There is no telemetry. The diagnostics archive stays on your PC until you send it.
It masks your account name, PC name, Steam account numbers and organization domain,
with
[an exception for short and common names](FAQ.md#how-do-i-collect-a-diagnostics-archive).

## Undo

* **One setting:** turn its switch off in Settings and press Apply.
* **Everything:** "Undo everything" on the Results tab, or `UNDO.cmd` next to
  `START.cmd`. `START.cmd undo -Preview` prints the plan and changes nothing. You
  cannot stop an undo halfway.
* "Undo everything" keeps a setting that already worked the same way before the pack, and
  names it at the end. It also keeps a setting whose old value is not on record. To
  reset both kinds to the Windows default, tick the box in the question before the undo.
  It covers only the settings the pack knows.
* Every module saves the old values before it writes, in the pack folder and in a
  machine-wide store, so deleting the folder keeps your way back.
* One exception: if version 6.0.0 or older switched on the NVIDIA settings for CS2, they
  go back to the factory ones. Those versions did not save your earlier values.
* If you turned off Tamper Protection for the Defender setting, turn it back on
  yourself. Windows lets only a person do that.
* A system restore point is the fallback. If Windows cannot create one, the pack
  says so and starts only if you agree to go on without it.

## Requirements

* Windows 11 24H2 (build 26100) or newer is what the pack is tuned on.
* Windows 10 works. Settings that exist only in Windows 11 do not appear there.
* Administrator rights.
* Windows PowerShell 5.1, which ships with Windows. Nothing to install.

## Anti-cheat

The pack leaves Secure Boot and TPM alone. Two *Risky* settings can stop Valorant
and FACEIT games from starting: "Turn off kernel protection (VBS)" and "Turn off CPU
protections". The pack does not touch either unless you tick it, and the window says
this next to the switch. Leave them alone if you play there.

Anti-cheat developers do not promise that starting a game through another program is
allowed. We found no direct ban on it, but we cannot guarantee you will not be
penalised. The window recognises Easy Anti-Cheat and BattlEye and warns you before
it adds such a game to "My games". It does not recognise other anti-cheats, and the
pack adds CS2 without asking. Riot games cannot be added at all.

## Updating and language

At the start the pack checks for a new version, shows what changed and, if you
agree, updates itself in place. Your measurements, saved settings and progress stay.
Your version is at the bottom of Home, next to a "What's new" link.

Updates are signed. Before it replaces any files, the pack checks the signature, the
size and the SHA-256. It does not install a swapped or damaged archive, and the
window names the reason. If the copying breaks off, the previous files come back.

The previous version is kept only until the new one opens for the first time or
finishes a setup in the console. It does not open? Press "Bring back the previous
version". Once the new one has opened, the previous one is gone, even if something
in the new one works badly.

After you go back, the pack waits for the next version and does not offer this one
again. "Install it anyway" still installs it.

This covers updates that the pack downloads itself, starting with 6.0.0. The updater
from 5.8.0 is the one that brings you to 6.0.0: it checks no signature and keeps no
previous version, so the button cannot take you from 6.0.0 back to 5.8.0.

You can also update the installed copy from a folder where you unpacked a newer
archive. The pack then checks no signature and keeps no previous version, so [check
the archive](#verify-your-download) yourself first.

The window speaks English and Russian and follows the language of your Windows.
`START.cmd -Lang en` switches it, and the pack remembers the choice. Detailed output
inside modules stays Russian and is hidden unless you ask for it.

## Questions, results, bugs

* [FAQ](FAQ.md): installing and uninstalling, "no visible difference", undoing one
  module.
* [Discussions → Results](https://github.com/kur7ma/CapyBooster/discussions/categories/results):
  bring your measurements. Reports from other machines produced most of the
  [changelog](CHANGELOG.md).
* [Issues](https://github.com/kur7ma/CapyBooster/issues): something got worse.
  Attach a [diagnostics archive](FAQ.md#how-do-i-collect-a-diagnostics-archive).
* [SECURITY.md](SECURITY.md): how to report a security problem privately.

MIT license.
