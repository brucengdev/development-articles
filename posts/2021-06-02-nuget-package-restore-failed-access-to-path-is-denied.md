---
title: "NuGet package restore failed Access to path is denied"
date: "2021-06-02"
original: "http://localhost/dev/?p=793"
categories: ["Problems"]
tags: ["ASP.NET", "Visual Studio", ".NET", ".NET Core", "NuGet"]
---

This turned out to be a problem when NuGet packages are checked in to the source control system in folder packages.

The problem occurs when

- Automatically restore missing NuGet packages is turned on in Visual Studio.
- There are NuGet packages checked in to the source control system.
- The TFS work space is a server work space.

When VS tries to restore NuGet packages, it will try to access the existing packages already in TFS, because the packages are read only as the workspace is a server workspace. VS will be denied access to the path to the package.

To solve this, either delete the existing packages, or turn off automatic package restore in Visual Studio.

The correct way is to have no packages checked in to the source control system, either keep the project up to date with NuGet, or create a local cache of packages.
