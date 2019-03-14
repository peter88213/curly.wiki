1. Install the package and run OpenOffice.
2. Edit OOTyW macros using OpenOffice's built-in macro editor.
3. Close macro editor and test the modified macros.
4. Export OOTyW library as _BASIC library_ to `[your local Git folder]\OOTyW\oxt\OOTyW` folder.
5. Compile extensions using `[your local Git folder]\OOTyW\oxt\OOTyW.odt`. Modify user interface, if needed. Make sure, the correct release number is set. Compile for OpenOffice v3.x as well as for OpenOffice v4.x. 
6. Edit installation files `tools\Install.bat` and `tools\Uninstall.bat` (at least make changelog entry and modify release number).
7. Edit build script `tools\cs.bat` (modify release number in line 10).
8. Execute `tools\cs.bat`. This script creates a folder `[your local Git folder]\OOTyW\build\OOTyW_v[release number]` and puts all needed files into it.
9. Install the modified package and run OpenOffice for macro tests. I recommend separate virtual machines (e.g. VirtualBox) for OpenOffice 3.x and OpenOffice 4.x. installations. 
10. Zip `[your local Git folder]\OOTyW\build\OOTyW_v[release number]` to `OOTyW_v[release number].zip`.