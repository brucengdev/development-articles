---
title: "Deploy WSP files to Sharepoint 2013"
date: "2015-09-23"
original: "http://localhost/dev/?p=83"
categories: ["Uncategorized"]
tags: ["ASP.NET", "Sharepoint", "Powershell"]
---

To replace

Update-SPSolution –Identity YourSolutionName.wsp –LiteralPath “C:YourSolutionName.wsp” –GacDeployment

To add

***Add-SPSolution "c:DeployWSP{file name}.wsp"***

**Then go to Central admin to deploy**
