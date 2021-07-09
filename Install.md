Install from source process:
# install mingw
http://mingw-w64.org/doku.php/download
it will install minimal arch to your windows pc
# open mingw64
# type this:
* `pacman -Suy`
* `pacman -S mingw-w64-x86_64-python3-pip mingw-w64-x86_64-gtk3 mingw-w64-x86_64-python3-gobject mingw-w64-x86_64-sqlite mingw-w64-x86_64-python-dateutil mingw-w64-x86_64-python-cx-freeze mingw-w64-x86_64-python-setuptools mingw-w64-x86_64-harfbuzz`
# copy all files to ~/username/patent/* and type this (it will create exe prom .py file with all deps):
* `cd ~/patent/ && rm -rf build/ && python3.exe setup.py build && cp -r insert_me/* build/exe.mingw-3.8/`
### this command will create files in C:\msys64\home\username\patent\build\exe.mingw-3.8 , it's ready to use .exe
# use this to create install pkg:
* install nsis
https://nsis.sourceforge.io/Download
* install plugin to config access permissions
https://nsis.sourceforge.io/AccessControl_plug-in
# install gui for create nsis script
https://nsis.sourceforge.io/Venis_IX
##  open Venis, chose install directory, name and other stuff
## open script from last step to edit it
## edit some lines like this:
`	CreateShortCut "$DESKTOP\PatentHelper.lnk" "$INSTDIR\PatentHelper.exe"`
	`SetOutPath "C:\ProgramData\PatentHelper"`
	`File "..\..\..\msys64\home\a.golubev\patent\build\exe.mingw-3.8\database.db"`
	`File "..\..\..\msys64\home\a.golubev\patent\build\exe.mingw-3.8\LastMail.txt"`
	`File "..\..\..\msys64\home\a.golubev\patent\build\exe.mingw-3.8\settings.ini"`
	`AccessControl::GrantOnFile "C:\ProgramData\PatentHelper\database.db" "(S-1-5-32-545)" "GenericRead + GenericWrite"`
	`AccessControl::GrantOnFile "C:\ProgramData\PatentHelper\LastMail.txt" "(S-1-5-32-545)" "GenericRead + GenericWrite"`
	`AccessControl::GrantOnFile "C:\ProgramData\PatentHelper\settings.ini" "(S-1-5-32-545)" "GenericRead + GenericWrite"`
***

## open nsis, chose ready script and make install.exe