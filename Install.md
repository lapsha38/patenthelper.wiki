# Install from source process:
1. install mingw
http://mingw-w64.org/doku.php/download
it will install minimal arch to your windows pc
2. open mingw64 and type this:  
`pacman -Suy`  
`pacman -S mingw-w64-x86_64-python3-pip mingw-w64-x86_64-gtk3 mingw-w64-x86_64-python3-gobject mingw-w64-x86_64-sqlite mingw-w64-x86_64-python-dateutil mingw-w64-x86_64-python-cx-freeze mingw-w64-x86_64-python-setuptools mingw-w64-x86_64-harfbuzz`  
3. copy all files to `~/username/patent/*` and type this (it will create exe prom .py file with all deps):  
  
`cd ~/patent/ && rm -rf build/ && python3.exe setup.py build && cp -r insert_me/* build/exe.mingw-3.8/`  
  
this command will create files in `C:\msys64\home\username\patent\build\exe.mingw-3.8` , it's ready to use .exe
## use this to create install pkg
5. install nsis
https://nsis.sourceforge.io/Download
6. install plugin to config access permissions
https://nsis.sourceforge.io/AccessControl_plug-in
7. install gui for create nsis script
https://nsis.sourceforge.io/Venis_IX
8. open Venis, chose install directory, name and other stuff
9. open script from last step to edit it
10. edit some lines like this:  
`CreateShortCut "$DESKTOP\PatentHelper.lnk" "$INSTDIR\PatentHelper.exe"`  
`SetOutPath "C:\ProgramData\PatentHelper"`  
`File "..\..\..\msys64\home\a.golubev\patent\build\exe.mingw-3.8\database.db"`  
`File "..\..\..\msys64\home\a.golubev\patent\build\exe.mingw-3.8\LastMail.txt"`  
`File "..\..\..\msys64\home\a.golubev\patent\build\exe.mingw-3.8\settings.ini"`  
11. open nsis, chose ready script and make install.exe