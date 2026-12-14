<p align="center"><img src="icon.png" width="96" alt="OxideCut"></p>

<p align="center"><b>English</b> · <a href="README.ar.md">العربية</a></p>

# OxideCut

Free laser design and control program for GRBL machines, for Windows. English and Arabic (right-to-left) interface.

**Download:** go to [Releases](../../releases/latest) and get `OxideCut-Setup-<version>.exe`. It installs for your user only and needs no administrator rights.

OxideCut is **free to use, but not open source**: the source code is not published and the program may not be modified or redistributed (see [LICENSE.txt](LICENSE.txt)).

## What it does

- Draw shapes, text (Arabic included), QR codes and barcodes, or import SVG, DXF and pictures.
- Boolean operations, offset, fillet, arrays, text on a path, auto-nesting, cut tabs, guides and rulers.
- Layers with speed, power, passes, kerf, lead-in, fill and image modes.
- Toolpath preview with time estimate, framing, and G-code export for GRBL.
- Connect to a real machine over USB or the network, or try everything on the simulator.
- Tools of your kind of machine (diode, CO2), live speed and power control, a library of known machines, start, pause and stop icons in the top bar.
- Export the layout as SVG or DXF.
- Updates from inside the program (Help > Check for updates). Only files signed by the author are installed.

## Screenshots

Draw the design, see the laser path and the time it will take, and try the job on the simulator before it touches your material.

<p align="center"><img src="docs/images/01-main.png" alt="OxideCut main window: a design with cut and engrave layers" width="860"></p>

**Preview.** The toolpath and the estimated time, with a playback of the job: the dot is the laser head.

<p align="center"><img src="docs/images/02-preview.png" alt="Toolpath preview with the simulation playing" width="860"></p>

**OxideCut Simulator.** A pretend laser (diode and CO2) in its own window: the head moves, the material burns, and you can cause alarms and errors on purpose to see how the program reacts. It is optional in the installer.

<p align="center"><img src="docs/images/03-simulator.png" alt="OxideCut Simulator while a job runs" width="780"></p>

**Device library.** Pick your machine from a list of known ones (work areas taken from the makers' own pages), search it, or add your own with its kind and size.

<p align="center"><img src="docs/images/04-device-library.png" alt="Device library with a machine selected" width="860"></p>

**When a machine is connected.** The program reads its settings, tells you if it knows the machine, and the top bar has start, pause, resume and stop beside home, frame and set zero.

<p align="center"><img src="docs/images/06-connected.png" alt="Connected machine with the notice Is this your machine" width="860"></p>

**Machine tools.** The tools of the kind of machine you have: live speed and power control while a job runs, the Z axis and focus height (CO2), a faint frame beam (diode).

<p align="center"><img src="docs/images/05-machine-tools.png" alt="Machine tools window" width="360"></p>

**Arabic, right to left.** The whole interface is mirrored, with Arabic text in the design.

<p align="center"><img src="docs/images/07-arabic.png" alt="OxideCut in Arabic" width="860"></p>

_The screenshots show a demo design and the built-in simulator._

## Help me test it

OxideCut is new, and the best way to make it better is real use. Please try it and tell me **everything** that goes wrong or feels awkward: crashes, wrong results, confusing screens, missing features, bad Arabic text or layout, anything.

1. Open an [issue](../../issues/new/choose) (a GitHub account is free).
2. In the program, open **Help > About** and press **Copy diagnostic info**, then paste it into the issue. It holds the version, Windows version and the machine state, and hides your user name. It never contains your projects.
3. Say what you did, what you expected and what happened. A screenshot helps. A small project file that shows the problem helps even more (remove anything private first).

Good to know:
- Try new jobs on scrap material first, and stay next to the machine.
- Tests so far were in simulation and on a virtual machine, so reports from **real GRBL machines** (model, firmware version, what worked, what did not) are especially valuable.
- Ideas are welcome too: use the issue type "Idea".

## Safety

A laser can burn, blind and start fires. Wear eye protection, ventilate, never leave a running job unattended, and check the toolpath, speed and power before every job. OxideCut was tested in simulation and with a virtual machine; behaviour on your hardware may differ. See the license for the full terms.

## Install from PowerShell (optional)

Downloads the latest installer and installs it silently for your user (no administrator rights):

```powershell
$r = Invoke-RestMethod "https://api.github.com/repos/abduhalmawla-tech/OxideCut/releases/latest"
$a = $r.assets | Where-Object name -like "OxideCut-Setup-*.exe" | Select-Object -First 1
$f = Join-Path $env:TEMP $a.name
Invoke-WebRequest $a.browser_download_url -OutFile $f
& $f /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

To install into a folder of your choice and in the language of your choice, add these after `/NORESTART`:

```powershell
/DIR="D:\OxideCut" /LANG=english
```

(`/LANG=english` or `/LANG=arabic` sets the language of the installer.)

To remove it silently (use your install folder if you chose another one):

```powershell
& "$env:LOCALAPPDATA\Programs\OxideCut\uninstall.exe" --uninstall /VERYSILENT
```

Your settings in `%APPDATA%\OxideCut` are kept.

## Windows warning

The installer is not signed with a paid code-signing certificate, so Windows SmartScreen may say "unknown publisher". Choose **More info > Run anyway** if you downloaded it from this page.

## Bugs and ideas

Use [Issues](../../issues). Please do not post private project files.
