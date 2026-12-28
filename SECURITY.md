# Security Policy

[Русский ниже](#по-русски)

## What this project does to the system

CapyBooster is a set of PowerShell scripts that change Windows settings: the
registry, the power plan, scheduled tasks, device interrupt policy. It runs with
administrator rights. It installs no service, and no driver of its own. If you
turn on the icon next to the clock or the check at sign-in, one shortcut in your startup
folder starts them. They run without administrator rights and do not change Windows
settings. The icon has two buttons that act only when you press them: one closes the
programs ticked in its list, the other starts the memory cleanup if you turned it on.

The pack can start the NVIDIA installer that you downloaded. It checks the NVIDIA
signature first and starts a copy of the file from a folder where only an administrator
can write. It does not change the files in the package.

It can leave up to four scheduled tasks. One runs at every sign-in as SYSTEM,
without a window: it checks the interrupt layout, puts it back if a driver update
reset it, and exits. One continues an interrupted run after a restart, and the pack
then removes it. Two have no schedule: one frees memory when you start it yourself
and exists only if the cleanup is on, the other runs game mode when you
start a game through the pack. Except for the one-time task, their scripts are in
`%ProgramFiles%\CapyBooster`, where only an administrator can change them.

If you install the pack into Windows, the program is in
`%ProgramFiles%\CapyBooster\app`. Only an administrator can change it, but other
users of the PC can read it, including the reports in it. If you uninstall it and
keep the settings, the copies for going back stay in
`%ProgramData%\CapyBooster\kept`.

Since 6.2.0 only an administrator can change the copies for going back in
`%ProgramData%\CapyBooster`. After an update this applies once the new version has been
opened. Steam and the report open with normal rights, without the administrator rights of
the pack.

Modules save the old values before they write, and every module that changes
settings has its own undo step. The one exception is the NVIDIA profile for CS2 if
version 6.0.0 or older switched it on: those versions kept no copy, and undo returns it
to the factory settings. The pack
creates a system restore point before a run. If Windows cannot create one, the run
starts only with your consent.

## Programs by other authors in the archive

The archive holds three programs that we did not write: PresentMon 2.5.1 by Intel,
GoInterruptPolicy 1.9.0 by spddl and NVIDIA Profile Inspector 3.0.2.1 by Orbmu2k.
They are in the `tools` folder, unchanged. When we build a release, a check compares
each of them with a stored SHA-256. The [README](README.md#what-is-inside) lists the
sums and shows how to compare them with the authors' releases.

PresentMon is signed by Intel. The other two and the archive itself carry no
publisher signature that Windows recognises.

## How updates are checked

Every release since 6.0.0 has a signed list of its files. The updater trusts only
this list: it checks the signature with the public key that is already in the pack,
then the version, the size and the SHA-256 of the archive. An archive that is
swapped, damaged, unsigned or older than yours is not installed. The updater
downloads and unpacks it in a folder where only an administrator can write.

There are three limits:

* The updater in 5.8.0 checks no signature, so the step from 5.8.0 to 6.0.0 is not
  protected this way. You can download the archive yourself and [compare the
  SHA-256](README.md#verify-your-download).
* If you update the installed copy from a folder where you unpacked a newer archive,
  the pack checks no signature. Compare the SHA-256 of that archive first.
* The signature does not cover your first download: there is no pack on your PC yet
  that could check it.

## What goes over the network

Two things only, and you can see both in the code:

* the update check: it downloads `version.json` and the changelog from this
  repository and, if you agree, the signed list and the archive. `START.cmd
  -NoUpdateCheck` turns it off. The icon next to the clock makes the same check only if
  you turned it on in its menu;
* a missing program: if one of the three is not in `tools`, the pack downloads the
  same version from the author's GitHub release and deletes the file if the SHA-256
  does not match.

There is no telemetry. The diagnostics archive is created on your PC, and only you
send it, by hand. The script removes the account name, the computer name, Steam
account numbers and the organisation domain name from it. Paths stay readable:
`C:\Users\user\...` can still be followed, but it no longer says who you are. If the
account or computer name is shorter than three letters or is a common word such as
`admin`, the script hides the account name only in paths, leaves the computer name
and warns about it.

## How to report a security problem

If you found something that lets someone gain privileges, run someone else's code or
damage the system in a way the pack does not describe, **do not open a public
issue**. Write through
[Security Advisories](https://github.com/kur7ma/CapyBooster/security/advisories/new).

Ordinary bugs are not covered by this: they belong in an issue, where everyone can
see them.

## What is not a vulnerability

* The pack changes Windows settings. That is its purpose. The window shows what each
  setting costs, and the report describes the changes.
* Five settings weaken Windows protection on purpose: the protection of DirectX 12
  games, kernel protection (VBS), CPU protections, program protections and Defender.
  The window marks them as risky and shows the cost next to each. All of them are
  off until you tick them.
* The scripts need administrator rights. Without them they cannot do what they are
  written for.

---

## По-русски

### Что этот проект делает с системой

CapyBooster — набор скриптов PowerShell, которые меняют настройки Windows: реестр,
схему электропитания, задачи планировщика, политику прерываний устройств. Он
запускается с правами администратора. Ни службы, ни своего драйвера он не ставит. Если вы
включили значок у часов или проверку при входе, их запускает один ярлык в вашей
автозагрузке. Они работают без прав администратора и настройки Windows не меняют. У
значка две кнопки, и действуют они, только когда вы их нажали: одна закрывает программы,
отмеченные в её списке, другая запускает очистку памяти, если вы её включили.

Пак может запустить установщик NVIDIA, который вы скачали. Сначала он проверяет подпись
NVIDIA, а запускает копию файла из папки, куда может писать только администратор. Файлы
пакета он не меняет.

После него могут остаться до четырёх задач планировщика. Одна запускается при каждом
входе в систему от имени SYSTEM, без окна: проверяет раскладку прерываний,
возвращает её, если обновление драйвера её сбросило, и завершается. Одна,
одноразовая, продолжает прерванную настройку после перезагрузки, потом пак её
убирает. У двух нет расписания: одна освобождает память, когда вы запускаете её
сами, и есть, только если очистка включена, вторая ведёт игровой режим,
когда вы запускаете игру через пак. Скрипты всех, кроме одноразовой, лежат в
`%ProgramFiles%\CapyBooster`, менять их там может только администратор.

Если вы установили пак в Windows, программа лежит в
`%ProgramFiles%\CapyBooster\app`. Менять её может только администратор, а читать,
вместе с отчётами, могут и другие пользователи ПК. Если удалить программу и оставить
настройки, копии для возврата останутся в `%ProgramData%\CapyBooster\kept`.

С версии 6.2.0 копии для возврата в `%ProgramData%\CapyBooster` может менять только
администратор. После обновления это действует, когда новая версия хотя бы раз открылась.
Steam и отчёт открываются с обычными правами, без прав администратора, с которыми
работает пак.

Модули сохраняют старые значения до записи, и у каждого модуля, который меняет
настройки, есть свой шаг отката. Исключение одно, профиль NVIDIA для CS2, если его
включала версия 6.0.0 или более ранняя: копии те версии не хранили, и откат возвращает
его к заводским настройкам. Перед началом пак создаёт
точку восстановления системы. Если Windows не может её создать, настройка начнётся
только с вашего согласия.

### Программы других авторов в архиве

В архиве лежат три программы, которые написали не мы: PresentMon 2.5.1 от Intel,
GoInterruptPolicy 1.9.0 от spddl и NVIDIA Profile Inspector 3.0.2.1 от Orbmu2k. Они
в папке `tools`, без изменений. При сборке релиза проверка сравнивает каждую с
записанным SHA-256. В [README](README.ru.md#что-внутри) есть суммы и написано, как
сравнить их с релизами авторов.

PresentMon подписан Intel. У двух других и у самого архива нет подписи издателя,
которую узнаёт Windows.

### Как проверяются обновления

У каждого релиза, начиная с 6.0.0, есть подписанный список файлов. Программа
обновления верит только ему: сверяет подпись открытым ключом, который уже лежит в
паке, потом версию, размер и SHA-256 архива. Подменённый, повреждённый,
неподписанный или более старый архив она не поставит. Скачивает и распаковывает она
в папку, куда может писать только администратор.

Есть три ограничения:

* Программа обновления в 5.8.0 подпись не проверяет, поэтому шаг с 5.8.0 на 6.0.0
  так не защищён. Вы можете скачать архив сами и [сверить
  SHA-256](README.ru.md#проверка-архива).
* Если вы обновляете установленную копию из папки, куда распаковали более новый
  архив, подпись пак не проверяет. Сначала сверьте SHA-256 этого архива.
* Первое скачивание подпись не защищает: на ПК ещё нет пака, который мог бы её
  проверить.

### Что уходит в сеть

Только две вещи, и обе видны в коде:

* проверка обновлений: она скачивает `version.json` и журнал изменений из этого
  репозитория, а если вы согласны, то и подписанный список с архивом. `START.cmd
  -NoUpdateCheck` её выключает. Значок у часов делает ту же проверку, только если вы
  включили её в его меню;
* недостающая программа: если одной из трёх нет в `tools`, пак скачивает ту же
  версию из релиза автора на GitHub и удаляет файл, если SHA-256 не сошёлся.

Телеметрии нет. Архив диагностики создаётся на вашем ПК, и отправляете его только
вы, вручную. Скрипт убирает из него имя учётной записи, имя компьютера, номера
аккаунтов Steam и название домена организации. Пути остаются читаемыми:
`C:\Users\user\...` разбирать можно, а кто это, уже нет. Если имя учётной записи или
компьютера короче трёх букв или совпадает с обычным словом вроде `admin`, скрипт
скрывает имя учётной записи только в путях, имя компьютера оставляет и предупреждает
об этом.

### Как сообщить о проблеме безопасности

Если вы нашли что-то, что позволяет повысить привилегии, выполнить чужой код или
испортить систему способом, который пак не описывает, **не открывайте публичный
issue**. Напишите через
[Security Advisories](https://github.com/kur7ma/CapyBooster/security/advisories/new).

На обычные баги это не распространяется: их лучше в issue, там их видят все.

### Что не считается уязвимостью

* Пак меняет настройки Windows, в этом его назначение. Окно показывает цену каждой
  настройки, а отчёт описывает изменения.
* Пять настроек намеренно ослабляют защиту Windows: защита игр на DirectX 12, защита
  ядра (VBS), защиты процессора, защиты программ и Defender. Окно помечает их как
  рискованные и показывает цену рядом с каждой. Все они выключены, пока вы сами их
  не отметите.
* Скрипты требуют прав администратора. Без них они не могут сделать то, ради чего
  написаны.
