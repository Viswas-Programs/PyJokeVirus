# PyJokeVirus
## WARNING: DO NOT RUN THIS DIRECTLY IN YOUR MACHINE! USE A VM AND TAKE PRECAUTION!

This was created by me just to demonstrate the dangers of downloading external launchers from sketchy websites.

This repo contains 2 samples - a fake minecraft launcher called "Magma Client" and a fake roblox client called "FastBlazer Roblox Client" 


* Magma Client
This is a fake minecraft launcher that I created to demonstrate how the new fake "FPS Optimized" or "Useful" mod-loaded Launchers have been infecting users with malware on their system. 

Although there contains no playable version of a game and is just a soft payload, this demonstrates the real danger

This is split into 2 programs, one bundles the other. 
- The main code which runs first after being executed from the website is the Installer, which does a fake install for a few seconds and throws a fake error about a DLL dependency
- From the first part, when the fake error pops up, the payload program is started. This program then places itself in the startup and runs, while trying to phone home a server with data of the user (IP, Documents) as well as encrypting them with Base64

- Actions that this program does
    * Spawns new processes and replicates itself into a direcotry in the TMEP Folder
    * Encryptes files in the User Documents and Downloads with Base64
    * Places itself in the Registry Key of HKLM/Software/Microsoft/Windows NT/CurrentVersion/Winlogon/userinit.exe to run at startup automatically (Although not slick due to it requiring UAC everytime it starts up)

* FastBlazer Roblox Client
This is a fake roblox launcher that I created, just like the above Magma Client reasoning, but here the amount of people getting affected are more, because of the combination of the Free Robux Scams and a lot more. 

Just like above, this one doesn't contain any playable version of any game, and only runs a soft payload.
- The program is made such that, the main login screen is an IMAGE of a typical roblox login screen, with the use of tkinterweb to superimpose an almost accurate size of the Login and Password textbox and the buttons, which when clicked, activates the payloads-
    * Phones home a server with data of the user (IP, Documents, Roblox Login Data that was entered in the text field)
    * Encrypts files in the User Documents and Downloads with Base64
    * Places itself in the Registry Key of HKLM/SOftware/Microsoft/Windows NT/CurrentVersion/Winlogon/userinit.exe, to run at startup automatically (Same caveat as above)
    * Kills the current running instance of windows by killing wininit.exe

Originally, both programs were developed as part of a seminar in my school, created by me, to show it as a practical viewing for the younger classes.
But, I think I could further expand on this and make even more functions and features. 