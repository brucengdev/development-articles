---
title: "Failed to call LoadLibraryEx on ISAPI filter error in IIS website"
date: "2020-05-05"
original: "http://localhost/dev/?p=718"
categories: ["Problems"]
tags: ["ASP.NET", "IIS"]
---

This happens if ASP.NET 1.1 is installed and then uninstalled for some reason.

To fix, open IIS Manager, go to the website, under ISAPI filters, remove the aspnet\_filter handler. After that, the error should go away.
