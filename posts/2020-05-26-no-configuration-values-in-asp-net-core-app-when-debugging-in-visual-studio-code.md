---
title: "No Configuration values in ASP.NET Core app when debugging in Visual Studio Code"
date: "2020-05-26"
original: "http://localhost/dev/?p=724"
categories: ["Problems"]
tags: ["Visual Studio Code", ".NET Core", "Configuration", "AppSettings.json"]
---

This is a stupid mistake.

Make sure that in launch.json, the value for cwd is correct and is pointing to the same folder as the DLL of the .NET Core app.

By default current working directory is set to the workspace directory, the appsettings.json file is not there, thus when running the app, it doesn't have any settings.
