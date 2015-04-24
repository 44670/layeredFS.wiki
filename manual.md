

# Introduction

layeredFS is a translate solution of NTR CFW, which allows you make translations on genuine game cards.This tool allows you generate layeredFS translation data.

layeredFS supports NTR 1.0/NTR 2.0 and any version in future.


# Principles

layeredFS works as a in-game-plugin, it will redirect the access of romfs files to SD card, when the application are accessing a romfs file, it will check if there is file in same name on SD card. If the file on SD card exists, the access of the romfs file will be redirected on it. 

# How to build translation data

Requirements:

devkitARM: http://devkitpro.org/

python 2.7: https://www.python.org/

 1. Copy decrypted exefs.bin to workdir.
 2. Run build_layeredfs.bat, when it prompts 'Enter the folder of the layeredFS file:', enter the path that the translation file will be placed on SD card, ie. 'layered'. (using a game-unique name is recommend)
 3. Copy to workdir\
layeredfs.plg to SDCard, the path is plugin\GAMEID\layeredfs.plg .
 4. Prepare translation data. Copy the files which are different from original version to the folder you entered in Step 2 on SD card. (Copying unchanged files is not essential.)
 5. The screen will flashes green when the genuine card runs, the layeredfs plugin will be loaded and start redirecting file accesses.

 
 