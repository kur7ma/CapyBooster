# FAQ

[Русский](FAQ.ru.md) · [README](README.md) · [Changelog](CHANGELOG.md)

Most questions here came from reports, logs people sent and complaints that
something got worse. The rest cover what changed in 6.0.0 and later.

---

## Getting started

### Do I need to install anything first?

No. Windows PowerShell 5.1 ships with Windows and is all this pack uses. Three
programs by other authors are already in the archive, in the `tools` folder:
PresentMon for frame times, GoInterruptPolicy for viewing interrupts by hand and
NVIDIA Profile Inspector for viewing NVIDIA driver profiles. The
[README](README.md#what-is-inside) says where they come from and how to check them.
If one of them is missing, the pack downloads the same version from the author's
GitHub release and checks its SHA-256.

### What do I run?

`START.cmd`, or the Start menu shortcut if you installed CapyBooster into Windows. A
window opens with three choices: "Optimize" does everything in one go, "Choose the
settings myself" shows a switch for each setting, and "My games" lists the games
that start through the pack.

If you prefer the console, run `START.cmd expert`. It offers the same settings, and
`p` takes you through them one step at a time: Enter runs a step, `s` skips it, `p`
shows what it would change, `a` finishes the rest unattended.

### Which boxes should I tick before the start?

None, if you are not sure. The pack turns on the *Safe* settings by itself, and they
do not weaken Windows protection. Everything in the list has a cost, written under
its name, so each one is a trade you make:

* *Your choice*: something works worse or stops working. For example, there is no
  Steam overlay while you play, or you install the driver for a new printer
  yourself.
* *Risky*: Windows protection gets weaker. There are five of these: the protection
  of DirectX 12 games, kernel protection (VBS), CPU protections, program protections
  and Defender.

### Is it safe to run on the machine I work on?

Before a run the pack creates a system restore point and exports the registry
branches it touches. Every module also saves the old values before it writes, in the
pack folder and in a machine-wide store, so deleting the pack folder leaves your
undo path intact. The NVIDIA settings for CS2 from version 6.0.0 and older are the
exception, see [below](#how-do-i-undo-everything).

On a work machine, look at three settings before you tick them. "Turn off kernel
protection (VBS)" and "Turn off virtual machines" stop WSL2 and Docker. With
Defender off, nobody checks files and USB drives.

### Will it close my programs?

Only if you ask for it. There are two places, and both close programs even with unsaved
files, so save your work first:

* **Before a setup**, if you tick "Close all third-party programs and services". You see
  the list before the start and untick what you want to keep. The pack starts the
  services again afterwards. You open the programs yourself. After a restart in the
  middle of a setup it closes them again only if there is still something to measure.
* **"Close extra programs" in the icon next to the clock.** The first time it shows the
  list. After that it closes the ticked programs at once, without questions, and shows
  the list again only when a new program appears in it. The running game, the program it
  was started from, Windows, drivers, antivirus and services stay. The pack names the
  programs that run as administrator, and you close those yourself. To change the list,
  open "Icon settings", "What to close".

"Restart automatically when needed" is a separate box. The pack shows a one-minute
countdown before the restart, and you can cancel it.

### Can I stop the setup halfway?

Yes. Press "Stop after this step": the pack finishes the current step and stops. The
home screen then offers to continue from the same place or to leave it. Until you
choose, the switches in Settings are locked.

If you close the window in the middle of the setup, the pack asks you: stay, go on
without the window or stop after the step. You cannot stop an undo: some settings
would stay new and some would already be old.

### How long does a run take?

5 to 15 minutes, and most of the time you just wait. The longest part is the search
for the best core for the graphics card. It takes up to 10 minutes, the screen
flickers meanwhile, and it needs nothing from you.

Some settings start working only after a restart. Sign in after it, and the window
opens and finishes the run. If you run the pack from its folder without installing it,
Windows asks for permission first: answer "Yes".

### A black window still flashes. Is that normal?

Yes, for a second. It happens when you start the pack from its folder, sign in after
a restart in the middle of the setup, start a game from Steam through the pack, or
use its right-click entries or its taskbar icon. During the setup you see no
console; to look at it, use the "Show the console" link in Details.

If the window does not open, you see the reason and an "Open in the console" button.

### What does "Clear memory" do?

It drops the Windows cache and shows how much memory was available before and after. It
usually does not change FPS, because Windows gives the cache to programs by itself, and
during a game it may cause a stutter. To free memory, use "Close extra programs". Both
buttons are in the icon next to the clock. Before the first use you turn on "Memory
cleanup on your command" in Settings.

---

## Installing and updating

### Do I need to install CapyBooster into Windows?

No, it works the same from a folder. Installing adds a Start menu shortcut and a
line in the list of apps, and you can delete the downloaded folder once the pack
says so. The commands on the taskbar icon become available too; you turn them on
yourself in Settings. The price: other users of this PC will be able to read the
reports in the program folder.

The window offers it once. If you decline, the button stays in Settings, under
"CapyBooster in Windows". The pack does not offer to install from a USB stick or a
network drive.

### Can I delete the old folder?

Wait until the pack itself says that you can. Before that it checks two things:

* Whether a game or a Windows task still points to the folder. If the pack can
  change that, it offers a "Fix" button. Steam has to be closed meanwhile, or it
  will bring the old launch options back.
* Whether your own files are in there. The pack names them, and you take them out
  yourself.

### How do I uninstall CapyBooster?

From the Windows list of apps or with the "Uninstall…" button in Settings. The
window asks whether to put everything back first or to keep the settings and
uninstall only the program. The
[README](README.md#installing-into-windows-and-uninstalling) says what happens in
each case.

Uninstalling does not start while a Steam game or a game started through the pack is
running, or while an unfinished setup waits for a restart. If you never installed
the pack into Windows, undo everything and delete the folder.

### An update does not install, and the window mentions the signature

The pack replaced nothing, and your previous version still works. If the window says
that the signature or the archive does not match, the files that reached you are not
the ones we signed: they were damaged, or somebody swapped them. Try again later. If
that does not help, [write to us](https://github.com/kur7ma/CapyBooster/issues) and
attach the text from the window.

### The new version does not work. How do I get the previous one back?

Press "Bring back the previous version": the button appears in the start window or
in the main window. Your measurements and the copies of your settings stay. The pack
does not offer the version you went back from again and waits for the next one.

There are three limits:

* The previous version is kept only until the new one opens for the first time or
  finishes a setup in the console. Then the pack deletes it, even if something in
  the new one works badly.
* The button cannot take you from 6.0.0 back to 5.8.0: 5.8.0 does not save itself
  before an update. If you put 5.8.0 back by hand, it offers the update again: only
  versions from 6.0.0 on can remember your refusal.
* "Undo everything" deletes the copy of the previous version too, for all folders
  with the pack on this PC.

---

## Results and measurements

### Almost every result says "no visible difference". Is it broken?

No, the pack is working. This is the most common thing people misread. The report
calls the same result "indistinguishable".

The pack repeats every measurement three times. The spread between those repeats is
the noise of the measurement. If the difference between two measurements is smaller
than that spread, you cannot credit it to the tweak, and saying otherwise would be a
guess.

On a quiet machine most system tweaks do not change how evenly the PC responds. That
tells you something too: those tweaks are not what limits your frames.

### Why did it skip the measurements entirely?

On your machine the instrument sees no delays at all, even at its most sensitive
setting. Measuring before and after each group would give you zeros and a long wait,
so the pack skips it and says so.

On such a machine, judge tweaks by measuring in the game itself.

### Two measurements say "cannot compare". Why?

Something bigger than a tweak changed between them: SMT was turned on or off in the
BIOS, or one run was on mains power and the other on battery. Both numbers are real,
but the difference between them says nothing about the setting, so the pack does not
subtract one from the other.

### FPS did not go up. Was this pointless?

Look at the 1% low rather than the average. Almost everything in this pack treats
the dips. A difference under 2% in average FPS proves nothing, because the
measurement itself varies by that much between runs.

---

## My games

### Why add a game to "My games"?

Two settings work only for games that start through the pack: "Separate cores for
the game" and the ones that act while you play. If you turned on none of them, you
do not need this list.

Installed Steam games appear in it by themselves, and you keep starting them from
Steam. You add other games by file, by shortcut or from the running programs, and
start them from the list or from a shortcut that the pack makes if you ask for it.

### Why can't I add my game?

Riot games cannot be added: Riot Client starts them, and the anti-cheat may block
you. Xbox and Microsoft Store games cannot be added either, because only Windows
itself can start them.

### My game has anti-cheat. Can I add it?

The window recognises Easy Anti-Cheat, BattlEye, ACE, EA AntiCheat, GameGuard and
Ricochet, warns you and leaves the choice to you. It may not recognise other anti-cheats.
The pack adds CS2 without asking; the "My games" window asks about it only if the FACEIT
anti-cheat is on the PC. Anti-cheat developers do not promise that starting a game through
another program is allowed. We found no direct ban, but we cannot guarantee you will not
be penalised. If the game does not start, switch it off in "My games".

### I turned on a right-click entry and do not see it

On new builds of Windows 11, hold Shift and right-click. All seven quick access
options are off at first. You find them in Settings, under "Quick access".

The commands on the taskbar icon come only with the installed program. You pin the
CapyBooster icon yourself, and a right-click on it shows the commands.

---

## Things that went wrong for someone

### Valorant or a FACEIT game does not start

Check two switches in Settings, under *Risky*: "Turn off kernel protection (VBS)"
and "Turn off CPU protections". Turn both off, press Apply and restart the PC.

### Steam does not respond after a game

"Put Steam to sleep while you play" pauses Steam during a game. If it stayed paused,
open "My games" and press "Wake Steam".

### NVIDIA Control Panel is missing after a clean driver install

New GeForce drivers do not include it. Install it from the Microsoft Store. The window
says this before the install too.

### A new printer or camera does not work

Check the switch "You install the drivers" in Settings. If it is on, Windows does
not install drivers by itself: download the driver from the maker's site, or turn
the switch off and press Apply. Before 6.0.0 the pack turned it on by itself, and it
stays on after an update.

### I turned Defender off, but its process is still there

That is how it should be. The setting takes effect after a restart. The Defender
process stays in memory but checks no files.

Do not turn Tamper Protection back on while you want the antivirus off. We tested
this on Windows 11 (build 26100): Defender came back at once, without a restart. The
check in the pack shows this state.

### Why are separate cores off by default?

On their own they make things worse, and they did.

This setting can do one thing: remove the fast cores from the pool Windows hands
out. It cannot put your game there. Only the pack's launcher can, so the game has to
start through the pack.

A game started another way gets the cores that were left to the system. On a hybrid
Intel CPU that means the E-cores, together with every background process. In testing
on a hybrid Intel processor a game lost a noticeable share of its frames, and
Explorer opened folders noticeably slower.

If you turn the setting on, the pack adds the launcher to your Steam games itself.
It leaves out the games where it recognises an anti-cheat, except CS2. Those would run on
the slow cores, so add them one by one in "My games", as well as games from outside Steam.

### Windows feels slower, and folders open with a delay

If separate cores are on, that is their cost: the fast cores are reserved for the
game, so Explorer and everything else live on the slow ones. Opening a folder is
work for one core, so you notice it there.

You can turn off "Separate cores for the game" in Settings, or give the system one
or two fast cores back. Run one of these in the pack folder, as administrator:

```
# give the system one fast core back (the game loses one of eight)
powershell -NoProfile -ExecutionPolicy Bypass -File "01-cpu-isolation\apply.ps1" -SystemCores 3

# give it two
powershell -NoProfile -ExecutionPolicy Bypass -File "01-cpu-isolation\apply.ps1" -SystemCores 4
```

Each of these needs a restart. If you turn the setting off, the game does **not**
lose the fast cores: on hybrid CPUs the launcher puts it on the P-cores without any
reservation.

### I unpacked the pack into a new folder. What now?

If CapyBooster is installed in Windows, the window from the new folder tells you so
and offers to open the installed copy. If the folder holds a newer version, it also
offers to update the installed copy to it. Your settings and the copies for going
back are in the installed one.

If it is not installed, run this from the new folder:

```
powershell -NoProfile -ExecutionPolicy Bypass -File "troubleshooting\Check-StalePaths.ps1"
```

The pack writes its path into scheduled tasks, into the registry and into Steam
launch options. An update rewrites the files in place, and those paths stay right.
If you unpack into a new folder, they point at the old one.

Steam games do not need the console. If an old version still starts some of them, the
window of the new one lists them under "Tips" and has a "Switch to this version" button.
Steam has to be closed for that. Your own launch options stay.

The old folder can also keep working without a sign: the task that restores the
interrupt layout runs at every sign-in without a window, and it may bring back the
layout you chose in the old folder.

The tool changes nothing. You may keep two copies of the pack on purpose, so it
shows what it found and prints the commands to fix it.

### I press Play in Steam, the button blinks, and the game does not start

You moved or deleted the pack folder, and Steam still has the old path in the game's
launch options. Open the pack: the window names these games and offers "Fix the
launch". Your own launch options stay.

`Check-StalePaths.ps1` from the previous answer shows the same thing in the console.

### After signing in, a PowerShell window opens with an error

An old one-time task from an interrupted run is still there: you restarted, did not
continue, and started again from another folder. Go through "Optimize" once, and the
pack removes the task. In 6.0.0 a setup that you started in the window also
continues in the window, and if it fails, you see the reason and an "Open in the
console" button.

---

## Undoing things

### How do I undo one setting?

Turn its switch off in Settings and press Apply. If you undid a setting, the pack
does not turn it on again by itself. If the pack has no record of the old value, for
example because the setting already worked before the pack, it sets the Windows default.

Each module folder also has its own `revert.ps1`, and the report prints the exact
command next to every applied module:

```
powershell -NoProfile -ExecutionPolicy Bypass -File "02-interrupts\revert.ps1"
```

### How do I undo everything?

Press "Undo everything" on the Results tab, or double-click `UNDO.cmd` next to
`START.cmd`. Both return the settings to what they were before you first ran the
pack. `START.cmd undo -Preview` shows the plan without touching anything.

Four things to know:

* Settings that already worked the same way before the pack stay, and the window names
  them at the end. So do settings whose old value is not on record. To reset them to the
  Windows default, tick the box in the question before the undo, or run the undo again
  with the box ticked. It covers only the settings the pack knows.
* If version 6.0.0 or older switched on the NVIDIA settings for CS2, they go back to the
  factory ones, not to your own: those versions did not save them. From 6.1.0 on you get
  your own back.
* If you turned off Tamper Protection for the Defender setting, turn it back on
  yourself in Windows Security.
* If you pinned the CapyBooster or "My games" icon to the taskbar, you unpin it
  yourself.

If something goes wrong beyond that, use the system restore point that the pack
created before the run.

### The report says a module is applied, but the registry disagrees

Trust the registry. The whole system has one, while the pack's log only knows what
*that copy* of the pack did. It cannot see a manual edit or an undo from another
copy. The report has a separate section for this case, with a command that brings
the log back in line.

---

## Under the hood

### Why are there programs in the archive?

They are the three programs from the first answer. Some people cannot open GitHub,
and without PresentMon the pack cannot measure frames, so we ship them unchanged.
When we build a release, a check compares each one with a stored SHA-256. The
[README](README.md#what-is-inside) has the list and a command to check them.

### What is checked before a release?

Automatic checks run before a release can be built, and a failure stops the build. A
release does not build without our signature either. Among the checks:

1. **Syntax.** Every script parses.
2. **UTF-8 with BOM.** A script without it will not run correctly on a Russian
   Windows.
3. **Data files.** Every data file parses.
4. **Windows PowerShell 5.1 only.** Nothing that needs a newer PowerShell gets in,
   because Windows ships with 5.1.
5. **Tweak cards.** Every card uses only known values, or the report would silently
   show a blank.
6. **Printed commands use full paths.** A relative path is useless in a console that
   opened in the system folder after a reboot.
7. **No dead Windows mechanisms.** `wmic`, VBScript and the old WMI commands cannot
   come back into the pack.
8. **Russian and English texts agree.** A missing line does not crash anything, it
   quietly shows a placeholder in the middle of a sentence.
9. **Game profiles.** A typo in a profile would leave a game without its priority
   setting.
10. **Core layout.** The split of cores between the game and the system is tested on
    known processor layouts.
11. **A clean system check.** The system check must finish without hidden errors:
    accumulated noise buries the real problem in someone else's diagnostics.

### Why is `wmic` mentioned everywhere if the pack does not use it?

Microsoft removed `wmic.exe` from Windows 11 24H2. Many popular tweaks and guides
rested on it, so those tweaks stopped doing anything, without errors and without any
sign. The pack explains that wherever the old behaviour is relevant, and a release
check makes sure it can never call `wmic` itself.

### Why does the pack say what it deliberately does not do?

If a tuner lists only its wins, you have to trust it. We would like you to be able
to check. The report has a section for refused techniques with a reason for each,
see the table in the [README](README.md#popular-tweaks-get-refused-with-the-reason).

### What data leaves the computer?

None, unless you send it yourself. The pack goes online for two things: it checks
for its own updates and downloads one of the three programs if its file is missing.
The icon next to the clock asks about a new version only if you turned that on in its
menu.
The HTML report loads no external resources and opens offline.

Buttons such as "Driver page" open the maker's site in your browser. The pack does
not put the model of your PC into the address: you can copy the model and paste it
into the search yourself.

### How do I collect a diagnostics archive?

Run this in the pack folder:

```
powershell -NoProfile -ExecutionPolicy Bypass -File "troubleshooting\Collect-Diagnostics.ps1"
```

It puts one zip on your desktop with the logs, the state of the modules, the
measurements and a fresh system check. You send it yourself if you want to. The
script masks your account name, PC name, Steam account numbers and organization
domain.

There is one exception. If your account or PC name is shorter than three letters or
is a common word such as `admin` or `home`, the script cannot replace it safely. It
hides such an account name only in folder paths, leaves such a PC name as it is and
tells you about it.

---

## Credits

The core reservation approach and the idea of searching for the best core for GPU
interrupts come from valleyofdoom's research
([PC-Tuning](https://github.com/valleyofdoom/PC-Tuning),
[AutoGpuAffinity](https://github.com/valleyofdoom/AutoGpuAffinity)). The archive
also holds the CS2 settings of five pro players, copied by hand from
[prosettings.net](https://prosettings.net) when we prepare a release. The window
does not offer them; the `15-cs2` module is for those who run it by hand.
