# Changelog

Only what shows from the outside. Technical detail lives in the code and in the
module READMEs.

Format: each section starts with a version and a date, each change with a bold
heading. The updater shows those headings before it installs anything.

---

## 6.2.2 - 31 December 2026

**Steam games no longer get stuck on an old version.** If you unpacked a new CapyBooster next to the old
one, some games could keep starting through the old version. "Tips" now shows which games these are and
has a "Switch to this version" button. Your own launch options stay. If you keep two copies on purpose,
you can hide the tip.

**The true reason when a service did not stop.** For services of third-party programs, such as a VPN, the
report could say "did not close even when forced", although CapyBooster never forces them. It now says
what really happened: the service did not stop, or Windows started it again by itself. If such a service
takes a moment to stop, CapyBooster no longer takes that for a refusal.

**No more false warning after a restart.** If the PC restarted in the middle of the setup, CapyBooster
could take its own note about continuing for a trace of another copy and advised you to remove it. Now it
recognises its own note. It still warns you about a second copy of CapyBooster on this PC.

**Programs no longer close for nothing after the restart.** With "Close all third-party programs and
services" ticked, CapyBooster closed them again after the restart even when no measurements were left.
Programs such as AMD Adrenalin then stayed closed. Now it closes them after the restart only if there is
still something to measure.

**The icon by the clock is lighter.** It takes about 40 MB less memory and half the processor time. It
notices games, setup and news as quickly as before. How much memory you get back depends on your
processor. After the update you will see it from the next sign-in to Windows.

**Steam games start more reliably.** A game starts even when CapyBooster could not read the processor
cores. Launch options you typed in Steam just before the setup are no longer lost. If CapyBooster cannot
save a copy of them first, it leaves them alone. An empty settings file of an old Steam account no longer
blocks the game list. If your own program stands before the game in Steam, it now starts in the game's
folder.

**"My games" sees a new game right away.** A Steam game installed while the window is open can be added
without closing it.

**Game session on a busy PC.** It now turns on in time even when the processor is loaded. Apply this
setting again for that to work.

**Undo takes better care of your settings.** If the power goes out while your earlier settings are being
saved, they are not lost. If such a record is damaged anyway, "Undo everything" names it and takes the
earlier settings from other saved copies, if there are any. Undo no longer switches on a network card that
you had switched off. More registry branches are saved before the first changes: graphics, memory, games
and privacy were added.

**Undo from any folder.** `UNDO.cmd` also works when the folder name has % or ^ in it.

**The window says more exactly what happened.** When a mandatory step fails, the result no longer says
"the rest is done": it says that the next steps did not start. If you stop the setup after such a step,
the result names it. If updating the installed copy fails, the window says that the copy may be only
partly updated. "Not touched" no longer lists settings your PC does not have. A minimized window that you
close in the middle of work comes back and shows its question.

**The console remembers your choice after a restart.** If you chose to run everything without questions at
one of the steps, CapyBooster continues that way after a restart.

**The check and the report give less needless advice.** DDR5-6000 and faster memory with its profile on no
longer gets a warning that the profile is off. The report no longer offers commands that do not work on
your PC and says why instead. The check shows whether "Fewer background services" and "Fewer background
tasks" are applied. A home PC with a work account is no longer taken for a company-managed one without a
reason.

**More honest measurements.** If the game froze for a second or longer, the measurement and the report say
so. The graphics card core search keeps a core only when every core was measured at least twice. If a
search in a game will only measure and keep nothing, it says so before it starts. A cut-off download of a
measuring tool no longer counts as installed.

**Memory compression with 16 GB.** Turning it off on such a PC now needs a separate confirmation: there it
only hurts.

**Diagnostics archive.** It no longer keeps part of the name of another user of this PC.

**English text in the English version.** The report, the check and the updater no longer show Russian
lines there. The update itself will speak English from the next time on.

## 6.2.1 - 30 December 2026

**A new driver no longer undoes your CapyBooster settings.** Installing an NVIDIA, Radeon or network
card driver can erase some of the settings, sometimes only after the restart. CapyBooster now notices
both, even if you have not opened the window yet, names what was erased and brings it all back with
one button. If you install the NVIDIA driver
from the CapyBooster window, its settings come back on their own: there is a checkbox for it.
CapyBooster leaves alone what you changed yourself. The internet drops for a few seconds while the
network card settings come back.

**A guide to the window.** On the first start CapyBooster shows you around in eight steps: the
shelves, the cards, "Apply", the report and undo. You can skip the guide and open it again later
with the question mark in the header.

**Drawings for the settings.** There are 22 new drawings: click "Show me" next to a setting, a question
or a tip. They show what will change or where to click in Windows.

**The windows have their own header.** Instead of the Windows title bar, CapyBooster has a header in
the colour of the window. The main window keeps its three buttons, and "My games" and "Close extra
programs" have only the cross.

**The check reads the driver itself.** If the NVIDIA settings or the graphics card core were
lost, it says so. Before, it could report that everything was in place.

**"Clear memory" works on a busy PC too.** Under load the button used to wait for a long time
and then show an error. Now the clearing does not wait in line, and if the PC is still too busy,
the window says so. If you already use it, there is nothing to set up again.

**Each Windows account gets its own settings back.** If CapyBooster was used from two accounts
on one PC, undoing it in one no longer touches the personal settings of the other. If some
settings belong to another account, CapyBooster says so.

**A folder from another PC.** If you bring CapyBooster over from another PC, its records of
that PC's earlier settings are not used on this one. If the records are old and carry a different
PC name, CapyBooster asks once whether you renamed this PC. Until you answer, it neither uses nor
deletes them.

**Undo works after a hardware change.** If a graphics card or network adapter was removed or
replaced, the undo still finishes and names what can no longer be put back. It also finds a
network adapter after its connection was renamed.

**Undoing the core layout.** Undoing the interrupt layout restores what was there before
CapyBooster, even if the step was turned on twice, and keeps the core found for the graphics
card by the core test. After that test the card starts using the chosen core right away.

**Memory integrity.** If you turned it on in Windows yourself, "Undo everything" and
uninstalling CapyBooster will not turn it off.

**CS2 video for two Steam accounts.** Undo returns the earlier settings to both accounts and
leaves alone what you changed in the game later.

**"My games"** no longer mixes up Steam accounts. Games with ACE, EA AntiCheat, GameGuard or
Ricochet are not added on their own: CapyBooster asks first.

**Two games in a row.** A second game started right after the first one gets its game session
too. A service that did not start after a game is no longer forgotten: CapyBooster tries again
and shows it in the check.

**Games with their own launch options.** A game that already has its own command in the Steam
launch options now starts through CapyBooster too. The options reach the game unchanged, even
with characters such as & and %. To move games you have already set up to the new way of
starting, press "Apply everything again" in Settings: Steam closes and opens again by itself.
After separate cores are turned off, the game gets all cores and threads again.

**Printing in the service presets.** Balanced and Aggressive no longer touch the print service.
If you turned one of them on earlier and your printer does not print, turn "Fewer background
services" off and on again.

**Scheduled tasks.** In new Windows builds the task that collects compatibility data has a
different name, and "Fewer background tasks" missed it. If you already turned this on, press
"Apply again" on its card.

**Installing the NVIDIA driver.** CapyBooster tells you which option to choose in the NVIDIA
window if you do not want NVIDIA App. If NVIDIA reports a failure but the new driver is already
running, it tells you there is no need to install it again. A graphics card without a driver now
shows up in "Drivers and BIOS" too.

**Radeon settings right in the window.** On PCs with a Radeon card, the Drivers and BIOS page now has
a "Radeon settings" card: Anti-Lag, frame limit, Chill, Boost, Fluid Motion Frames, sync and picture
sharpness. It shows what is set now and what each change costs. Only what you choose is changed, for
all games at once. Settings that do not work together with your choice are turned off and named. Set a
list back to "Leave alone" and the earlier value returns. We have not changed settings on a real
Radeon yet, so if something goes wrong, please tell us.

**Radeon.** If the driver refuses one of the settings, CapyBooster names it and keeps the rest
on. If it refuses to force VSync off but leaves the choice to the game, the step counts as done:
turn VSync off in the game itself.

**Tips for Radeon.** CapyBooster now tells you when FreeSync or Resizable BAR is not working and
where to turn it on. It also tells you when the driver adds its own frames (AMD Fluid Motion
Frames): in shooters it is best turned off. It changes none of this itself. "Drivers and BIOS" has a
new card about a clean AMD driver install.

**One memory module.** If a desktop PC has only one, a tip explains what a second one gives.

**Continuing after a restart.** If you run CapyBooster from an ordinary folder without
installing it, Windows asks for permission after you sign in, and then the setup continues.
Nothing changes for the installed program.

**A disconnected Steam drive** no longer stops you from turning settings on and off.

**A step that could not change anything** is no longer marked as done: you see the error and
the reason.

**More honest measurements.** CapyBooster says "better" or "worse" only when the difference is
larger than the usual spread between runs. If a measurement failed, it says so instead of using
the previous result. The report no longer says that settings are on when none are.

**A more accurate check.** It compares the values in Windows with the ones CapyBooster set. PCs
with Intel but without Dynamic Tuning, and PCs where you turned virtualization-based protection
on yourself, no longer get needless warnings. Restore point storage is checked on Windows in any
language.

**Leftovers of old optimizers.** CapyBooster no longer mistakes your own startup.bat for one of
them. Undo returns every file taken from the Startup folder, not only shortcuts.

**Narrow window.** "Turn all on" in Settings no longer covers the "Quick access" shelf.

**The guides** describe the first screen as it looks now.

## 6.2.0 - 28 December 2026

**The Settings tab no longer needs scrolling.** The cards sit on four shelves: "Safe", "Your
choice", "Risky" and "Quick access". If the cards do not fit, turn the shelf's pages with the
arrows, the mouse wheel or PageUp and PageDown. A dot on a shelf means it holds an unsaved
change or a warning. The questions before "Optimize" are on the same kind of shelves.

**"Drivers and BIOS" has shelves too.** There are two: "Graphics card" and "Motherboard and
monitor". NVIDIA settings open on their own page. If you press "Back" without applying, your
choices stay.

**A quiet background on Home.** Stars or snow, and if you do not want one, choose "None" in
the bottom right corner. It freezes by itself during a game, a measurement or tuning, on
battery, and while you are in another window.

**"Show me" hints.** Quick access cards have a short drawing of where the item appears and
what to click. There are drawings for the clean driver install, DDU and entering the BIOS too.

**"Close extra programs" in the icon next to the clock.** It closes the programs you do not
need now and frees memory. The first time it shows a list: untick what you want to keep,
Discord for example. Your choice is remembered, and from then on the button closes the rest at
once, without questions. Unsaved work in the closed programs is lost. The game and the program
it was started from stay open. CapyBooster does not close Windows, drivers, antivirus or
services. It names the programs that run as administrator, and you close those yourself. When
a new program appears, the list opens again. You can change it in "Icon settings", under
"What to close".

**"Clear memory" in the same place.** It drops the Windows cache and shows how much memory was
available before and after. It usually does not change FPS: Windows gives the cache to
programs by itself. To free memory, use "Close extra programs". The cleanup has to be turned on
once in the settings, otherwise the button takes you there.

**Clean NVIDIA driver install: you see what will be installed.** The list of parts comes from
the file itself, and what you need is already ticked. Three buttons change the choice at once:
"As recommended", "Driver only" and "Everything". NVIDIA App is not ticked at first, and when
you tick it, you see what comes with it. If your sound goes through the graphics card and you
untick the sound part, CapyBooster warns you. New GeForce drivers do not include NVIDIA
Control Panel, it is installed from the Microsoft Store: the window says so before the
install. After the install you see which parts are there. We have not tested a real install
yet.

**The language changes at once.** After you switch between RU and EN, every label is in the
new language right away. Some words used to stay in the old one for a few seconds.

**You can see your version.** It is at the bottom of Home, next to a "What's new" link. The
page tells what changed in each version since 6.0.0 and works without the internet. After an
update the link has a green dot until you open it.

**A loading window without a frame.** You can drag it by any empty spot. If loading takes
longer than 30 seconds, a "Close" button appears.

**The window fits small screens.** On a 1366×768 laptop and on Full HD at 150% scaling the
bottom buttons no longer go off the edge.

**A setting you turned on no longer goes back to off.** This happened when it was already
working in Windows before you turned it on in CapyBooster: the switch moved back by itself.
Five settings were affected: "Fonts and notifications give way", "Windows sign-in gives way",
"Group Windows services together", "Turn off CPU protections" and "Turn off Defender
antivirus". Turn such a setting on once more and it will stay on. The first four correct
themselves after the update if CapyBooster itself wrote them earlier and still has the record.

**You can now turn such a setting off.** CapyBooster does not know what it was before, so it
goes back to the Windows default, and the log says so. "Headroom for heavy games", "Precise
timer in games", "No replay recording in the background" and "Turn off protection of DirectX 12
games" now turn off too, even if they were already in place.

**"Undo everything" keeps what was there before CapyBooster.** If a setting already worked that
way before it, the setting stays, and the window names it at the end. To reset these settings to
the Windows default too, tick the box in the question before the undo. It covers only what
CapyBooster knows. If you change your mind later, run the undo again with the box ticked.

**Undo records are protected.** Only an administrator can change them now. Records from earlier
versions stay where they are and keep working.

**Undo is more accurate.** The graphics card core choice and the interrupt layout can be undone in
any order. The very first records of your settings are no longer lost when they move over from
the program's old name.

**An update no longer deletes an unpacked copy of the program.** This could happen if its folder
was right inside Program Files under the name CapyBooster.

**The taskbar icon menu does not disappear.** "My games", "Drivers and BIOS" and "Settings" stay
in it even if you open CapyBooster from Start.

**The "My games" icon in Start no longer gets lost.** CapyBooster could fail to recognize it,
report it missing, and then remove it.

**Steam and the report open with normal rights.** The administrator rights CapyBooster works with
are no longer passed on to them.

**"Update settings" does not ask twice.** After you pressed it, the "can be updated" card
could come back for a short time although everything was already updated. Now it stays only
if something could not be updated.

**You can see why there is no Defender switch.** If Defender does not respond on your PC,
Settings now says so on the "Risky" shelf. Before, the switch was simply missing.

## 6.1.0 - 27 December 2026

**Icon next to the clock.** It shows whether your settings are in place, whether a game
started through CapyBooster is running and whether Windows is waiting for a restart. If
settings have been reset, the icon tells you and opens them. It also opens your games,
"Drivers and BIOS" and the main window. It is off at first, and the switch is in Settings.
CapyBooster has to be installed in Windows. The price: while the icon is there, it takes up
to 115 MB of memory. We have not tested it with FACEIT or Vanguard. Windows 11 hides the icon
behind the arrow at first, so drag it onto the taskbar.

**Check at Windows sign-in.** For those who do not want the icon. After you sign in, at most
once a day, the program checks whether your settings have been reset, and it shows a message
only if something is wrong. Off at first. CapyBooster has to be installed in Windows for this
too.

**"Apply again".** Every setting that is on has this button. You no longer have to switch the
setting off, restart and switch it on. At the bottom of Settings there is one button for all
of them, "Apply everything again". It rewrites what is on, even if you later changed it in
Windows. The program notices some of those changes and lists them first, so you can decide
what to write again. It cannot notice all of them. The button on a single setting writes at
once, without a list. The button for all of them does not repeat the graphics card core pick
or the program guards. What is off stays off.

**You can see what is outdated.** Every setting now has a version. If your PC has an old one,
the home screen names those settings and offers to update only them.

**NVIDIA settings in the CapyBooster window.** On the "Drivers and BIOS" tab you can choose
the graphics card power, a frame limit, vertical sync, the shader cache and ten more
settings. Most of them can be set for all games or for one that you pick. The shader cache
and G-SYNC are for all games only, low latency is for one game only. Everything starts at
"Leave alone", and each setting shows its price. Set it back to "Leave alone", press "Apply",
and the driver has what it had before CapyBooster. On a real card, an RTX 3080, we tested
writing and undoing two of the settings. The rest are not tested on a real card yet.

**Clean NVIDIA driver install.** Download the driver from the NVIDIA page and choose the
file. The program checks the signature, and you tick what to install besides the driver:
sound through the monitor, PhysX, NVIDIA App. Then the NVIDIA installer opens, and you go
through its steps yourself. We have not tested a real install yet.

**"Download DDU" button.** It opens the page of DDU's author. DDU removes the graphics driver
completely, for when a new one will not install or you changed to another brand of card. The
order of steps is written next to the button.

**The NVIDIA profile for CS2 no longer erases your settings.** It used to replace the whole
profile of the game, and undo set factory values. Now it changes five settings only, and undo
brings back what you had. If version 6.0.0 or older switched the profile on, undo brings back
factory values, because that version did not save your earlier ones. We have not tested this
on a real card yet.

**One card for the motherboard.** BIOS, chipset, network and Bluetooth used to be separate
lines, although the page of the board has them all. Now, if the maker is known, there is one
card.

**The home screen does not jump.** A new card appears below the ones already on the screen,
so a button does not move from under the mouse.

**"My games" in the desktop menu opens.** In 6.0.0 the entry was there, but the list of games
did not open. If you have the entry on, it repairs itself when you open CapyBooster.

## 6.0.0 - 26 December 2026

**CapyBooster can be installed into Windows.** It appears in Start and in the list of
apps, and you can delete the folder from your downloads. Settings, the copies for going
back, your games and the game profiles you added yourself move with it. The offer comes
once, nothing is installed by itself.
The price: other users of this PC will be able to read the reports in the program folder.
The pack still works from a plain folder as before.

**The pack checks the old folder for you.** If a game still points to it, the program
names the game and offers to fix it. If your own files are in there, it says so too. "You
can delete the folder" appears after this check.

**Uninstall from the Windows list of apps.** Choose: put everything back first, or keep
the settings and remove the program alone. Games start from Steam either way. The copy for
going back stays on the PC: download CapyBooster again and it can restore the settings.
Your own files in the program folder are not deleted. The exception: the `results` and
`backups` folders inside it are deleted whole, so copy your reports first.

**Updates are signed now.** If somebody swapped the archive or it is damaged, it does not
install, and the window names the reason. This covers the archive the program downloads
itself. A folder you unpacked yourself is not checked. If an update breaks off halfway, the previous
files come back.

**The "Bring back the previous version" button.** The previous version is kept until the
new one has opened and looked at your PC. If it does not open, you can bring the old one back. The
program does not offer the version you went back from again: it waits for the next one, and
an "Install it anyway" button stays.
"Undo everything" deletes the copy of the previous version too, for all folders with the pack.

**Buttons in the advice.** A button next to the advice opens the right Windows screen or
the maker's page, or restarts the PC straight into the BIOS. Before the restart the program
asks you, and tells you what to save and where to find your recovery key.

**The "Drivers and BIOS" tab.** It shows the driver versions of your graphics card,
chipset, network and Bluetooth, the BIOS version and the monitor's refresh rate. The
buttons lead to official pages, you download and install yourself. The program does not
say whether there is a newer version: there is no reliable source.

**No black windows.** At the start you see a small window, "Opening CapyBooster…", then
the big one. A link in the details shows the console during the setup. If the window does
not open, you see the reason and an "Open in the console" button. The step-by-step setup is
still there: `START.cmd expert`. A black window still flashes for a second when you start
from the folder, sign in after a restart, start a game from Steam or use the right-click
menu or the taskbar icon.

**"Stop after this step".** The program finishes the current step and stops. You can then
continue or leave it. If you close the window in the middle of the setup, it asks what to
do.

**Blocking drivers from Windows is now a question.** The pack used to turn it on by itself.
The price: you install the driver for a new printer or camera yourself. So it is off at
first. If you turned it on earlier, it stays, and you can turn it off in Settings.

**CapyBooster on the right-click menu.** "Open CapyBooster" on the desktop, and commands on
the taskbar icon: My games, Drivers and BIOS, Settings. These are two new switches, both
off at first. The commands on the icon come only with the installed program.

**"Undo everything" is more exact.** It no longer says "not everything came back" because
of a healthy disk. If the record of a step is lost, it names the step. Two hidden power
settings are hidden again.

**The first start on a new PC is faster.** The window could take several minutes to open,
with an empty console all that time. If the first look at the PC takes too long, the program
tries once more and does not start the setup blind.

**"No" to the restore point question means no.** If you did not agree to go on without a
restore point and no step has run yet, the window says so: the setup did not start. It used
to say that almost everything was done.

**"Memory cleanup" no longer turns on by itself.** The window used to promise that memory is
freed before a game, but that only happened if you started the cleanup by hand. Now it says
so, and the setting turns on only when you choose it.

**Turning the antivirus off: clearer what is going on.** If Tamper Protection is still on,
the window says so instead of silently asking again. If you turned it back on later and the
antivirus works again, the check shows it. The description now says that the antivirus
process stays in memory, although it does not check files.

**Small things.** On an English Windows the log no longer shows question marks instead of
text. The switches follow the screen reader and voice control.

## 5.8.0 - 24 December 2026

**A new window: one button.** Press "Optimize" and the pack turns on the proven
settings. Whatever has a cost is asked once, on one screen before the start: each
item says what you get and what you pay. Everything there is off by default.

**START.cmd opens the window at once.** The "window or console" question is gone. If
you prefer the console, step by step, use the link on the first screen or
`START.cmd expert`. The window itself now tells you about a new version and about
games that will not start from Steam, with "Update" and "Fix the launch" right there.

**The result names the settings.** It used to be one number, and nobody could tell
where it came from. Now you see what was turned on just now, what was already on and
what the pack left alone. A setting that was already in place no longer counts as
turned on.

**Everything that needs you now happens in the first minute.** The restore point,
Tamper Protection and the restart are settled before the start. Then you see "The
rest is automatic, you can step away", and no more questions follow. The pack can
restart the PC itself if you ticked that: a one-minute countdown comes first, and
you can cancel it. If the measurement program could not be downloaded, the pack
applies the settings without it and tells you there will be no before-and-after
comparison for games.

**You can close everything unneeded before the start.** It makes the measurements
more accurate. The pack shows a list of third-party programs and services, and you
untick what you want to keep: it remembers that. The rest is closed by force, even
with unsaved files, so save everything first. The pack starts the services again
afterwards; the programs are yours to reopen. It does not touch Windows, drivers,
the antivirus, anti-cheats and screen readers. This item is off at first. If a run
was interrupted, the pack shows the warning and the list again when you continue it.

**Settings one by one.** On the "Settings" tab each has one switch: turn it on and
it is applied, turn it off and it goes back to how it was. Some settings need a
restart, and the pack says so. The one exception is the NVIDIA profile for CS2: it
goes back to factory settings. Settings are sorted into safe, your choice and
risky. Service steps and whatever does not fit your PC are gone from there.

**Simpler texts.** The descriptions of the settings, the questions and the report are
rewritten in plain words.

**The report tells you when there is no antivirus.** If none is working on the PC, the
first card says so. And a game session turned on from an older pack folder is no longer
called "not applied".

**An old setting can stay as it is.** If the pack finds a leftover of an old tweak and
you want to keep it, the link "Leave it as it is and stop asking" is under the
question. Once you answer "no", the report no longer puts that finding in the headline.

**The NVIDIA profile finds CS2 on any drive.** It used to look only in the usual Steam
folder.

**Other scripts in the pack folder no longer stop the launch.** The pack checks only
its own files, and if something is wrong with them, the window says what happened.

**Three window themes.** Blue, dark and light, switched with the dots at the top
right. On the first start the window is light or dark, the same as Windows.

**My games.** A small window that shows which games start through the pack, with a
switch for each. Add a game from outside Steam by its file, by its shortcut, or
pick it from the running ones. You decide how to open the window: an icon in
Start, a right click on the desktop, a right click on the game itself. You can
also turn on a second shortcut for games outside Steam. These are separate
switches in Settings, all off at first. Steam games need none of this.

**Games with anti-cheat are added only one by one.** The pack warns you first and
waits for your consent, and it never adds Riot games such as Valorant. The answer
"all" used to take such games too. This does not apply to CS2. If a game could not
be checked, the pack asks too.

**A "Wake Steam" button.** If Steam stayed paused after a failure and does not
respond, the button appears in My games.

**The pack notices when Windows has reset settings.** When you open it, it says what
was lost after an update, and one button returns only what it named. It does not offer
what you turned off in the pack yourself. Not every setting can be checked this way;
about the others the pack stays silent. It checks nothing in the background.

**Hints.** The pack tells you if the screen or the memory runs slower than it can,
or if the graphics driver is a bit old, and shows where to fix it. It changes
nothing here itself, and you can hide a hint you do not need.

**A clearer console.** The same names and the same questions before the start, you
see which step is running and how many there are, and a short summary at the end.
Enter now starts the optimization: questions first, then Enter once more. Step by
step is the P key.

**"Undo everything" returns everything.** Windows tasks, the network, the disk, the
NVIDIA profile and a few more things had to be returned one by one. Now one
button does it, and if something cannot be returned, the pack names it and says
why. The NVIDIA driver for CS2 goes back to factory settings, not to your earlier
ones: the pack has no copy of them. If you had changed that profile yourself, set
it up again. The window reminds you of this at the end, and of Tamper Protection
if it is still off.

**"Undo everything" can be run as many times as you like.** A second run in a row
put the tweaks back and reported that everything was undone. A repeated run is
now harmless, and it repairs the PCs where this already happened. While the pack is
working in another window, the undo does not start.

**What you undo stays undone.** After you return a setting to how it was, the next
optimization leaves it alone until you turn it on yourself. The pack does not keep
the answers of a finished run: next time it asks again.

**What you turn off in Windows itself stays off too.** If you put back a setting with
a cost right in Windows, the pack shows it as off. Before the start it asks about it
again and says that it applied it before. The same happens if a Windows update reset it.
For the antivirus and Hyper-V it knows after a restart. It turns Hyper-V off only when
you tick Hyper-V itself, and when you untick one of the protections, the others stay as
they were. The pack cannot see this for every setting.

**Steam is not closed without a warning.** If Steam has to be closed to set up
games, the pack says so beforehand. If it had no chance to warn you, it postpones
that step and says why. While a Steam game is running, the game setup and the undo do
not close it and ask you to close the game first. After "Undo everything" the pack
opens Steam again if it was the one that closed it.

**The pack waits for the restart.** If some steps are postponed until a restart, the
window offers to restart the PC instead of starting over. Postponed steps are no
longer lost. Until the run is finished, the settings and My games are closed,
otherwise the pack would finish it with your old answers. If you do not want to
finish it, press "Do not finish": what is already on stays on, and the settings
open at once.

**Undoing one setting brings back what was there before the pack.** After a step
had been applied twice, a revert returned the values of the previous run, not the
original ones. And if a revert did not work (Steam not closed, a tool missing),
the step no longer counts as reverted: the pack says what went wrong. If you had
switched the hypervisor start off before the pack, it stays off after the undo.

**Game mode lasts until the game ends.** It used to stop as soon as the launcher
closed. Now it waits until every program from the game folder is closed. If the
launcher stays open, Steam and the services stay paused too.

**The antivirus really turns off.** If you chose this item, the pack used to open
Windows settings and stop there. Now it waits for you to turn off Tamper
Protection, checks that and turns the antivirus off. Sometimes it goes off only
after a restart. If it did not work, the pack says so.

**The English version asks in English.** Questions inside the steps used to be in
Russian.

**Traces of old tweaks now say what they affect** and what a fix changes.

**The classic right-click menu works again.** After the November update of Windows
11 the old way stopped working. The pack has added the new one and offers the step
again if you had already applied it. Microsoft does not support this method, so on
some builds the menu may stay the new one.

**The regular Windows 11 menu comes back.** No revert removed the old
right-click menu that the pack turns on.

**"No" means "no".** If a restore point could not be created and you refused to
go on without one, the run stops. The pack names the reason and offers to go on
without one at the next start. In step-by-step mode a stray key no longer runs the
step: the pack asks again. The protection of DirectX 12 games is
turned off only if you ticked that item yourself.

**Games in folders with brackets start through the wrapper.** A library such as
"Games [SSD]" kept the game from starting. Options such as "-language:english"
now reach the game whole. Your own launch file with a similar name is no longer
taken for the pack's wrapper. If the brackets are in the path to the pack itself,
it says so at once and asks you to rename the folder.

**The wrapper recognises its own game.** When a game restarted itself, the
wrapper could take another program with the same name for it.

**Steam opens with normal rights after the game setup.** The pack used to start
it as administrator, and every game then ran that way too.

**Laptops: the on-battery mode stays yours.** The pack's power plan changed it
as well, although it promised not to: the laptop did not go to sleep by itself
and drained faster. To fix a plan that already exists, apply the power step once
more.

**Back-to-back measurements no longer disturb each other.** The window had no
time to go to sleep when the next measurement began at once, and such
measurements took a few seconds longer.

**The long core selection shows its progress.** The bar stood still for up to
ten minutes; now you see how many options have been checked.

**Another Windows account.** If the rights were given with another user's password,
the pack says at once whose personal settings will change and asks you to open it
yourself after the restart: it used to promise to open and did not.

**The NVIDIA driver setting is offered only on a PC with an NVIDIA card.**

**The system check gives no useless advice.** It no longer suggests a
measurement where it would show nothing, or turning off an antivirus that does
not respond. Ryzen AI and Core Ultra 200 processors get no false warnings.

**A cleaner diagnostics archive.** The user and computer names are replaced in
every text file of the archive; some files used to be skipped. Passwords from game
launch options do not get into the archive.

**A failed update can be repeated.** If a file was in use, the pack considered
itself updated after the failure. Now it first checks that every file is free,
and offers the update again. A window that
stayed open during the update starts nothing and asks you to open it again.

**Safer.** Tasks that run with system rights start code only from a folder that
ordinary programs cannot write to. A task from an earlier version is moved by
itself on the first start.

---

## 5.7.9 - 17 November 2026

**The Steam wrapper window no longer sits on the taskbar.** On Windows 11 the
console window that opens when a game starts through the pack's wrapper stayed
on the taskbar for the whole game. Now it closes a fraction of a second after
the launch, and the wrapper keeps working without a window.

**Games with launch options like "-w 1920 -h 1080" start through the
wrapper.** The wrapper took such game options for its own, and the game did not
start at all, with not a single line in the log. Game options now reach the
game as they are.

**Faster start.** The update check and the search for traces of old pack
versions in Steam ran one after another and took up to 10-20 seconds between
the language choice and the "window or console" question. Now they run at the
same time, right after the language choice, and the question shows up within a
couple of seconds.

**A clear question for opt-in steps.** Instead of "This step is OFF by
default. Turn it on anyway?" the pack asks "Apply this step?". For a step that
itself turns something off (virtualization-based security, for example) "turn
on" read the wrong way round. If the step is already applied, the pack says so
and keeps things as they are by default. The card label now reads "opt-in
only".

**The window during measurements.** Before a measurement the window says what
is being measured and roughly how long it takes, then minimises to the taskbar
so it does not disturb the measurement. Run progress shows on its taskbar icon,
the measurement time left in its title. The window no longer pops back and
forth on every measurement: it comes back by itself for a question and at the
end of the run.

**Run progress bar and a restart button.** The run tab shows a progress bar,
"step N of M" and the elapsed time. If the applied steps need a restart, a
"Restart now" button appears; before, there was only a line in the log. The
home tab has the same button when Windows is waiting for a restart.

**Accepting disabled maintenance is no longer undone.** If you chose
"accept and hide" for disabled automatic maintenance in the old-tweaks step,
the disks step still turned it back on without asking. Now it leaves it as is
and says how to withdraw the decision, and the system check shows it as your
choice rather than an error.

**The VBS step asks for a restart even when it only changes how the hypervisor
starts.** If the registry was already in place, the pack decided the step had
changed nothing: the card said "not applied", and the wizard did not remind you
of the restart the change needs.

**The real reason when a restore point cannot be created.** With system
protection on but the shadow copy service disabled, the pack used to promise a
restore point and, after the failure, advised turning protection on, which it
already was. Now it names the disabled service right away, with the command
that turns it back on.

**One look for the whole window.** Card checkboxes are large, the step name is
clickable too, and a selected card is highlighted. Scrollbars and "Details"
use the window's colours instead of the standard grey ones, and the log wraps
long lines.

---

## 5.7.8 - 15 November 2026

**A new version is offered to those who choose the window too.** The pack
checked for updates only after the "window or console" question, and when you
chose the window the check never happened: the window kept running the old
version without a word. Now the check runs right after start, before that
question, so a new version is offered whatever you choose. The "Up to date"
line at the bottom of the window was misleading as well: it meant the window
had refreshed the computer info, not that the pack was current. It now says so.

---

## 5.7.7 - 15 November 2026

**The game session now works without core isolation too.** The session
(pausing search and services, game priorities) only turns on for a game started
through the pack's wrapper. On processors where core isolation is not needed
the pack used to not add the wrapper to Steam games, so the chosen session never
turned on. Now right after the game session step the pack offers to add the
wrapper to your Steam games, and the "Steam games" card shows up without
isolation as well. In that case the wrapper leaves the game's cores alone - all
cores and threads, as with a normal start. The system check warns when the
session is chosen but no game has the wrapper.

**Game session questions in the window are Yes and No buttons.** This step
used to show an empty field with an OK button, and it was not clear what to
type there. Now each question has two buttons; "No" is the default answer, as
in the console.

**A clear reboot question in the window.** In the middle of the run the pack
asks for a reboot, and the window used to highlight the "No" button - it read
like advice not to reboot. Now the buttons say "Yes, reboot now" and "No,
later", the first one is highlighted, and a line under the question says what
each answer does: yes - a reboot in 10 seconds and the run continues by itself;
no - the run stops until you reboot. In the console the same line is printed
before the question, and Enter still means "no".

**BETA: a graphics card core on AMD processors.** On AMD the pack does not
pin the graphics card to a core of its own by default: our measurement on
Ryzen saw no difference. Now you can turn it on for your machine by hand - the
step "Graphics card core on AMD", in the window a card marked BETA. You choose
the core (the first game core by default), the pack moves the mouse and
network to other cores, and after a graphics driver update the pinning comes
back by itself. The automatic pass and the Optimize button do not run this
step. It is an experiment: compare with a measurement before and after; revert
is one button and a reboot. There is no such step on Intel or on laptops.

**The pack adds the wrapper to your Steam games itself again.** Right after
core isolation there is a new step, "Steam games: start on the game cores" -
in the window it is a card of its own with Apply and Revert buttons. It adds the
wrapper to the games' launch options, so a game started from Steam the usual
way lands on the game cores by itself. You can pick all games or only some by
number; your own launch options stay in place; a wrapper from an old pack folder
is replaced by the new one instead of a second one being added. Library
programs such as live wallpapers are not part of "all games". Before writing,
the pack asks to close Steam and takes a copy of its settings. Without core
isolation the step changes nothing: the wrapper is not needed then.

**Core isolation no longer moves games to the slow cores silently.** Isolation
only helps games that start through the pack's wrapper; without it a game moves
to the slow cores together with the background and loses frames. The pack used
not to check this: someone had dead wrappers removed from 33 games, turned
isolation on right after, and FPS dropped hard. The pack now reads the games'
Steam launch options itself: the isolation step says before asking that no game
goes through the wrapper and shows the line to add; removing dead wrappers with
isolation on offers to add the wrapper or revert isolation; the system check
shows it as a separate line.

**The lsass priority no longer shows as an empty line.** On new Windows 11 builds
the check printed "lsass" with no value and the verdict "not Idle", although the
priority simply could not be read directly. It is now read another way.

---

## 5.7.6 - 14 November 2026

**The dead Steam wrapper question now reaches those who pick the GUI.** It sat
after the "GUI or console" choice, and with the GUI picked the console closes
before that point, so the question never showed. It is now asked in the console
before that choice, once per launch, and no longer pops up on every GUI card.

---

## 5.7.5 - 14 November 2026

**The check no longer suggests the AMD settings where games do not run on a
Radeon.** On machines with an NVIDIA card and on laptops with integrated Radeon
graphics the system check offered the Radeon settings command, although the
wizard rightly does not offer that step there. It now says "not needed".

---

## 5.7.4 - 14 November 2026

**A dead wrapper in Steam is now visible - and removed with one key.** If a
game's launch options still hold a wrapper from a deleted pack folder, the game
does not start and Windows says "cannot find ...game.cmd". Before, the pack did
not see such a wrapper at all: it misread the path in quotes. The wizard now
shows it at launch and offers to remove it - Enter means no. Only wrappers from
deleted folders are removed, in all Steam profiles; your own launch options
stay, and a copy of the profile file is kept. Steam has to be closed first; the
wizard says so itself.

---

## 5.7.3 - 14 November 2026

**The hint for a dead wrapper in Steam now works.** If a game's launch options
still hold a wrapper from a deleted pack folder, the game does not start at all
and Windows says it cannot find game.cmd. The pack noticed this but suggested a
command that changed nothing. The command now removes the stale wrapper and keeps
your own launch options.

**The lsass priority is visible on new Windows 11 builds too.** There the process
is protected, and the check showed "?" with the verdict "not Idle". The priority
is now read another way, and if it cannot be read at all, the check says so.

**An AMD driver refusal comes with where to set it by hand.** On some Radeon cards
the driver does not allow writing "Wait for Vertical Refresh". Instead of the word
"error" the step now shows the path in AMD Software to set it manually.

**The log shows which process got the priority.** The extra values step used to
print several identical lines without the process name.

---

## 5.7.2 - 14 November 2026

**The background CPU reserve is now reduced on an untouched Windows too.** In
5.7.0 the multimedia priorities step kept the factory value when it was
already written - and on an untouched Windows it almost always is. The step
changed nothing, while "What it costs" promised a smaller reserve. The factory
value is now replaced, and the cost describes what the step actually writes.
A value you set yourself is still left alone. If you already ran this step,
the wizard offers it again.

**"Everything unattended" no longer skips anything silently.** Everything
safe is still done by itself. What needs your decision used to be simply
skipped in that mode, with nobody to offer it: turning VBS off, core isolation,
the game session, the lowest priority for system processes, grouping services
into shared processes, turning off CPU protections and Hyper-V. Each such item
is now asked, with what it does and what it costs; Enter means no.

**A full restore reminds you about Hyper-V.** If the pack turned the Hyper-V
components off, a full restore now says that only the protections step's own
revert turns them back on, and prints the command.

**A game no longer starts through two wrappers at once.** If the pack was
unpacked into a new folder and the game's Steam launch options ended up with two
wrappers - the new one and the old one - the game went through both: two
windows, and the second wrapper assigned cores to a process that had already
exited. The extra wrapper is now skipped, the game starts once, and the window
says which entry to remove from the launch options.

**Core isolation left by a previous install no longer goes unnoticed.** If a
previous pack folder turned isolation on, the isolation step now says so before
asking: skipping the step does not turn isolation off, and games without the
wrapper would keep running on the slow cores. The revert command is shown.

**The extra system values step no longer crashes on a re-run.** If you had
chosen to group services into shared processes, every later run of the step
stopped with an error before doing anything.

**Reverting the protections step turns Hyper-V back on from a new folder too.**
If the pack was unpacked into a new folder, the revert restored the settings but
said it had not turned Hyper-V off, and left it off.

**Fewer false "the XMP memory profile is off".** The check treated the profile
as off whenever the memory speed was not above the rated one - and many boards
report the profile speed as the rated one once the profile is on. With equal
numbers the warning now stays only for standard speeds that also exist without
a profile (such as 3200 or 4800); a speed like 5400 means the profile or an
overclock is working.

**The false "the task points to another pack folder" is gone.** The memory
cleanup and game session tasks now live in a protected system folder, the
check did not know that and showed them as foreign. The fix it suggested
changed nothing.

---

## 5.7.1 - 14 November 2026

**Everything needed is in the archive, no internet required.** The frame-time
meter and the other tools now ship inside the archive, at the versions the pack
checked. Before, the wizard downloaded them from GitHub, and where GitHub does
not open the "Tools" step failed - and without the meter the pack could not
prove anything by measurement.

**Memory has its own tile.** In the GUI the amount of RAM was printed under the
graphics card and read as video memory. It is now a separate "Memory (RAM)"
tile.

**At launch: "1 - GUI, 2 - Console (expert)".** The choice is now a digit; Enter
still opens the console.

---

## 5.7.0 - 14 November 2026

**A window instead of the console, if you like.** At launch CapyBooster asks
how you want to work: in the console as before, or in a window. The window
shows what computer this is, what is already set up and what each step gave by
measurement. Steps are cards there, each can be applied or reverted on its own;
the "Optimize" button runs the recommended set. The console is unchanged: it is
the expert mode and the reference for measurements. Open the window directly
with `START.cmd ui`, the console with `START.cmd console`.

**The window stays out of the measurements.** During every measurement the
window hides and goes to sleep. What it costs on your computer is shown by the
`START.cmd uicost` measurement (about 6-7 minutes). Until that is done, the
launch question says so: "its cost has not been measured yet".

**Turning VBS/HVCI off happens only by your decision.** It trades protection
for speed. Before, "everything unattended" applied it by itself unless it found
a game with an anti-cheat. Now that mode skips the step and prints the command,
and step by step it is turned on only by an explicit "y".

**The background CPU reserve is now actually reduced.** The multimedia
priorities step wrote a value that Windows, per its own documentation, treats as
the factory one, so it changed nothing. It now writes the smallest value Windows
honours. If you once set "zero" from a guide, the step shows that it never
worked and fixes it. If you already ran this step, the wizard offers it again.

**New step: extra system values.** The kernel is not paged out, heavy shader
compilation no longer ends in a graphics driver reset after two seconds, and
Windows stops slowing down programs that crash often. As separate questions, and
step by step only: the lowest priority for background system processes and
grouping services back into shared processes. The latter adds no frames, and
the step says so plainly.

**New step: turning off Defender antivirus.** Only on your answer, even in
"everything unattended". It is turned off so that one command brings it back.
Tamper Protection has to be turned off by hand first - the step shows where.

**New step: turning off protections for frames.** CPU side-channel protections,
system-wide program protections and the virtualization components - each as a
separate question, nothing applied unattended. The step says plainly where
there is a real mechanism for more frames and where there is not, and that
FACEIT and Valorant may refuse to start with protections off.

**After a reboot the mode is not asked again.** If you chose "everything
unattended", the run continues the same way after the reboot, without the menu.

**Game session: background extras paused while a game runs.** A new wizard
step. For games started through the `game.cmd` wrapper you can choose to stop
Windows Search and a short list of background services (printing,
maintenance, diagnostics, update delivery), raise the game's priority on the
graphics card and on the disk, pause Steam together with its built-in browser,
and hold a 0.5 ms timer. When the game closes everything comes back. Each item
is asked separately with what it gives and what it costs; Enter means no. The
automatic run skips the step.

**Steam and services come back even if the game crashed together with the
wrapper.** Services come back on their own as soon as no game is left. Steam
comes back on the next game start, or by hand with the recovery command the
step prints.

**The timer can now be turned on for the length of a game.** Before, the pack
refused a forced timer altogether. There is still no permanent timer program:
the request lives exactly as long as the game. The cost is named in the
question: a reboot is needed, and outside a game any program can change the
timer again.

**A full restore removes the game session choice too.** Otherwise after a
restore the wrapper would keep pausing Steam.

**Pre-game memory cleanup no longer opens a way into the system.** The task
that cleans memory with system rights took part of its code from the pack
folder, which any user of the computer can write to. It now runs a separate
copy from a protected system folder that only administrators can change. If
you already have the task, run the memory cleanup step again and it moves over
by itself.

---

## 5.6.6 - 4 November 2026

**The measurement after the reboot measures the interrupt layout.** Core
isolation is off by default, and then the "Quick measurement after the reboot"
step was skipped entirely, even though the interrupt layout had already taken
effect. Now without isolation the step measures the interrupt layout across all
cores, and if neither was applied it says so.

**The countdown before the reboot is visible.** The lines "Rebooting in 10
seconds" and "The wizard continues on its own after you sign in" never reached
the screen: the console waited ten seconds in silence and restarted the
computer. Now both lines show.

**The anti-cheat note follows the run language.** In an English run, the VBS
step's warning about a game's anti-cheat (Valorant, for example) printed in
Russian. Now it is in English.

---

## 5.6.5 - 3 November 2026

**The CS2 settings step from a pro player's profile is gone.** The pack has not
copied the crosshair since 5.6.3, and another player's sensitivity, viewmodel
and HUD add no frames. The module stays in the pack and you can run it by hand.
The system check still tells you if its settings are in the game.

**The report names settings in plain words.** Instead of parameter names the
report says what each setting does. In the English report some descriptions
were still in Russian; now they are in English.

**The wizard, report and help texts are simpler.** They no longer carry internal
names, development history, comparisons with other programs or data from
particular computers. What each step does has not changed.

**The old tweak leftovers check has a new name.** It looks for what other
optimizers left behind and offers to remove it. The check and the repair work
as before.

**Mistakes in descriptions fixed.** The pack sets Enhanced Sync and Chill on an AMD
graphics card itself, while the description said it leaves them alone. The
quick measurement runs three times for six seconds, not fifteen seconds. The
English description of the multimedia scheduler got its missing item and the
correct stock value.

**No time promises.** The pack no longer says how many minutes a step or a run
takes: there are no such measurements yet.

**Advice when the synthetic measurement does not help.** If such a measurement
cannot tell anything apart on your machine, the wizard suggests measuring FPS in
your own game.

**The archive holds only what the pack needs to run.** Checks that are needed
only when a release is built are no longer in the archive.

**The changelog is rewritten.** Each entry says what changed for you, without
technical detail. The section about versions older than 4.3 is gone.

---

## 5.6.4 - 31 October 2026

**The power scheme installs again.** On Windows 10 the power scheme step failed
with an error on every run, and the pack's scheme never appeared. The wizard will
offer this step again.

**The game is back ahead of background work.** The pack set a scheduler option
it described as "short quanta and an advantage for the game", while in fact it
put the game and background work on equal terms. It now sets the factory value
for desktop Windows, where the game gets three times as much time as background
work. This adds nothing beyond how Windows works out of the box. The wizard will
offer this step again.

**The report tells you when a step did not complete.** A failed step used to show
only in the log, with "System configured" at the top of the report. Now the
failure goes into the report headline along with the error text.

**A failed step no longer counts as done.** Most game and system steps are
optional. When one of them hit an error, the wizard recorded it as completed and
never came back to it, and the report said nothing. The run still carries on, but
the step now shows up in the end-of-run summary and in the report, and the wizard
retries it on the next run.

---

## 5.6.3 - 29 October 2026

**The pro player's crosshair is no longer copied.** CS2 has changed its
crosshair system, and the player crosshairs stored in the pack do not fit it.
Until we update them, the player settings step copies only sensitivity, the
weapon model, the HUD and graphics, and leaves your crosshair alone. If the pack
gave you a player's crosshair before, the wizard will offer that step again;
change the crosshair itself in the game.

**The power scheme no longer saves energy.** On mains power the CPU and the
drives now run at full speed, with no power saving modes. Those who installed
the pack long ago still had power saving settings from old versions in their
scheme, and on one computer that seems to have caused hard freezes under long
full load. The wizard will offer the power step again and fix the old scheme.
On a laptop running on battery nothing changes.

---

## 5.6.2 - 30 September 2026

**The GPU interrupt core search no longer draws conclusions from empty measurements.** For one player, two of twelve measurements were collected, and the module announced that the cores made no difference. Now each measurement is preceded by a check that frames are actually coming through, a failed measurement is retried up to three times, and after three empty iterations in a row the search stops. A verdict is given only when every core has data and at least three quarters of the measurements were collected. Otherwise the module says so, pins nothing and restores the previous settings.

**The reason a measurement failed is now written to the log.** The load reports what it renders on (the GPU or a software renderer), how many frames it produced and whether its window had focus. Why frames were not collected for that player is still unknown: the failure did not reproduce on a live machine. The next such case will show the cause.

---

## 5.6.1 - 30 September 2026

**The system check no longer raises a false alarm about Valorant.** If
virtualization-based security (VBS) was already off before the pack, the check
put up a red "conflict with Valorant" line and advised an undo that does not turn
VBS on. The pack had turned nothing off in that case, it had only pinned what was
already off. Now red is left only for the situation where the pack itself turned
off a running VBS, and everything else is a warning with an accurate hint.

**The VBS step no longer locks VBS off when a game with that kind of anti-cheat is installed.**
There is nothing to turn off and nothing to gain, and a ban on turning VBS back
on could get in the game's way if Windows one day enables it by itself. The step
explains why and writes nothing. It also stopped re-saving settings that are
already correct, the system startup settings included.

**The Windows 11 tweaks skip what does not exist on Windows 10.** The old context
menu and the widgets button exist only in Windows 11. On Windows 10 the pack wrote
them for nothing and reported them as applied. Now it skips them and says so.

**The restore point question is always asked.** If creating one failed, the pack
used to answer "continue" by itself in automatic mode. Now it asks you.

**The memory check is more accurate.** On a laptop it no longer tells you to turn on
the XMP profile in the BIOS, where there is usually no such option. It does warn
about two memory modules of different sizes: then usually only part of the memory
runs in dual-channel mode.

**A typo was fixed** in the hint about the game input service.

---

## 5.6.0 - 29 September 2026

**The pack now sets Radeon settings itself.** Before, the step only described what
to open in the AMD app. Now it turns off Chill, Boost, Enhanced Sync and the
driver's frame limiter, sets vertical sync to "always off" and turns Anti-Lag on.
Before writing it shows a plan and asks, saves the previous values, and undo
restores everything as it was.

The pack never touches the Anti-Lag Next mode, and if you have it selected the
ordinary Anti-Lag is not turned on. The settings apply to the whole graphics card,
not to a single game. Texture filtering quality, surface format and FSR stay
manual: AMD offers no way to write them.

This has not been tried on a real Radeon yet, so the first run is best done in
preview mode: it shows the plan and changes nothing.

**Two experiments: multiplane overlays (MPO) and memory compression.** People
recommend turning both off, but the gain has never been measured, and for the
first even the direction of the effect is disputed. So these are experiments, not
tweaks. The wizard steps only show what is set now and a measurement protocol with
a criterion declared in advance. Changing the setting is a separate command that
the step prints itself.

For memory compression the step first shows how much the compressed store holds
right now. If it is nearly empty, there is nothing to turn off. At 16 GB of memory
and below turning it off is refused - there it only hurts. Undo restores what was
there before you.

**The system check shows other people's settings.** If MPO or memory compression
was turned off by someone else, such as a third-party "optimizer", the check now
says so instead of staying silent.

**The video recording step warns owners of two-chiplet X3D processors.** The AMD
driver picks the chiplet for a game by a signal from Game Bar. Whether turning
recording off affects that signal is not established, so this is a warning, not a
refusal.

**CS2 setting changes are noticed more reliably.** Brightness, contrast, player
contrast boost and damage prediction were never captured before, so changing
them in the game did not show up in the before/after comparison. Fixed, and the
"after" comparison no longer crashes on every run.

**Descriptions are more precise.** What lies behind 8x anti-aliasing in the player
profiles, why the frame cap in a profile and the general advice differ, what
changes in NVIDIA settings after a clean driver install. A misleading sentence in
the AMD description about a "second version" of Anti-Lag is corrected.

---

## 5.5.2 - 22 September 2026

**Turning off virtualization-based security no longer slips past the anti-cheat.**
When the machine has a game whose anti-cheat requires memory integrity to be on
- Valorant today - the pack warned about it before the step. But in the
no-questions mode that warning scrolled away together with the automatic yes,
and people found out only after the reboot, when the game would not start.
Exactly the case the warning was put there for.

The question is now asked even in the no-questions mode: it can still be turned
off, but only by hand and deliberately. The list of such games comes from their
profiles, so a game with the same anti-cheat is picked up on its own, with no
change to the pack. Found in a run someone sent in, where that is what happened.

**Diagnostics archives no longer misreport how the run went.** The no-questions
mode is also chosen from the start menu, not only by a launch switch - and in
that case the archive still said "with questions". From such an archive there
was no way to tell whether the person answered or the answers were given for
them, and for reading someone else's run that is the first thing you need.

---

## 5.5.1 - 8 September 2026

**Diagnostics archives no longer arrive unreadable.** On machines where the
regional format and the language for non-Unicode programs are set differently,
the fresh system check inside the archive turned into a mess of symbols. Found
in an archive someone sent in, where exactly that happened. The pack reads the
answers of system utilities the same way, so on such machines some checks could
quietly answer wrong - fixed together.

**Anonymising no longer eats hardware names.** The account name is replaced
throughout the archive as a whole word. When it matched part of the processor
or graphics card name, the model vanished from the archive and the word "user"
stood in its place - in four places at once, the hardware card and the report
included. That is precisely the diagnostic information the archive is collected
for. Processor and graphics card names are now protected from the replacement;
in paths and in the rest of the text the name is masked as before.

**"Run not finished" no longer alarms for nothing.** The archive is collected by
the wizard's last step, and the wizard marks the run finished only after it.
Because of that, everyone whose run went through without a single error saw a
warning telling them to resume. The pack now tells a run that is in progress
right now from an abandoned one: it says so in the first case, and keeps the
warning in the second.

**Windows Server is no longer named twice.** The version line printed the build
number twice in a row.

---

## 5.5.0 - 6 September 2026

**New step: optimizations for windowed games.** Windows 11 has a stock switch
that speeds up how the picture reaches the screen in games running in a window
or borderless window: the frame gets there without an extra intermediate step.
It shows up as responsiveness to the mouse, not as average FPS, and does not
concern exclusive fullscreen at all.

The step is not there to improve anything: the switch is on out of the box, and
on an untouched machine the step says exactly that and writes nothing. It is
there to notice that the switch was turned OFF. Third-party "optimizers" do
that along with disabling desktop effects; people are not told, and by then the
lost responsiveness can no longer be traced back to someone else's script.

If the switch was off, the step turns it back on and leaves the neighbouring
graphics settings alone: the default graphics card, Auto HDR and the variable
refresh rate optimization stay as they are - those are a matter of the person
and their monitor. Per-game settings are left alone too.

Undo restores exactly what was there before the step, not "on": the person may
have turned the switch off themselves, and it is their choice that has to come
back. The system check now reports this step, and on Windows 10 it plainly says
the setting does not exist there.

---

## 5.4.2 - 6 September 2026

**An English run is now English all the way through.** The restore and
diagnostics scripts printed their questions and key hints in Russian only, even
with English chosen in the wizard: people got Russian text in the middle of an
English run, precisely where an answer was expected. More than a hundred and
fifty strings were moved; verified by running in both languages.

The same applied to the verdict printed after each measurement, the description
of a changed processor topology, and the confirmations in automatic mode - those
stayed Russian too.

Rare error messages in those scripts are still Russian: they are the branches
reached when the restore itself fails, and translating them in haste is more
dangerous than leaving them.

---

## 5.4.1 - 6 September 2026

**The system check no longer calls the pack's own work foreign.** The game
launch wrapper and the resume-after-reboot task were reported as traces of some
other tool, and the check offered to remove them. The cause was in how paths
were compared, not in the traces themselves.

**Undo now works for games in folders with square brackets in the name.**
Before, the undo silently did nothing for them while the log and the counter
reported success.

**Restore stopped wiping other tools' interrupt settings.** The rule by which
the pack recognises its own traces was too broad: the same entries are written
by the inbox drivers of some network and storage controllers. Only what the
pack actually writes now counts as its own.

**A backup is not lost when the pack folder is read-only.** A failed first write
used to abort the whole save, leaving no copy anywhere although the system had
already been changed. The two attempts are now independent. Reading backups also
looks into the previous machine-wide store, not only the current one.

**The wizard no longer stops on locked-down machines.** Where security software
or policy blocks some system features, keeping the machine awake during a run
could abort everything before the first tweak.

**System utility output is read correctly.** On both Russian and non-Russian
systems the text came back garbled, so some checks quietly answered wrong.

---

## 5.4.0 - 6 September 2026

**Restore brings back what was there.** In five modules the restore did not
return the original state: some values were lost, some settings that belonged to
other tools were deleted instead of restored. The success message was printed
either way, so there was no way to notice. A full restore now also removes the
pack's power plan - it used to stay active.

**The multimedia priorities step no longer stops on a value set by another tool.**
If the setting had been changed by another tweaker rather than by the pack, the
step ended with an error before it even said what it would cost.

**The report.** The headline accounts for regressions found. The document
language follows the chosen one instead of always being Russian. The computer
name no longer reaches the report. The reason a step was skipped is stated more
precisely: the report could previously offer a command that was certain to
refuse.

**Launch switches survive a reboot.** A run started in automatic mode used to
stop and ask a question after the reboot. The mode is now kept.

**The update outcome is checked.** The wizard no longer reports a successful
update when nothing was installed, and does not restart for nothing.

**Three new settings, all behind an explicit switch.** Nothing new happens by
default. What each of them changes and what it costs is in the README of the
module concerned and on the module card inside the report.

**The system check gained nine lines.** Among them a warning about the input
service that third-party "optimizers" switch off: the pack does not touch it,
but now shows it and suggests how to bring it back.

---

## 5.3.1 - 6 September 2026

**A full restore now removes the pack's power plan.** The pack looked for its
plan under an old name, so a full restore never found it, and the plan stayed
active after the restore without a single message. It now finds the plan.

**The multimedia priorities step no longer crashes on a value set by another tool.**
If some guide had once put an unusual value into that setting, the step stopped
with an error before it told you what it costs. It now reads the value and
carries on.

**The GPU interrupt core search judges each core by its typical result, not its best one.**
By default each core is measured twice, and the search used to take the better
of the two, so a core with one good and one bad run beat a steady one.

**The check for old tweaks no longer reports unreadable as fine.** Without
administrator rights the check could not read the system startup settings, yet
on any machine it answered that the timers were fine. It now says it could not
read them and that administrator rights are needed.

**The memory cleanup task works again.** When the task started on its own, it
failed straight away. Fixed.

---

## 5.3.0 - 6 September 2026

**Launch switches survive a reboot.** A run started as `-Auto` used to stop
after the reboot on the "step by step or all at once" question: the mode never
reached the second half of the setup. All switches now carry over, including the
language choice and the services preset.

**The wizard no longer reports an update that did not happen.** An update can
fail for several reasons - no access to the source, the source answering with
something else, the archive failing to download. The wizard printed "The pack
has been updated. Restarting the wizard…" regardless, so people got a success
report and the same version after the restart. The outcome is now checked: if
the update did not install, it says so and the run continues on the current
version.

**The "checking the source" line is visible again.** It was added in 5.1.1 so
the window would not look frozen while a network request is in flight - but in
normal mode it was not shown at all.

---

## 5.2.0 - 3 September 2026

**Core isolation works on dual-chiplet X3D CPUs (7950X3D, 9900X3D, 9950X3D).**
The module used to refuse them: Windows reports all cores as identical, so by
its data the chiplets are indistinguishable. Cache size tells them apart, and
the layout now handles that: system and background go to the chiplet without
cache, the game gets the cached chiplet in full, not a single core lost.
Processors with equal cache on both chiplets get no layout: which one is better
for the game has not been measured, and isolation would take half the game's
cores. It has not been tried on a real processor of this kind yet.

**On a dual-chiplet X3D the pack now names the choice between two approaches.**
AMD has its own way to split the chiplets - Windows Game Mode together with the
3D V-Cache service. Our isolation and that do not work together: enabling one
quietly cancels the other. The system check used to demand Game Mode while the
isolation module effectively required it off. The advice now depends on what was
chosen, and Game Mode with isolation applied is called a conflict. The module
README has a table of what does not combine with what.

**The system check tells where a game was told to run apart from where it actually runs.**
It used to read back what it had written, which is intent, not result: Windows
accepts a placement onto a sleeping chiplet and reads it back without a single
error even though no thread runs there. The check now runs a short probe and
looks at which cores it actually landed on. It reports separately when a core
reservation is written but not yet in force, usually until a reboot.

**The pack sees processor parking.** The check warns when the cores handed to
the system and background are asleep - background work will not move there - and
reports when a whole chiplet is asleep.

**The pack names other programs that move the game to other cores.** Any program
can place a game on chosen cores, the pack included: whoever wrote last wins,
and nobody gets notified. The system check prints how many processes have a
placement that is not the pack's, and which ones. The launch wrapper compares
the game's placement with its own every few seconds and logs it when something
overwrites it.

---

## 5.1.1 - 1 September 2026

**The wizard no longer hangs when the update source is unreachable.** If the
network does not let it through, the window could sit motionless without a
single line in the console: the update check runs before the first output. A
timeout was set, but it did not cover everything that happens before the request
itself. The wait now has a hard ceiling: however long the system takes, the
wizard waits no longer than that.

The check also stopped being silent: a line is printed before going online, and
if the source did not answer it says so, together with a hint to run
`START.cmd -NoUpdateCheck` when there is no access at all.

**The update download got timeouts.** There were none at all before: agreeing to
update while the source was unreachable left a process hanging forever. Both the
time to establish a connection and the time for the whole download are now
bounded - a connection can be established and then deliver one byte per minute.

**Undo no longer turns into a new run when Windows asks for administrator rights.**
A double-clicked shortcut never starts with administrator rights, and the
relaunch with rights lost everything passed to it. So someone whose machine got
worse after a run started `UNDO.cmd`, approved the Windows prompt, and got the
wizard applying tweaks again instead of the rollback.

---

## 5.1.0 - 31 August 2026

**The pack's power plan no longer lowers the graphics card's power policy.** The
plan used to be a copy of the stock "Balanced" scheme and inherited its
settings. Two of them belong to the graphics driver and are hidden from Control
Panel, and both were set lower than in "High Performance". In games limited by
the graphics card it could fail to reach full load while still drawing close to
its full power. Games limited by the processor were not affected.

The plan now starts from "High Performance", and both graphics settings are set
explicitly, so they survive a change of base and a stock scheme edited by
third-party "optimizers". The minimum processor state stays at 5% on top of
that: "High Performance" pins it to 100%, which works against boost on Zen 5.
The wizard offers the power plan step again to anyone who has already completed
a run.

**The system check now looks at the graphics card's power policy.** Any plan can
lower it, and Control Panel does not show it. If the policy is below maximum,
the check says so plainly and gives you the command to fix it. On machines
without AMD graphics or switchable graphics the line does not appear.

**On mains power the machine no longer sleeps or blanks the screen during a run.**
These timeouts used to come from the base scheme; they are now set explicitly,
because the machine should not fall asleep in the middle of a run. The screen
will not blank on its own, so lock the machine if you leave it unattended.
Battery settings are untouched.

---

## 5.0.2 - 27 August 2026

**The wizard no longer starts twice at once.** After an update the CS2 settings
question could be asked twice, the report opened in the browser twice, and log
lines came in pairs: two copies of the wizard ran in one window, shared the
keyboard and overwrote each other's progress. A second copy now waits twenty
seconds and, if the first one is still running, says so and exits. A wizard
closed from Task Manager does not block the next launch.

**The summary line no longer contradicts itself.** It printed "steps completed:
23 of 23" and right below "NOT performed (skipped): 2 of 23". Skipped steps no
longer count as completed, and the list of skipped steps now survives closing
the wizard.

**Skip the report and the browser stays shut.** The wizard used to open the
newest report anyway, showing the numbers from last time without today's
changes. Now it opens only a report created in this run.

---

## 5.0.1 - 27 August 2026

**Fixed a stray error after an update.** Right after "the wizard is restarting"
a confusing message about an unknown command could appear. The update itself
went fine: the pack updated, the wizard relaunched, everything worked. Only the
message was wrong, and it showed up at the exact moment everything had gone
right. The launch files are now arranged so this cannot happen again.

---

## 5.0.0 - 27 August 2026

**Why a major number.** The pack is renamed on the inside, not just on the
cover: the main script, the library and the run log all have new names.
Everything that recognises traces of older versions on your machine is left
where it was, and updating loses nothing. This is the first release that changes
file names, so it gets a new number.

**A full undo is now one click away.** UNDO.cmd sits next to START.cmd and
returns the system to the state before the pack was ever run. `START.cmd undo`
does the same, and `START.cmd undo -Preview` shows the plan first without
touching anything. This existed before but lived as a script in a subfolder,
which put it out of reach of exactly the person who needs it: someone whose
machine just got worse and who is not going to go reading documentation at that
moment.

**What else was renamed.** The restore point, the scheduled task and the
measurement window carry the new name too. The old name stays only where the
pack uses it to recognise traces of older versions. Settings you made by hand
under the old name keep working: the pack reads both names.

**Updating from an older version loses nothing.** The old main-script name is
kept as a forwarder, so the "continue after reboot" task registered by the
previous version still finds something to run.

**The GPU interrupt core search no longer runs on laptops.** The measurement
there would be reading the wrong card: the load window does not choose a
graphics card. Windows does, and on a laptop that is usually the integrated one,
while the binding would land on the discrete card. On top of that the search
restarts the display driver for every core it tries, and in a hybrid setup the
card being restarted is not the one driving the picture. The system check now
says so instead of offering to run the search.

**The system check now looks at thread scheduling.** On a processor with two
classes of cores, and on an X3D part with two chiplets, where the threads land
matters more than every tweak in the pack put together. The pack now names the
problem out loud: the cache preference service stopped, Game Mode off on a
dual-chiplet X3D, Intel dynamic tuning stopped. It turns none of them on itself:
it only says what is off and what that costs.

**A contradiction inside the pack's own report is resolved.** The pack said it
does not switch Game Mode on blind, which is true. But a dual-chiplet X3D needs
Game Mode: it is what parks the chiplet without cache. The refusal now carries
that caveat, and on such a machine the check asks you to turn it on yourself.

**A new laptop step explains how power is split between the processor and the graphics card.**
It writes nothing. Three independent controls divide the watts: NVIDIA Dynamic
Boost, the vendor app's performance mode and the Windows power slider. The pack
can reach none of them: they live in the driver and in the laptop's own
controller. The step explains where each one is, so you stop hunting for a
setting the system does not have.

**Three places where the pack was not doing what it was written for.** The
memory hygiene step worked in one folder while reporting another, and did not
recognise its own scheduled task. The full undo looked for the original system
snapshot in the old place, never found it and fell back to an intermediate
backup instead of the original state. All three are fixed.

**The pack can tell a laptop from a desktop.** It could not before, at all. It
tells them apart by chassis type rather than by the presence of a battery: a
desktop on a UPS reports one too.

**A measurement on battery is no longer compared with one on mains.** This is
the important one. On battery the processor holds a different frequency ceiling,
and such a pair is two different machines. The pack used to subtract one from
the other in silence and produce a verdict that meant nothing. Now that pair
comes back as "not comparable", the same way the pack already handled SMT being
toggled between runs. Measurements taken before this version are judged as
before: a missing power mark means "unknown", not "on mains".

**The wizard warns about running on battery** before the run starts, but does
not stop it: people unplug mid-way too.

**The power plan is honest about the battery now.** It always wrote its values
for mains power only, so on battery the scheme changed nothing. Nobody said so,
and people who ran the pack and then unplugged decided the tweaker did not work.
On a laptop this is stated plainly now.

**The system check no longer shows green on battery.** The scheme is active but
inert, and it says exactly that.

**The Adrenalin walkthrough comes back for Core Ultra owners.** Core Ultra
integrated graphics is called "Intel Arc", and the pack mistook it for a
discrete rival card: a Core Ultra laptop with a discrete Radeon was refused the
walkthrough although Radeon is what it plays on. Discrete Arc is now told from
integrated by the series number in the name.

**Sensor services were added to the never-touch list.** They were never in the
presets, but they idle on a desktop, and that is where the habit of switching
them off "as useless" comes from. On a laptop they drive auto-brightness and
auto-rotation.

**Turning off mouse acceleration on a laptop affects the touchpad too.** That is
now written in the step's cost. Windows has one acceleration setting for every
pointing device; it cannot be turned off for the mouse alone.

**Fixed an undo bug that could delete a setting the pack never made.** For games
in folders with square brackets in the path, such as "D:\Games\[RUS] Shooter",
the pack mistook "not found" for "there was nothing before", and the undo
removed a setting that existed before the pack ran.

**The power check can no longer bring the wizard down.** Where Windows will not
let the pack run its helper code (a corporate policy, for example), the
pre-flight check died outright, and on the battery check of all things. Such a
machine now says "could not be determined" and moves on.

**The pre-flight no longer prints a green "on mains" when it could not tell.**
There are three states, not two, and the third one now has its own name.

**The right reason is printed under "cannot be compared".** It used to always
say "this is a difference between two topologies": under a pair that differed by
power source, people read two mutually exclusive reasons in a row.

**Diagnostics no longer pass "not determined" off as "no battery, on mains".**
Whoever reads someone else's archive was reading that as fact.

**The power module no longer leaves one hidden parameter exposed** after an undo
on hybrid processors.

**Description and behaviour now agree.** The power module forbids parking for
both classes of cores, while the description and both cards still promised the
slow class was allowed to park. Fixed.

**CS2 settings from a pro player's profile.** The CS2 step is rewritten and
switched back on. You pick a player from the list (ZywOo, donk, m0NESY, s1mple,
NiKo), and their sensitivity, viewmodel, crosshair, HUD and resolution are
transferred onto your machine. The sensitivity is recalculated for your own
mouse DPI: the same number at a different DPI would move the crosshair at a
different speed, and "settings like ZywOo's" would be a lie. Anything you wrote
in autoexec yourself stays where it is. This moves preferences rather than
optimising anything, and the step says so plainly: a player's profile buys no
frames.

**The CS2 step no longer touches Steam's settings.** That is what got it
switched off: it edited the game's launch options and added its own launcher to
every game start. That launcher existed for core isolation, which the pack has
since turned off by default because it cost frames. Launch options are now only
printed for you to paste yourself.

**Only settings that exist in the current game are written.** That is how it
turned out that CS2 has no weapon bob setting at all, even though "Bob" sits in
the settings tables on every site. It cannot be transferred, and the pack does
not pretend it was. Quality levels come from the game's own presets, so shadows,
textures, shaders, particles, anti-aliasing and Reflex are set by the step
itself. HDR and brightness stay manual.

**New step: Control Flow Guard for a DirectX 12 game.** Windows checks every
indirect call inside a game, and DirectX 12 and graphics drivers make a great
many of them. Turning the check off for one game removes some of the
micro-stutters, though not for everyone, and the step says so plainly. It
appears only when a game with a DirectX 12 mode is found; you can name your own.
The values were checked on a live system, and other protection settings for the
same game survive.

**The report opens last, not before the archive question.** The browser used to
jump in front of the console at the exact moment the pack asked whether to
collect a diagnostics archive. People went off to read the report, and the
question stayed behind in a window they had already forgotten. Questions first
now, browser after.

---

## 4.4.8 - 26 August 2026

**The system check now names your memory speed.** The pack collected the number
and said nothing about it. In a run a player sent in, memory ran at 2666 MHz,
the base speed, with no XMP profile enabled. On a processor with a large cache
that costs more than everything the pack does put together. The check now shows
the speed every time and warns when the profile looks disabled. The pack cannot
change it: that is a BIOS setting, and it says so.

**The note about the two timer settings is more precise.** It ended with
"harmful on Zen 5", which people with older Ryzen processors read as "not about
me". The mechanism applies to current processors in general, and Zen 5 is where
it was confirmed by measurement. The note now says exactly that.

---

## 4.4.7 - 26 August 2026

**The AMD walkthrough no longer shows up for NVIDIA owners.** Every desktop
Ryzen has integrated graphics, which Windows reports as "AMD Radeon(TM)
Graphics". The check looked for the word Radeon in the list and found it on
every Ryzen, including machines that game on a GeForce. In one submitted run a
machine with a GeForce card got twenty lines about Adrenalin. The module now
asks not "is there a Radeon" but "do you game on the Radeon": if a discrete card
from another vendor sits next to it, that is what you play on. A build with only
integrated graphics still counts as gaming on Radeon, where the settings fully
apply.

**The module stops when Adrenalin is not installed.** In the same run it said
"AMD Software was not found on this machine" and then printed every setting you
have no way to change. It now names the reason, says where to get the app and
stops; the list stays in the module README.

---

## 4.4.6 - 26 August 2026

**Key auto-repeat.** The Windows 11 tweaks module gained a keyboard section: the
delay before auto-repeat and its rate. The card says plainly that this has
nothing to do with input latency in games, because a game reads the keyboard
directly while the system auto-repeat exists for typing. The section is here
because the setting is real and people ask for it, not because it produces
frames.

**Two more refusals.** Turning off performance counters: they cost CPU time only
while something polls them, and what polls them is your own monitoring, so the
gain exists exactly while Afterburner is open and is paid for with Afterburner
itself. Turning off the last-access timestamp: on NTFS it has been lazy since
Vista, while search and backup software lean on it.

---

## 4.4.5 - 26 August 2026

**The cost of a step is printed before the question, not after you agree.** The
"what it costs you" block came from the module itself, which meant it arrived
after you had already pressed run. You agreed blind, and the explanation showed
up once the decision was made. A short cost line now comes before the menu. The
detailed block inside the module stays where it was: it prints before anything
is written and before the module's own second question.

**Every module card gained a cost line.** Twenty-four cards, one sentence each.
A release can no longer be built if a new step lacks it: without it the wizard
says nothing, and people agree without knowing the price.

---

## 4.4.4 - 26 August 2026

**The diagnostics archive is anonymised.** A check of a real collected archive
found things that should not have been in it. The computer name sat in ten
places and in the file name itself, so seeing it took no opening at all. The log
held paths with Steam account numbers, which lead straight to a profile. All of
that is masked now, along with the organisation domain name.

**The anonymising tool wrote the account name into the log itself.** It printed
a line naming the account whenever the name matched an ordinary word, and the
log goes into the next archive. It now prints only a count, and old lines of
that kind are scrubbed during collection.

**The archive name no longer carries the computer name.** The file is called
`capybooster-diag-<date>-<time>.zip`, and the timestamp is what tells archives
from different machines apart.

**The capybara is gone from the console.** Drawn in characters it looked worse
than nothing. The mark stays in the HTML report header and on the project page,
where it renders properly.

---

## 4.4.3 - 26 August 2026

**The project has a mark.** A capybara in the HTML report header, on the project
page and in the launcher window. In the report the mark is embedded inside the
file rather than linked: people forward the report, and it has to open without a
network. It still loads zero external resources.

---

## 4.4.2 - 26 August 2026

**Fixed a crash on the first run.** The wizard asks for a language at the very
start, and on the first launch it stopped with an error about an unknown
command. It hit everyone starting the pack for the first time, and only them:
anyone who had already chosen a language never sees the question.

**Release checks now catch this kind of bug.** A release that has it will not
build.

**The project name in the launcher window.** The window title and the banner
still showed the previous technical name. A capybara moved in there too.

**Cleanup of files under previous names moved into the wizard.** It used to live
in the updater, but an update is performed by the version already installed:
going from 4.4.0 to 4.4.1 ran the 4.4.0 updater, which knew nothing about the
cleanup. The wizard now does it on every start.

---

## 4.4.1 - 26 August 2026

**The archive carries the project name.** On the release page it is now
`CapyBooster-latest.zip`, and the folder inside is `CapyBooster-v4.4.1`. The old
archive name stays available for a long time: older copies of the pack ask for
it when they update, and removing it would break updates for exactly the people
who update least often.

**Files under previous names are cleaned up on update.** An update still deletes
nothing on its own, but the three files we renamed are now removed from an
explicit list. Otherwise the folder would hold two similar scripts and you would
not know which one is live.

---

## 4.4.0 - 26 August 2026

**Profiles for popular games.** The pack now has profiles for Counter-Strike 2,
Valorant, Apex Legends and Delta Force. It finds what is installed, reads the
real executable name off disk, and sets high priority only for that name: a
setting written under a guessed name would look applied and do nothing. The
report gained a section for the games it found: what to change inside the game,
what to close before playing, which launch options are useless.

**A warning about the anti-cheat conflict.** Vanguard's on-demand mode needs
memory integrity. If Valorant is installed, the VBS/HVCI step says so before you
turn it off, and the system check reports the conflict if you already did.
Before this, people found out after a reboot, from a game that would not start.

**A background recording module.** It turns off Xbox Game Bar recording
completely. This is the only step in the pack that asks even in no-questions
mode, because many people keep instant replay on purpose, and switching it off
silently takes away something they use. NVIDIA, AMD and Intel keep replay in
their own apps, so the pack shows those along with the path to the setting
instead of changing them.

**A walkthrough for AMD graphics.** Radeon owners got nothing from the pack on
the graphics side, because the graphics step worked only with NVIDIA. A new step
walks through the Adrenalin settings for competitive play. It writes nothing: at
the time the pack had no way to change Radeon settings.

**Two checks before a run.** A pending reboot means system servicing has not
finished, so the measurement will land on "indistinguishable" because of the
installer working in the background. Central management means group policy will
overwrite some values after us. Both checks warn you and name the affected
modules; neither blocks the run.

**Names changed to CapyBooster.** Scheduled tasks, the data folder and the power
plan now carry the CapyBooster name. The pack still recognises the old names, so
skipping this release changes nothing for you. Moving old files is a separate
confirmed step that appears only if you have something to move: files are copied
and checked first, and the old copy is removed after the check passes.

**The stale-path check does its job now.** It was written in the previous
release but, through an oversight, executed only when the backup migration
failed, which is to say almost never. It runs on every start.

**The task repair command is correct now.** Every orphaned task got the same
command, so the memory-cleanup task came with advice to run an unrelated script
that does not touch it.

**The change list shows up before an update again.** The updater could not fetch
it, so people saw "an update is available" and not one line about what was in
it.

**The refusal list grew.** The "what the pack deliberately does not do" section
now also covers removing built-in apps, irreversible cleanup of Windows update
leftovers, bulk permission changes, turning off shadow copies, network tweaks
such as Nagle, visual effects, forcing hardware GPU scheduling on, and disabling
fullscreen optimizations.

---

## 4.3.0 - 26 August 2026

**The pack is called CapyBooster and moved to GitHub.** The update address
changed itself and needed nothing from you. The old address keeps serving this
version, so updating later still lands you in the right place.

**A public face.** README and FAQ in two languages, contribution rules, a
security policy, an MIT license, and a Results category in Discussions for other
people's measurements.

**Two more services on the never-touch list.** The shadow copy services joined
it: the restore point the pack creates before a run depends on them.

**Version numbers removed from names.** The power plan, the memory-cleanup task
description and the header in the CS2 config no longer carry a version number,
which went stale at the first update. The current number is printed in the
banner and in the report.
