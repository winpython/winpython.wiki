## Key features

WinPython is a portable distribution of Python. In other words, even if it provides a working Python environment, WinPython does **not** install Python on your machine.

## Installing / Removing Packages
Launch "WinPython Command Prompt" and use the standard PIP Python package manager

One (optional) Exception is PIP Package itself:
- to update PIP package itself and keep WinPython as a movable directory:
   - launch Winpython provided "scripts\upgrade_pip.bat"
   - or, after PIP upgrade, launch "scripts\make_winpython_movable.bat"
- if you do a standard PIP upgrade (or launch "scripts\make_winpython_fix.bat"), all is good as long as you don't move the WinPython directory.

## WPPM command line utility

WPPM (WinPython Package Manager) gives a few optionnal features:
- navigating over the installed packages hierarchy
- registering or unregistering WinPython in the user's environnement

WPPM has a limited GUI frontend [WinPython Control Panel](https://github.com/winpython/winpython/wiki/Winpython-Control-Panel).


***
Old wiki page: http://sourceforge.net/p/winpython/wiki/WPPM/