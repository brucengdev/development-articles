---
title: "Install Visual Basic 6 in Windows 7"
date: "2016-09-07"
original: "http://localhost/dev/?p=323"
categories: ["Problems", "Tips and tricks"]
tags: ["Visual Basic"]
---

Follow the StackOverflow answer here: <http://stackoverflow.com/a/10501908/5539403>
The steps are copied here in case link is dead

- Before proceeding with the installation process below, create a zero-byte file in `C:\Windows`called `MSJAVA.DLL`. The setup process will look for this file, and if it doesn't find it, will force an installation of old, old Java, and require a reboot. By creating the zero-byte file, the installation of moldy Java is bypassed, and no reboot will be required.
- [Turn off UAC](http://windows.microsoft.com/en-gb/windows/turn-user-account-control-on-off#1TC=windows-7).
- Insert Visual Studio 6 CD.
- Exit from the Autorun setup.
- Browse to the root folder of the VS6 CD.
- Right-click `SETUP.EXE`, select `Run As Administrator`.
- On this and other Program Compatibility Assistant warnings, click Run Program.
- Click Next.
- Click "I accept agreement", then Next.
- Enter name and company information, click Next.
- Select Custom Setup, click Next.
- Click Continue, then Ok.
- Setup will "think to itself" for about 2 minutes. Processing can be verified by starting Task Manager, and checking the CPU usage of ACMSETUP.EXE.
- On the options list, select the following:
  - Microsoft Visual Basic 6.0
  - ActiveX
  - Data Access
  - Graphics
  - All other options should be unchecked.
- Click Continue, setup will continue.
- Finally, a successful completion dialog will appear, at which click Ok. At this point, Visual Basic 6 is installed.
- If you do not have the MSDN CD, clear the checkbox on the next dialog, and click next. You'll be warned of the lack of MSDN, but just click Yes to accept.
- Click Next to skip the installation of Installshield. This is a really old version you don't want anyway.
- Click Next again to skip the installation of BackOffice, VSS, and SNA Server. Not needed!
- On the next dialog, clear the checkbox for "Register Now", and click Finish.
- The wizard will exit, and you're done. You can find VB6 under Start, All Programs, Microsoft Visual Studio 6. Enjoy!
- [Turn On UAC](http://windows.microsoft.com/en-gb/windows/turn-user-account-control-on-off#1TC=windows-7) again

---

- You might notice after successfully installing VB6 on Windows 7 that working in the IDE is a bit, well, sluggish. For example, resizing objects on a form is a real pain.
- After installing VB6, you'll want to change the compatibility settings for the IDE executable.
- Using Windows Explorer, browse the location where you installed VB6. By default, the path is `C:\Program Files\Microsoft Visual Studio\VB98\`
- Right click the VB6.exe program file, and select properties from the context menu.
- Click on the Compatibility tab.
- Place a check in each of these checkboxes:
- Run this program in compatibility mode for Windows XP (Service Pack 3)
  - Disable Visual Themes
  - Disable Desktop Composition
  - Disable display scaling on high DPI settings
  - If you have UAC turned on, it is probably advisable to check the 'Run this program as an Administrator' box

After changing these settings, fire up the IDE, and things should be back to normal, and the IDE is no longer sluggish.
