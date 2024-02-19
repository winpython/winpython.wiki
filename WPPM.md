## WPPM command line utility

WPPM (WinPython Package Manager) gives a few services to handle your WinPython Distribution:
- type WPPM alone to display integrated help
- navigating over the installed packages hierarchy
  - WPPM -ls : shows all packages , version and package summary
  - WPPM -p TOTO: shows package TOTO's main dependancies
  - WPPM -r TOTO: shows packages depending on TOTO package
- registering or unregistering WinPython in the user's environnement:
  - WPPM --register
  - WPPM --unregister

## Installing / Removing Packages
Launch "WinPython Command Prompt" and use the standard PIP Python package manager

One (optional) Exception is PIP Package itself:
- to update PIP package itself and keep WinPython as a movable directory:
   - launch Winpython provided "scripts\upgrade_pip.bat"
   - or, after PIP upgrade, launch "scripts\make_winpython_movable.bat"
- if you do a standard PIP upgrade (or launch "scripts\make_winpython_fix.bat"), all is good as long as you don't move the WinPython directory.



***
Old wiki page: http://sourceforge.net/p/winpython/wiki/WPPM/