---
title: "Allow multiple users to remote to a computer using same account in Windows"
date: "2016-07-19"
original: "http://localhost/dev/?p=289"
categories: ["Tips and tricks"]
---

Just change the value of a registry key.
Open regedit, browse to **HKEY\_LOCAL\_MACHINE\ System\ CurrentControlSet\ Control\ TerminalServer**
change the value of the key **fSingleSessionPerUser from 1 to 0.**
