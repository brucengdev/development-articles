---
title: "Cannot run Python application after installing using pip"
date: "2019-09-02"
original: "http://localhost/dev/?p=632"
categories: ["Problems"]
tags: ["Security", "python", "pip"]
---

I was trying to install qark, an android security program, through pip.

After installation, the readme say to run qark --help. However the system cannot find this command.

After trying python -m quark.py, python quark.py, etc with no result. I managed to solve by finding out that the Script folder of the Python installation contains the .exe file for qark, qark.exe.

Adding this folder to my PATH environment variable allows running this command in the command prompt.

This should be something to be mentioned in the readme at least.
